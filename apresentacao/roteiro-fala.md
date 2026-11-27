# Roteiro de fala — defesa do TCC

**Duração-alvo:** cerca de 22 minutos (faixa de 20 a 25).
**Ritmo de referência:** cerca de 130 palavras por minuto, fala pausada. Os tempos de cada slide são estimados pela contagem de palavras; o acumulado indica onde se deve estar ao terminar o slide.
**Convenções:** o texto entre colchetes e em itálico é indicação de gesto ou ação, não deve ser falado. Os trechos marcados como *(opcional)* podem ser cortados se o tempo apertar. As notas em citação (linhas iniciadas por ">") são apoio para perguntas da banca e não entram na contagem de tempo.
**Numeração:** os números dos slides são os que aparecem no rodapé; a capa, as divisórias de seção e o slide de agradecimento não são numerados.

| Slide | Palavras | Tempo | Acumulado |
|---|---:|---:|---:|
| Capa | 49 | 0:30 | 0:30 |
| Slide 1 — Roteiro | 48 | 0:15 | 0:45 |
| Slide 2 — Contexto | 158 | 1:15 | 2:00 |
| Slide 3 — Problema e lacuna | 181 | 1:30 | 3:15 |
| Slide 4 — Objetivos | 103 | 0:45 | 4:15 |
| Slide 5 — Visão geral da arquitetura | 182 | 1:30 | 5:30 |
| Slide 6 — Modelagem em *Simulink*/*Stateflow* | 164 | 1:15 | 6:45 |
| Slide 7 — Plataforma-alvo e recursos ao usuário | 91 | 0:45 | 7:30 |
| Slide 8 — Ciclo de execução da máquina virtual | 146 | 1:00 | 8:45 |
| Slide 9 — Formato e repertório de instruções | 152 | 1:15 | 9:45 |
| Slide 10 — Blocos funcionais com estado | 178 | 1:15 | 11:15 |
| Slide 11 — Memória e ambiente de execução isolado | 124 | 1:00 | 12:00 |
| Slide 12 — Camada de abstração de *hardware* e protocolo | 145 | 1:00 | 13:15 |
| Slide 13 — Estratégia de validação | 119 | 1:00 | 14:15 |
| Slide 14 — Bancada de ensaio | 96 | 0:45 | 15:00 |
| Slide 15 — Resultados funcionais | 146 | 1:00 | 16:00 |
| Slide 16 — Desempenho | 166 | 1:15 | 17:15 |
| Slide 17 — Bloco PID em malha fechada (HIL) | 186 | 1:30 | 18:45 |
| Slide 18 — Defeitos revelados pelos ensaios | 162 | 1:15 | 20:00 |
| Slide 19 — Limitações | 162 | 1:15 | 21:15 |
| Slide 20 — Conclusões | 89 | 0:45 | 22:00 |
| Slide 21 — Trabalhos futuros | 81 | 0:30 | 22:30 |
| Agradecimento | 19 | 0:15 | 22:45 |
| **Total** | **2947** | | **22:45** |

---

## Capa · ~0:30 (acumulado 0:30)

Boa tarde a todos. Agradeço a presença dos membros da banca, do meu orientador, o professor Fagner e aos amigos e familiares presentes aqui hoje. Meu nome é Gabriel Domingos de Medeiros, e vou apresentar o trabalho "Implementação e validação experimental de uma máquina virtual independente de *hardware* para execução de lógica *Ladder*".

## Slide 1 — Roteiro · ~0:15 (acumulado 0:45)

A apresentação está dividida em quatro partes.
Começo pela introdução, com o contexto, o problema e os objetivos.
Em seguida, apresento a arquitetura e as principais decisões de implementação.
Depois, a estratégia de validação e os resultados dos ensaios, incluindo as limitações.
E, por fim, as considerações finais.

## Slide 2 — Contexto · ~1:15 (acumulado 2:00)

Os controladores lógicos programáveis, os CLPs, são o núcleo da automação industrial. É um mercado que movimenta hoje cerca de 13,33 bilhões de dólares, com expansão projetada até 2031.

Só que esse crescimento convive com uma forte fragmentação tecnológica. Cada fabricante tem o seu *hardware* e o seu ambiente de programação, e o programa de controle fica preso à plataforma em que foi desenvolvido. O resultado é baixa portabilidade e aprisionamento tecnológico: trocar de fornecedor significa refazer boa parte da aplicação.

A linguagem escolhida como alvo é o *Ladder Diagram*, uma das linguagens da IEC 61131-3. Ela representa a lógica por contatos e bobinas, como os antigos diagramas a relés, e é a mais difundida no chão de fábrica.

*[aponte para o bloco "Proposta"]*
A proposta deste trabalho é uma máquina virtual embarcada: em vez de compilar o *Ladder* para código nativo, o programa vira um *bytecode*, interpretado por uma máquina virtual que só enxerga o *hardware* através de uma camada de abstração.

## Slide 3 — Problema e lacuna · ~1:30 (acumulado 3:15)

Antes de definir a solução, foi preciso olhar para o que já existe.

*[aponte para a coluna da esquerda]*
O OpenPLC, principal referência de código aberto, compila o *Ladder* para C e gera um binário único. É eficiente, mas a lógica do usuário fica fundida aos *drivers*: mudar de placa exige alterar código de baixo nível, e um erro na lógica do usuário roda direto no processador, sem barreira de proteção.

O CODESYS tem um ambiente de execução portável, mas comercial e fechado.

O MicroPython é viável em microcontroladores, mas depende de coleta de lixo, cujo momento de execução não é previsível, o que introduz variações no tempo de varredura.

E o trabalho acadêmico mais próximo, de Sadolewski e Trybus, implementa uma máquina virtual em STM32, mas com foco em *Structured Text* e verificação formal.

*[aponte para a coluna da direita]*
A lacuna, portanto, é que nenhuma dessas abordagens reúne, ao mesmo tempo, quatro coisas: execução em microcontroladores de recursos limitados; comportamento temporal previsível; separação entre o motor de execução e a lógica de aplicação; e uma avaliação experimental sistemática de correção, robustez e desempenho. É essa combinação que o trabalho procura atender.

## Slide 4 — Objetivos · ~0:45 (acumulado 4:15)

O objetivo geral, então, é desenvolver e avaliar experimentalmente uma máquina virtual embarcada para lógica *Ladder*, com conjunto de instruções próprio e camada de abstração de *hardware*, investigando três aspectos — correção funcional, robustez e desempenho temporal — no microcontrolador STM32F767ZI.

*[aponte para a lista]*
Os seis objetivos específicos seguem a própria ordem do desenvolvimento: especificar a ISA; modelar o ciclo de varredura em *Simulink* e *Stateflow*; implementar o motor de execução em C; desenvolver a camada de abstração para o STM32F7; validar a máquina virtual frente a um modelo de referência em *Python*, tabelas-verdade e cálculos independentes; e medir o tempo de varredura e a ocupação de memória.

## Slide 5 — Visão geral da arquitetura · ~1:30 (acumulado 5:30)

Esta é a visão geral da solução.

*[percorra o diagrama de cima para baixo]*
No topo está o *bytecode* do usuário, transferido pela serial e armazenado como dado somente leitura: ele nunca é executado diretamente pelo processador, apenas percorrido pela máquina virtual.

No meio estão os três módulos do *firmware*: a máquina virtual, com o motor de execução e as instruções; os mapas de memória, que guardam as imagens de entradas e saídas e o estado dos blocos funcionais; e a comunicação, com enquadramento COBS e verificação CRC16, que conversa com a ferramenta de *host*.

Abaixo vêm a camada de abstração de *hardware*, a HAL, e, por fim, o microcontrolador.

*[aponte para a linha tracejada vermelha]*
O ponto central do trabalho é esta linha: a fronteira de portabilidade. Tudo o que está acima dela não conhece o microcontrolador; só conversa com ele através do contrato da HAL. Para levar a máquina virtual a outra plataforma, basta reimplementar o que está abaixo da linha.

*[aponte para a frase no rodapé do slide]*
O laço principal reproduz o ciclo de um CLP: lê as entradas, com filtro de *debounce*; executa uma varredura completa do *bytecode*; escreve as saídas; e atende a comunicação. E repete indefinidamente.

## Slide 6 — Modelagem em *Simulink*/*Stateflow* · ~1:15 (acumulado 6:45)

A primeira etapa da implementação foi a modelagem, inspirada no *Model-Based Design*, em que o comportamento é descrito por um modelo executável antes do código.

*[aponte para a Figura 3.2]*
Na Figura 3.2, o modelo simula um CLP: oito chaves de entrada alimentam um subsistema orquestrador, que aciona oito lâmpadas de saída. Assim é possível observar as varreduras de um programa sem nenhum *hardware*.

*[aponte para a Figura 3.3]*
Dentro do orquestrador há um *chart* *Stateflow*, mostrado na Figura 3.3, com três estados em sequência: leitura das entradas, execução da máquina virtual e escrita das saídas. Separar essas etapas deixa explícita uma propriedade do ciclo de varredura: o programa lê e escreve apenas imagens de memória, e a cópia de e para o mundo físico acontece uma única vez por varredura.

Esse modelo precedeu o *firmware* e orientou a organização da máquina virtual. É importante deixar claro o seu alcance: ele cobre um subconjunto do repertório — cargas, saídas, lógica booleana, temporizadores e contadores —, com uma codificação própria de 8 *bits*, anterior à ISA definitiva.

## Slide 7 — Plataforma-alvo e recursos ao usuário · ~0:45 (acumulado 7:30)

A plataforma-alvo é o STM32F767ZI, na placa NUCLEO-F767ZI: um *Cortex-M7* a 216 megahertz, com unidade de ponto flutuante, 2 megabytes de *Flash* e 512 kilobytes de RAM.

*[aponte para a tabela]*
A tabela resume os recursos disponíveis ao programa do usuário: 5 entradas e 10 saídas digitais, 3 entradas analógicas de 12 *bits*, 2 saídas PWM e uma saída analógica, 32 temporizadores, 32 contadores, 16 blocos PID, 16 blocos de rampa e pilhas de 16 níveis. Todas essas capacidades são definidas por constantes de compilação e podem ser ajustadas sem alterar o motor de execução.

## Slide 8 — Ciclo de execução da máquina virtual · ~1:00 (acumulado 8:45)

O motor implementa o ciclo clássico de busca, decodificação e execução. A cada varredura, cada instrução é buscada, tem o opcode isolado e é despachada para a sua rotina, até a instrução de fim de varredura, a EOS.

O despacho usa uma tabela de 128 posições, uma por valor do opcode de 7 *bits*. Em vez de uma cadeia de comparações, é um acesso direto a um vetor, com tempo de despacho constante qualquer que seja a instrução — o que favorece a previsibilidade da varredura.

Antes da primeira varredura, o programa é percorrido para validar todos os opcodes e pré-processar as bases de tempo, tirando esse trabalho de dentro do laço.

*[aponte para o estado de erro]*
Se aparecer um opcode inválido, a máquina vai para um estado de erro: a execução fica bloqueada, um pino de sinalização é acionado, e ela só volta a operar quando um novo programa é carregado.

## Slide 9 — Formato e repertório de instruções · ~1:15 (acumulado 9:45)

Toda instrução começa por uma palavra-base de 32 *bits*, que segue um de dois formatos.
*[aponte para os dois formatos]*
O genérico, com o opcode, o tipo, o índice e o sub-tipo do operando; e o dos blocos PID e rampa, com a instância e a base de tempo. Como a primeira palavra tem sempre o mesmo tamanho, a decodificação é uniforme.

Mas o tamanho total da instrução é variável: constantes imediatas vão em palavras extras — o caso extremo é o SCALE, que chega a 24 *bytes* —, e os blocos PID, rampa e PWM recebem seus parâmetros por instruções STW anteriores. O número de palavras extras é conhecido já na decodificação, o que preserva o alinhamento.

*[aponte para a tabela]*
No total, o repertório tem 76 instruções, organizadas nestes oito grupos, desde controle de fluxo e lógica de contatos até aritmética em inteiro e ponto flutuante, escalonamento e os blocos analógicos e de controle. A especificação completa está no Apêndice A.

## Slide 10 — Blocos funcionais com estado · ~1:15 (acumulado 11:15)

Alguns elementos precisam guardar estado entre varreduras: são os blocos funcionais. Como o *bytecode* é somente leitura, esse estado fica nos mapas de memória.

*[aponte para a coluna da esquerda]*
Os temporizadores implementam o TON, o TOF e o TP da norma, com quatro bases de tempo, e o tempo é medido contra a base do sistema, não contando varreduras; assim, o intervalo não depende do tamanho do programa. Os contadores são sensíveis a borda, com *reset* e carga, e o bloco RAMP limita a taxa de variação de um sinal.

*[aponte para a coluna da direita]*
O bloco PID é posicional, na forma paralela, com quatro decisões de projeto.
Amostragem fixa: o bloco só recalcula quando o período configurado decorre, então a variação da varredura não contamina os termos integral e derivativo.
Derivativo sobre a variável de processo, e não sobre o erro, o que evita o pico na saída quando o *setpoint* muda.
Anti-*windup* por integração condicional: a integração é suspensa quando a saída já está saturada e o erro a empurraria ainda mais.
E *back-tracking* no modo manual, para que a volta ao automático aconteça sem salto.

## Slide 11 — Memória e ambiente de execução isolado · ~1:00 (acumulado 12:00)

O modelo de memória é o que sustenta o ambiente de execução isolado.

Toda a memória é alocada estaticamente, em tempo de compilação: não há *heap* nem coleta de lixo, o que elimina a fragmentação e a variação de tempo que esses mecanismos trariam.

*[aponte para o diagrama]*
Cada tipo de recurso tem o seu mapa dedicado, e o programa do usuário só os referencia por tipo e índice, nunca por ponteiro. Cada acesso é validado: um índice fora da faixa retorna um valor neutro, falso ou zero, sem tocar na memória.

A consequência prática é que, diferentemente da compilação para código nativo, o pior efeito de um erro de endereçamento fica local à instrução defeituosa; e um opcode inválido leva a uma parada controlada, com sinalização externa.

## Slide 12 — Camada de abstração de *hardware* e protocolo · ~1:00 (acumulado 13:15)

A camada de abstração expõe um contrato só com funções e tipos primitivos; os tipos do fabricante ficam confinados à implementação. Ela cobre as entradas e saídas digitais, a serial com DMA, a base de tempo, o ADC, o PWM e o conversor digital-analógico.

Como indício prático dessa separação, a máquina virtual também foi portada para um segundo microcontrolador, o RX231 — com a ressalva de que essa portagem não passou pelos ensaios do catálogo, então não está validada.

*[aponte para o diagrama de sequência]*
À direita, o protocolo: a transferência começa com START_TRANSFER, segue com os pacotes de dados — cada um confirmado com ACK ou rejeitado com NACK — e termina com STOP_TRANSFER. Cada quadro leva um CRC16 e é enquadrado com COBS, que elimina o *byte* zero do conteúdo para usá-lo como delimitador. Em cada modo — espera, transferência e depuração —, um comando inválido é rejeitado com um código de NACK específico.

## Slide 13 — Estratégia de validação · ~1:00 (acumulado 14:15)

Passando para a validação.

*[percorra o fluxo do diagrama]*
Cada caso de teste segue este fluxo: o programa de teste é gerado por uma biblioteca de montagem em *Python*, transferido pelo protocolo e executado na máquina virtual; as entradas são forçadas pelos comandos de depuração, e a imagem de saídas é lida. Em paralelo, o mesmo vetor de estímulos alimenta um oráculo, e o veredito vem da comparação entre os dois.

Os testes foram organizados em níveis, conforme a ISO/IEC/IEEE 29119: unidade, integração, sistema — com o ensaio *Hardware-in-the-Loop* — e desempenho. O catálogo tem 25 casos, executados em 28 roteiros e 236 passos.

Os oráculos são tabelas-verdade, cálculos independentes e um modelo de referência executável em *Python*, que reproduz a semântica do conjunto de instruções.

> *Se a banca perguntar pelos critérios de aceitação:* igualdade *bit* a *bit* na lógica, erro de até uma varredura mais a resolução da base nos temporizadores, igualdade exata em inteiros e tolerância relativa em ponto flutuante.

## Slide 14 — Bancada de ensaio · ~0:45 (acumulado 15:00)

*[aponte para a Figura 3.16]*
Esta é a bancada de ensaio, na Figura 3.16: a NUCLEO-F767ZI montada em um suporte impresso em 3D, sobre a MicroLAB, uma plataforma didática do IFPB com chaves, LEDs e potenciômetros.

Nos ensaios, as entradas e as memórias foram forçadas pelos comandos de depuração do protocolo. As saídas PWM e a saída analógica foram medidas nos pinos com um osciloscópio digital de bancada, e a tensão da entrada analógica foi conferida com multímetro. Então, nesses casos, o que se valida não é só o valor calculado pela máquina virtual, mas o sinal elétrico produzido no pino.

## Slide 15 — Resultados funcionais · ~1:00 (acumulado 16:00)

Dos 236 passos, 220 são verificações funcionais e 16 são medições de desempenho. As 220 verificações foram todas conformes ao resultado esperado.

*[percorra a tabela]*
Na lógica de contatos, a tabela-verdade foi reproduzida em todas as combinações de entradas. Os temporizadores foram ensaiados nas quatro bases de tempo; os contadores, com *reset*, carga e valor negativo. Nos blocos numéricos, com valores nominais e nos limites dos tipos, os resultados inteiros foram exatos e os de ponto flutuante ficaram dentro da tolerância relativa de dez à menos seis.

Na integração, um programa de 4096 *bytes*, o tamanho máximo, foi transferido em 16 pacotes e conferido *byte* a *byte* na *Flash*. E, no ensaio de robustez do protocolo, um *script* automatizado enviou 52 pacotes malformados — comando inexistente, tamanho inconsistente, CRC errado, identificador inválido — e todos foram rejeitados com o NACK de código esperado. O detalhamento desse ensaio está no Apêndice C.

## Slide 16 — Desempenho · ~1:15 (acumulado 17:15)

O tempo de varredura foi medido com programas de tamanho crescente, cada *rung* com cinco instruções.

*[aponte para o gráfico]*
O crescimento é linear: o ajuste dá cerca de 77 microssegundos mais 37 microssegundos por *rung*. O maior programa suportado, de 4096 *bytes*, leva de 7,5 a 9,4 milissegundos por varredura — o mínimo com as entradas estáveis e o máximo durante o acionamento das chaves.

Por grupo de instruções, o custo fica entre 9 e 15 microssegundos por instrução, quase uniforme — a aritmética em ponto flutuante custa o mesmo que a de inteiros, graças à FPU. Isso indica que o tempo é dominado pelo custo fixo de despacho e de acesso aos mapas de memória.

*[aponte para a tabela de memória]*
Em memória, o *firmware* ocupa 3,74% da *Flash* e 3,05% da RAM, o que deixa ampla margem.

Uma ressalva: tudo isso foi medido na configuração de depuração, sem otimização do compilador e sem *cache* de instrução. Mesmo assim, o maior programa fica abaixo de 10 milissegundos, compatível com ciclos usuais de CLPs de pequeno porte.

## Slide 17 — Bloco PID em malha fechada (HIL) · ~1:30 (acumulado 18:45)

Para o bloco PID, além dos testes de unidade, foi feito um ensaio *Hardware-in-the-Loop*: o PID do próprio *firmware* controla uma planta simulada em tempo real no MATLAB, com um *Analog Discovery 3* fazendo a ponte analógica. Assim, o algoritmo ensaiado é exatamente o implementado, e não uma aproximação dele.

*[aponte para a Figura B.2]*
O mesmo controlador, com os mesmos ganhos, foi ensaiado contra cinco arquétipos clássicos de planta, e a Figura B.2 sobrepõe as respostas. A planta de primeira ordem rápida e o integrador tiveram resposta satisfatória; a primeira ordem lenta e a segunda ordem subamortecida, sobressinal maior; e o pior caso foi o atraso de transporte, com 47% de sobressinal e sem convergir na janela de 90 segundos.

Isso é esperado pela teoria, porque o atraso de transporte reduz muito a margem de fase. *(opcional)* Com um reajuste dos ganhos para essa planta, descrito no Apêndice B, o sobressinal caiu para cerca de 0,1%. A lição é que a sintonia depende do processo, e não só do algoritmo.

Ressalto que esse ensaio em malha fechada foi realizado na plataforma de desenvolvimento do *firmware* e não foi repetido no STM32F767ZI.

## Slide 18 — Defeitos revelados pelos ensaios · ~1:15 (acumulado 20:00)

Um resultado tão importante quanto as conformidades é o que os ensaios revelaram: a validação encontrou quatro defeitos de implementação, todos corrigidos.

*[percorra a tabela linha a linha]*
A recepção serial por DMA tratava o evento de meia transferência como fim de rajada e reentregava os primeiros 256 *bytes*. O CRC encadeado ignorava o valor inicial, então programas com mais de um pacote eram rejeitados. A máquina de estados de conexão usava, nos ramos de erro, estados e códigos de NACK de outros modos. E o contador de ciclos do núcleo não era desbloqueado na inicialização, então o tempo de varredura aparecia como zero.

Além disso, foram encontradas três divergências entre a especificação da ISA e o *firmware* — no comportamento com a pilha cheia, na faixa da saída analógica e no módulo em ponto flutuante —, e o Apêndice A foi corrigido.

*[aponte para a caixa inferior]*
O ponto é que três desses defeitos só apareceram com programas maiores que um pacote ou com pacotes malformados. Com casos nominais mínimos, eles teriam passado despercebidos.

## Slide 19 — Limitações · ~1:15 (acumulado 21:15)

Os resultados têm limitações, que delimitam o que se pode afirmar.

Primeiro, a validação cruzada contra os modelos *Simulink* e *Stateflow* não foi realizada; o oráculo foi o modelo em *Python*.
Segundo, a malha fechada HIL não foi repetida no STM32F767ZI.
Terceiro, a portagem ao RX231 não foi validada.
Quarto, o desempenho foi medido só na configuração de depuração, e o programa de 10 *rungs* ficou abaixo da reta, sem explicação nos dados coletados.
Quinto, a bancada tem uma única entrada analógica ligada, e a saída analógica vai de 0 a 3,3 volts, sem o condicionamento para 0 a 10 volts usual em CLPs.
E sexto, a profundidade das pilhas não é verificada na carga nem sinalizada: no ensaio com 17 níveis, a varredura foi interrompida no ponto do excesso, sem acionar o estado de erro. Ou seja, um programa que exceda as pilhas é executado parcialmente, sem aviso. É uma limitação desta versão, e a correção está proposta como trabalho futuro.

## Slide 20 — Conclusões · ~0:45 (acumulado 22:00)

Para concluir: o trabalho entregou uma máquina virtual de lógica *Ladder* cujo motor de execução depende da plataforma apenas pelo contrato da HAL. Ela tem uma ISA de 76 instruções, memória estática com acesso validado e um protocolo com COBS e CRC16 para carga e depuração.

*[aponte para os números à direita]*
Os seis objetivos específicos foram atendidos, com as ressalvas que acabei de apresentar. As 220 verificações funcionais foram conformes, o maior programa varre em menos de 10 milissegundos, e a validação sistemática foi além de confirmar o comportamento: revelou e corrigiu defeitos reais.

## Slide 21 — Trabalhos futuros · ~0:30 (acumulado 22:30)

Os trabalhos futuros decorrem diretamente das limitações:
estender o modelo *Simulink*/*Stateflow* ao repertório completo e executar a validação cruzada;
repetir os ensaios HIL no STM32F767ZI e adicionar o condicionamento para 0 a 10 volts;
medir a varredura com otimização e *cache* habilitados e caracterizar o *jitter*;
rejeitar, já na carga, programas que excedam as pilhas e sinalizar a execução interrompida;
executar o catálogo de validação ao RX231;
e ampliar a bancada, com ensaios de longa duração e de injeção de falhas.

## Agradecimento · ~0:15 (acumulado 22:45)

Agradeço a atenção de todos e ao professor Fagner pela orientação. Fico à disposição da banca para as perguntas.
