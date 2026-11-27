# Perguntas prováveis da banca — e como responder

Material de preparo para a defesa. Não altera a monografia.

Duas personas: **A** = professor de IoT e comunicação; **B** = professor de controle e automação; **C** = perguntas que os dois podem fazer. As respostas foram conferidas no firmware (`ladder-vm-firmware/TCC-Firmware`) e no roteiro de testes (`docs/roteiro-testes.md`). Páginas citadas = numeração impressa da monografia.

## Como responder (60 a 90 segundos)

1. **Reconheça** em uma frase, sem defensiva.
2. **Delimite** o que o trabalho afirma e o que não afirma.
3. **Dê a evidência**, com número e página.
4. **Diga o próximo passo**, sem prometer resultado.

Não invente número na hora. Troque "determinismo" por "previsibilidade".

## Antes de tudo: cinco pontos em que o firmware difere do texto

A banca não tem o código, mas pode chegar nesses pontos pelas perguntas. Saiba a verdade antes.

| Ponto | O texto diz | O firmware faz |
| --- | --- | --- |
| Integral do B3 (p. 72) | "integral (cerca de 25 após 2 s)" | O roteiro previa **CV ≈ 25 = P 20 + integral 5**. O texto trocou "saída" por "integral". A conta da banca (0,05 × 50 × 2 = 5) bate com o firmware. |
| Conferência do total (Ap. A, p. 61) | "confere se o total recebido é igual ao informado" | O tamanho informado no START_TRANSFER só é checado contra 4096 bytes. No STOP_TRANSFER **não há comparação** com o total recebido. |
| Autenticação (p. 26) | "não faz parte do escopo" | Há um *handshake* de conexão com senha fixa de 12 bytes e um desafio-resposta de 32 bytes. Não é criptográfico (ver A1). |
| Identificador de dispositivo (p. 26) | rejeita comandos "endereçados a um dispositivo diferente" | É um byte fixo (0x01), igual em todas as placas. O ID único de 96 bits do chip só vai ao host no DEVICE_INFO. |
| Tempo de varredura (p. 39) | "valor de Tempo de Scan, obtido do contador de ciclos" | Mede do início de `Input_Scan` ao fim de `Comm_Handler` (o laço inteiro, com comunicação) e envia a **média móvel das últimas 16 voltas**. |

---

## Persona A — IoT e comunicação

### A1. "Seu protocolo não tem autenticação e aceita escrita em memória e forçamento. Qualquer um reprograma a planta."

**Resposta:** O canal é serial ponto a ponto, pela porta virtual do ST-LINK. Existe um *handshake* de conexão (START_CONNECTION → VALIDATION → DEVICE_INFO), mas não o apresento como autenticação: a senha é fixa, igual em todos os dispositivos e trafega em claro; a resposta ao desafio é uma função fixa, sem chave secreta. Ele evita conexão acidental de outra ferramenta, não um atacante. O CRC protege contra ruído, não contra adulteração.

**O que joga a seu favor:** WRITE_MEMORY só escreve um bit de memória auxiliar (%M) pelo mapa de memória (`IoMap_SetMemoryBit`), e WRITE_DR só um registrador de dados (`DataRegMap_SetRaw`). Os dois passam pelas funções de acesso validado: não há escrita em endereço bruto, e o *sandbox* continua valendo.

**Próximo passo:** um código de autenticação de mensagem (HMAC-SHA256 ou AES-CMAC) por quadro, com contador contra repetição e chave por dispositivo; em rede, TLS/DTLS.

### A2. "Por que CRC-16? O que ele detecta?"

**Resposta:** É o CRC-16 de polinômio 0x8005, forma refletida 0xA001, valor inicial 0xFFFF, implementado bit a bit em *software*. É o mesmo CRC do Modbus RTU. Como 0x8005 = (x+1)(x¹⁵+x+1), ele detecta todos os erros com número ímpar de bits e todas as rajadas de até 16 bits. Para erros maiores, a chance de passar despercebido é da ordem de 2⁻¹⁶. O quadro tem no máximo 512 bytes, então é adequado; CRC-32 custaria 2 bytes a mais por quadro, sem necessidade num enlace curto.

### A3. "COBS e detecção de linha ociosa ao mesmo tempo: dois delimitadores?"

**Resposta:** São coisas diferentes. O COBS garante que o byte 0x00 só aparece como fim de quadro (sobrecarga máxima de 1 byte a cada 254). A linha ociosa (IDLE) é o gatilho de *hardware* para o DMA entregar os bytes ao *firmware* sem esperar o *buffer* de 512 bytes encher. Quem decide onde termina um pacote é o 0x00. Se um zero se perder, dois quadros se fundem, o CRC falha e o dispositivo responde NACK.

**Exemplo real:** o evento de meia transferência do DMA (256 bytes) era tratado como fim de rajada e rearmava o DMA no meio do pacote, corrompendo pacotes maiores que 256 bytes (Quadro 3.13). A correção: entregar só os bytes novos e rearmar só no IDLE ou no *buffer* cheio.

### A4. "Stop-and-wait: e se o ACK se perder? Tem número de sequência? Pacote repetido é gravado duas vezes?"

**Resposta honesta:** O DATA_PACKET não tem número de sequência nem deslocamento: o dispositivo grava cada pacote na posição seguinte. Se o ACK se perdesse e o host reenviasse, o trecho seria gravado duas vezes, e o CRC do cabeçalho, calculado sobre o que foi gravado, confirmaria o programa errado. Hoje isso não acontece porque o host **não reenvia**: se um ACK não chega em 5 s, ele aborta a transferência inteira. E o tamanho total informado no START_TRANSFER não é conferido no STOP_TRANSFER.

**O que protege:** o cabeçalho do slot é gravado por último, e o programa anterior continua em outro slot. Uma transferência abortada nunca vira programa ativo.

**Próximo passo:** deslocamento ou número de sequência no DATA_PACKET, conferência do total no STOP_TRANSFER e um CRC do programa inteiro enviado pelo host.

### A5. "Você cita Indústria 4.0, mas não há Modbus, OPC UA, MQTT nem Ethernet. A NUCLEO tem Ethernet."

**Resposta:** O objeto é o *runtime*; a conectividade é uma camada acima. A serial pelo ST-LINK dispensa *hardware* extra. O quadro COBS+CRC independe do meio e pode ir sobre TCP. Os mapas de memória (%M, DR) mapeiam direto em bobinas e registradores Modbus. (O CubeMX inicializa a Ethernet e o USB OTG da placa, mas o *firmware* não os usa.)

### A6. "A comunicação roda no mesmo laço, com transmissão bloqueante. O máximo de 625 µs com 10 rungs não é a UART?"

**Resposta (confirmada no código):** Sim, é muito provável, e você pode explicar o mecanismo:

- O cronômetro começa em `Input_Scan` e para no fim de `Comm_Handler`: o tempo medido é o **laço inteiro** (entradas, VM, saídas e protocolo), não só a VM.
- O valor exibido é a **média das últimas 16 voltas**.
- Em depuração (RESUME), até uma vez por tick de 10 ms, o *firmware* envia um quadro de telemetria de 79 bytes (cerca de 82 com COBS e delimitador) com `HAL_UART_Transmit` **bloqueante**: cerca de 7,1 ms a 115200 baud.
- Uma janela de 16 voltas de 145 µs com um envio dentro dá 145 + 7100/16 ≈ 590 µs, perto dos 625 µs observados.

**Consequência a admitir:** a Tabela 3.3 mistura tempo de VM com tempo de telemetria. O valor de 37 µs por rung pode estar superestimado; a medição precisa ser refeita com a telemetria desligada. Não afirme um número novo na banca.

### A7. "Os 52 pacotes malformados foram previstos por você. Isso é robustez?"

**Resposta:** É teste negativo de conformidade: cada categoria de rejeição tem código próprio e foi exercitada em cada comando dos quatro modos. Corrupção aleatória é coberta estatisticamente pelo CRC, mas não foi ensaiada; *fuzzing* e injeção de falhas estão em 4.2. Esse ensaio achou um defeito real (ramos de erro da conexão usando estados de outros modos).

### A8. "Na Seção 3.7 o dispositivo tem três modos; no Apêndice C, quatro."

**Resposta:** São quatro estados no *firmware*: CONEXÃO (*handshake*), OCIOSO, TRANSFERÊNCIA e DEPURAÇÃO. A Seção 3.7 omitiu o de conexão. Admita em uma frase.

### A9. "O que é o identificador de hardware?"

**Resposta:** É o segundo byte de todo quadro do host, fixo em 0x01 nesta versão. Serve para a ferramenta não conversar com um alvo de outra família, não para distinguir placas. O identificador único de 96 bits do STM32 (lido de 0x1FF0F420) e a versão do *firmware* vão para o host no pacote DEVICE_INFO, durante a conexão.

### A10. "Durante o download a planta continua sendo controlada? E depois, o que acontece com as saídas?"

**Resposta:**

- **Durante a transferência:** o laço continua e a VM segue executando o programa antigo, exceto enquanto a Flash é apagada ou gravada. O apagamento de um setor de 256 KB é bloqueante (`HAL_FLASHEx_Erase`) e congela o laço. Isso acontece duas vezes por carga: setor de configuração (debounce) e setor do programa. Durante esse tempo, as saídas ficam paradas no último valor e a VM não varre.
- **Na troca:** a VM recarrega o programa novo e zera tudo (temporizadores, contadores, memórias, saídas digitais e analógicas, PID, rampa, registradores). As saídas vão a zero.

**Admita:** "dinâmica" significa sem regravar o *firmware*, não troca em RUN com preservação de estado, como em CLPs comerciais.

### A11. "Bytecode big-endian, cabeçalho e protocolo little-endian. Por quê?"

**Resposta:** O formato do *bytecode* é fixo e independe do alvo; big-endian deixa o opcode no primeiro byte, legível num *dump*. O cabeçalho do slot, os comprimentos e o CRC dos quadros usam little-endian, a ordem nativa do ARM. É uma mistura pragmática que uma versão futura deveria padronizar.

### A12. "Seu sandbox é por software. O Cortex-M7 tem MPU."

**Resposta:** A validação por índice é portável e não depende de MPU no alvo, o que conversa com a independência de *hardware*. O *firmware* liga a MPU só com a configuração padrão do CubeMX (região de fundo contra acesso especulativo), não para isolar a VM. A MPU seria complementar: protegeria a pilha de comunicação e o motor contra falhas do próprio *firmware*.

### A13. "E se o host desaparecer no meio do handshake ou da transferência?"

**Resposta honesta:** Não há *timeout* no dispositivo. Ele fica no estado de espera até chegar um pacote; o próximo pacote inválido gera NACK e devolve a máquina ao estado ocioso (ou ao início da conexão). A VM não para por isso. Um *timeout* de sessão é melhoria direta.

### A14. "Quanto tempo leva uma carga de 4 KB?"

**Resposta:** 16 pacotes de 256 bytes; cada quadro tem cerca de 263 bytes no fio, ou ~23 ms a 115200 baud. A gravação é byte a byte, alguns milissegundos por pacote. O tempo total é dominado pelos dois apagamentos de setor de 256 KB, da ordem de segundos (o host espera até 5 s pelo ACK do primeiro DATA_PACKET justamente por isso).

---

## Persona B — controle e automação

### B1. "Você fala em determinismo, mas a varredura varia 25 a 30% e, com 10 rungs, 330%."

**Resposta:** O termo certo é previsibilidade; o jitter não foi caracterizado (p. 46). Três fatos estruturais: alocação estática (sem coleta de lixo), despacho por tabela em tempo constante e **ISA sem saltos**: toda varredura percorre o programa uma vez e termina em EOS. Sobre a variação: o valor medido inclui a comunicação e a telemetria bloqueante (ver A6), então a variação observada não é só da VM.

### B2. "Nove a quinze microssegundos por instrução. Um CLP compacto faz uma booleana em ~0,1 µs."

**Resposta:** A medição foi em depuração: sem otimização, sem cache de instrução, Flash com 7 estados de espera a 216 MHz, e com a telemetria dentro da janela medida (A6). Não prometa um fator de ganho. O trabalho sustenta o crescimento linear com o tamanho do programa. Menos de 10 ms atende processos com constantes de tempo de segundos (térmicos, nível, vazão).

### B3. "Caso B3: Ki = 0,05, erro 50, 2 s: a integral dá 5. Você escreveu 25."

**Resposta:** "O senhor tem razão: é erro de redação. O esperado e o observado eram CV ≈ 25, soma de P = 20 e integral ≈ 5 após 2 s; o texto escreveu 'integral' onde deveria estar 'saída'." Mostre a equação do *firmware*: com Ts = 100 ms, a integral soma 0,05 × 50 × 0,1 = 0,25 por amostra, 20 amostras em 2 s, total 5.

### B4. "No HIL o atuador satura em CV = 10, mas o PID está limitado a 100. O anti-windup nunca atuou."

**Fato (conferido nos dados):** a escala está certa no texto. O CV saía em volts sem escalonamento, e o script da planta faz `u = V / 10` (0 a 10 V → 0 a 100% de potência). Prova nos CSV: no integrador puro, que só se equilibra com u = 0,30, o CV em regime ficou em **3,0**. Se o CV fosse dividido por 100 antes da saída, o equilíbrio exigiria CV = 30.

**Resposta:** Reconheça. Os limites do PID ficaram em 0 a 100 para comparar plantas, mas o atuador satura em CV = 10; o correto seria OUT_MAX = 10 (ou escalar CV para a faixa da saída). Os registros mostram onde isso pesou:

| Planta | CV acima de 10 | Integral máxima | Leitura |
| --- | --- | --- | --- |
| 2 — primeira ordem lenta | 38% das amostras | 16,4 | Houve *windup*: a integral sozinha passou do ponto de saturação. O sobressinal de 26,7% tem essa contribuição. |
| 3 — atraso de transporte | 5% | 9,4 | Efeito pequeno: o sobressinal vem do atraso. |
| 5 — segunda ordem | 0,3% | 8,5 | Sem efeito: o sobressinal vem da dinâmica subamortecida. |
| 1 e 4 | ~0% | 2,4 e 5,2 | Sem efeito. |

A conclusão qualitativa (o atraso de transporte é o caso mais difícil) continua válida. A saturação nos dois limites, com sinalizadores, foi verificada no B2, sem planta.

### B5. "Seu sobressinal está dividido pelo setpoint, não pelo degrau."

**Resposta:** Planta 3: 47,2% de 50 = 23,6 °C; sobre o degrau de 27 °C (23 → 50), dá cerca de 87%. A definição clássica é relativa ao degrau; a ordem entre as plantas não muda. A faixa de acomodação de ±2 °C equivale a 7,4% do degrau.

### B6. "Kd = 0 em todos os ensaios. Onde está a evidência do derivativo? Tem filtro?"

**Resposta:** Kd = 0 foi deliberado, porque o derivativo amplifica o ruído do ADC. O termo está implementado (D = −Kd·(PV − PV_anterior)/dt), mas **não foi ensaiado** e **não tem filtro**. Com Kd ≠ 0 seria preciso um filtro de primeira ordem. Teste certo: rampa em PV com inclinação conhecida.

### B7. "Escreva a equação que o firmware executa."

Forma paralela posicional, executada a cada período fixo dt = TS × base de tempo (sem TS configurado, dt = 10 ms):

```
e      = SP − PV            (zerado se |e| ≤ banda morta)
P      = Kp · e
D      = −Kd · (PV − PV_ant) / dt
I      = I + Ki · e · dt    (só se a saída não estiver saturada no sentido em que e empurra)
CV     = sat(P + I + D, OUT_MIN, OUT_MAX)
Manual: CV = sat(MAN_CV);  I = CV − Kp · e   (back-tracking)
Reset:  I = 0;  CV = OUT_MIN
Desabilitado: CV = OUT_MIN; I preservado; PV_ant acompanha PV
```

Unidades: Ki em 1/s e Kd em segundos, se CV e erro tiverem a mesma unidade. Os sinalizadores AT_MAX e AT_MIN só se limpam quando CV recua 1% da faixa (histerese).

### B8. "A amostragem fixa 'impede' que a varredura entre nos termos?"

**Resposta:** Reconheça o exagero. O bloco usa dt fixo na conta, mas só executa quando a varredura passa por ele: o instante real atrasa até uma varredura. A regra é Ts muito maior que a varredura (no B3, Ts = 100 ms). Medir o dt real trocaria erro de período por ruído nos termos I e D.

### B9. "A Figura B.6 mostra o Analog Discovery 3 na bancada do STM32. Por que o HIL não foi feito nele?"

**Resposta:** O roteiro de testes registra o motivo: no STM32, a saída de controle foi lida no depurador e a malha com planta ficou "para quando houver como medir e realimentar a saída". Do lado técnico: a PV do HIL ia de 0 a 4,5 V (acima dos 3,3 V do ADC) e a escala de CV assumia 0 a 10 V. Repetir exige reescalar PV e CV para 0 a 3,3 V; a planta no MATLAB e o AD3 são os mesmos.

### B10. "Qual é a 'plataforma de desenvolvimento do firmware'? Os resultados dela valem para o STM32?"

**Resposta:** Nomeie a plataforma com naturalidade; esconder gera desconfiança. Diga o que muda (ADC, DAC de 0 a 10 V, clock) e o que não muda (o código C do PID acima da HAL). A lógica do algoritmo é a mesma, mas os números de malha fechada são evidência da outra plataforma, por isso estão no apêndice.

**Atenção:** comentários do *firmware* citam o "BSP original" com timer CMT2, CRC "do RX23", flash externa W25Q16 e driver USB removido. Se a plataforma de desenvolvimento for da família RX23x, prepare-se para: "se o HIL rodou no RX231, por que a portagem ao RX231 é 'sem validação'?". Tenha uma resposta coerente e verdadeira.

### B11. "Heurística Ti ≈ τ + 2L: de onde vem?"

**Resposta:** Primeira tentativa empírica (Ti = 0,3/0,02 = 15 s, perto de τ + 2L = 16 s), registrada como tal (p. 71). Métodos sistemáticos: SIMC (Skogestad), AMIGO, lambda. O ensaio queria mostrar que o bloco responde à ressintonia como a teoria prevê.

### B12. "O que acontece com as saídas em erro, em estouro de pilha e na carga? Tem watchdog?"

| Situação | Comportamento verificado no código |
| --- | --- |
| Opcode inválido (*trap*) | A VM para de varrer; as saídas **ficam no último valor**; o LED de erro (PB8) pisca a cada 500 ms; o host é avisado com SEND_VM_ERROR até confirmar. Só sai com novo programa. |
| Estouro da pilha lógica (17º MPS; a pilha tem 16 posições) | A varredura termina naquele ponto, sem sinalizar; as rungs seguintes não executam e suas saídas mantêm o valor anterior. |
| Carga de programa novo | Tudo é zerado, inclusive saídas digitais e analógicas. |
| Entrada e saída do modo de depuração | A VM é reinicializada; ao entrar, fica pausada até RESUME. |
| *Watchdog* | **Não há.** O IWDG está desabilitado. |

**Próximo passo:** IWDG e estado seguro de saídas configurável, como em CLPs.

### B13. "MPS, MRD, MPP, ANB e ORB são mnemônicos de fabricantes, e a IEC 2025 removeu a IL."

**Resposta:** A ISA é código de máquina intermediário, não linguagem do usuário. A forma com pilha de blocos é um alvo natural para compilar redes série e paralelo de Ladder. A remoção da IL afeta o que o programador escreve, não o *bytecode*. Admita que "segue o modelo de IL da norma" deveria ser "inspirada na IL".

### B14. "Como um técnico escreve Ladder para a sua VM?"

**Resposta:** Hoje os programas são montados pela biblioteca Python de montagem de *bytecode* (`instructions.py`, `programs.py`) e enviados pela ferramenta de host. Não há editor gráfico nem compilador Ladder → *bytecode*. O escopo foi o *runtime*; o Apêndice A é a especificação para quem escrever o compilador.

### B15. "Entrar em depuração altera o processo?"

**Resposta honesta:** Sim. START_DEBUG reinicializa a VM (estado e saídas zerados) e a deixa pausada até o RESUME. Durante uma pausa, a base de tempo do sistema também para (temporizadores congelados) e as saídas ficam no valor que tinham. Sair da depuração reinicializa de novo. Não é monitoramento sem interferência de um processo em operação; é depuração de bancada.

---

## Perguntas dos dois

### C1. "Você validou a independência de hardware?"

**Resposta:** Não. A VM foi **projetada** para ser independente e **validada** no STM32F767ZI. A evidência da independência é arquitetural: a VM, os mapas de memória e o protocolo falam com o *hardware* só pelo contrato da HAL (`Bsp`). Tenha à mão o que foi feito no RX231 (o que compilou, o que executou, quanto da HAL foi reescrito).

### C2. "Quem escreveu o oráculo? Ele foi conferido contra a própria placa."

**Resposta:** Separe por caso. Oráculos independentes do *firmware*: tabela-verdade (L1), diagramas IEC (T1–T3, C1–C2, L3), cálculo Python com aritmética padrão (N1–N5), multímetro e osciloscópio (A1). Dependentes do modelo do autor: L2, L4, L5, B1, B2 — reconheça esse grupo como ameaça à validade. As três divergências entre especificação e *firmware* (pilha cheia, faixa de ANALOG_OUT, MOD em F32) foram decididas a favor do *firmware* e registradas no roteiro.

### C3. "220 de 220. Quantas rodadas até isso?"

**Resposta:** Várias, e isso é ponto a favor: o I2 falhou na primeira execução (sete casos do modo de conexão); o L3, com programa de 348 bytes, expôs o CRC encadeado; o tempo de varredura nulo revelou o contador de ciclos travado. 220/220 é a regressão final após as correções.

### C4. "O slide 25 diz que todos os objetivos foram atendidos."

**Resposta:** O objetivo 2 pede modelar como especificação executável, e o modelo existe e executa; o objetivo 5 já exclui a validação cruzada no próprio enunciado (p. 3). "Atendido com ressalva" descreve melhor o objetivo de modelagem.

---

## Slides de reserva sugeridos

1. Equação discreta do PID (B3, B6, B7).
2. Máquina de estados do protocolo com os quatro estados e o formato do quadro (A4, A8, A13).
3. Mapa caso → tipo de oráculo (C2).
4. Tabela de comportamento em falha (A10, B12, B15).
5. Evidência da portagem ao RX231 (C1, B10).
6. O que entra na medição do tempo de varredura (A6, B1).
