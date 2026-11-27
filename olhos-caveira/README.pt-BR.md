# 💀 Maria Joaquina — Olhos da Caveira

## O que é?

Maria Joaquina é a caveira cenográfica do Arthuween 2026.

Seus olhos foram construídos com:

- ESP32-S3 DevKit;
- 2 × displays circulares GC9A01;
- aproximadamente 1,28";
- resolução de 240 × 240;
- displays instalados atrás de óculos escuros.

Os óculos escondem as placas e os fios, fazendo com que o que apareça para o público seja simplesmente um par de olhos dentro da caveira.

## A ideia principal

Os olhos não são vídeos.

Eles são **gerados em tempo real**.

Cada olho é composto por círculos:

```
┌─────────────────────────┐
│                         │
│       ESCLERA           │
│          ●              │
│       ÍRIS +            │
│       PUPILA            │
│                         │
└─────────────────────────┘
```

A unidade que se movimenta é a **íris inteira**:

**anel externo + íris + pupila**

A pupila permanece centralizada em relação à íris.

Isso produz um movimento visual muito mais simples e coerente do que tentar movimentar cada elemento separadamente.

## Baseline congelado

A referência funcional é:

**POC-KAME-EYE-002C — IRIS GAZE + NUMB / LIFELESS**

Parâmetros validados:

| Parâmetro | Valor |
|---|---:|
| Centro X | 120 |
| Centro Y | 120 |
| Esclera | 105 |
| Anel externo | 65 |
| Íris | 55 |
| Pupila | 25 |
| Buffer | 201 × 201 |
| Buffer X | 20 |
| Buffer Y | 20 |

Posições de olhar:

- esquerda = 90
- centro = 120
- direita = 150
- cima = 90
- baixo = 150

O framebuffer utiliza RGB565 e é enviado aos dois displays com `pushImage()`.

## Como o movimento funciona

O movimento não pula de uma posição para outra.

O código usa uma curva de suavização:

```
t² × (3 - 2t)
```

Isso produz um movimento de entrada e saída suave.

A sequência normal inclui:

- centro → cima → centro;
- centro → baixo → centro;
- centro → esquerda → centro;
- centro → direita → centro;
- centro → cima-esquerda → centro;
- centro → baixo-direita → centro.

## NUMB / LIFELESS

De vez em quando, o olho entra em um estado diferente.

Nesse estado:

- a íris continua visível;
- o olhar fica lento/minimalista;
- a pupila fica cinza-clara;
- depois de alguns segundos o olho retorna ao comportamento normal.

No arquivo-base 002C:

- chance: 3%;
- duração: aproximadamente 2,5–5 segundos.

Durante os testes, 15% também foi experimentado, mas o arquivo-base congelado permanece com 3%.

## Uma decisão importante: autonomia

Foram considerados sensores HC-SR04 para detectar pessoas e alterar o comportamento dos olhos.

Essa ideia foi retirada do escopo do Arthuween.

Maria Joaquina funciona de maneira **autônoma**.

Os sensores ficaram disponíveis para experimentos futuros.

## Abordagens que foram descartadas

### Rastreamento de pessoas

Retirado do projeto final.

### Blink

Na versão 002C, o comportamento de piscar não foi implementado porque a caveira não possui pálpebras mecânicas.

Na evolução 2.0, estão planejadas animações gráficas de abertura, fechamento e piscadas, desenhadas nos próprios displays. Portanto, não dependem da construção de pálpebras mecânicas e não alteram retroativamente o escopo da versão histórica.

### Animação por imagens

Rejeitada. O comportamento dos olhos deve permanecer procedural.

### LGFX_Sprite

Foi testado e provocou `StoreProhibited`. Não faz parte da solução validada.

### readRect()

Foi testado, mas o driver estava configurado com `readable=false`. Não foi utilizado como estratégia de framebuffer.

### Redesenhar a tela inteira

Provocava flicker durante o movimento.

A solução validada utiliza um framebuffer local e `pushImage()`.

## Um detalhe crítico do hardware

Os dois GC9A01 utilizam CS compartilhado no barramento SPI.

A inicialização validada do 002C deve ser preservada.

A sequência é:

1. CS esquerdo em LOW;
2. inicialização através de `rightDisplay.init()`;
3. rotação esquerda = 0;
4. rotação direita = 2;
5. desenho nos dois displays;
6. ambos os CS em HIGH.

**Não alterar essa sequência dentro da versão congelada.**

## O caso do resistor R8 — uma descoberta importante

Durante a investigação do controle individual dos dois GC9A01, chegamos muito perto de remover o resistor **R8** de uma das placas para verificar se isso permitiria utilizar o **CS** de forma convencional, deixando cada display completamente independente no barramento SPI.

Foi justamente aí que surgiu uma informação importante para quem encontrar o mesmo tipo de módulo.

O R8 estava identificado na placa como:

- **R8-CS**;
- marcação **513** (aproximadamente 51 kΩ);
- indicação em chinês de **resistor de pull-down**;
- indicação de que o módulo pode operar sem conexão externa de CS/RST.

Na prática, esse pull-down mantém o **CS em LOW** quando o pino externo não está sendo dirigido. Como o CS do GC9A01 é **ativo em LOW**, isso significa que o display permanece selecionado por padrão.

Um teste foi particularmente esclarecedor: com os fios físicos de CS desconectados, **os dois displays continuaram recebendo a inicialização e apareceram azuis**. Isso mostrou que o comportamento não dependia simplesmente de o fio do CS estar conectado ao ESP32 — o próprio módulo estava mantendo o CS em LOW através do R8.

A conclusão foi importante:

> **Não era necessário remover o R8 para obter controle individual dos displays.**

O caminho validado foi manter o hardware original e controlar os CS pelo ESP32:

- CS LOW → display selecionado;
- CS HIGH → display deselecionado;
- durante a inicialização, manter a combinação de CS utilizada pelo 002C;
- depois da inicialização, controlar os displays individualmente.

Por isso, **R8 não deve ser removido como parte da solução validada**.

### Por que documentar isso?

Porque a tentação de remover o resistor é bastante natural quando se encontra dois GC9A01 com comportamento aparentemente estranho no CS.

Neste projeto, porém, remover o componente teria significado modificar o hardware antes de compreender completamente o circuito.

A investigação mostrou que o pull-down fazia parte do comportamento do módulo e que era possível trabalhar com ele intacto.

**Lição prática:** antes de modificar a placa, vale investigar o circuito de CS do módulo e testar seu comportamento com o GPIO explicitamente em LOW e HIGH.

## Direção futura — Maria Joaquina 2.0

A versão apresentada no Arthuween 2026 foi autônoma. A integração de sensores ultrassônicos para detectar visitantes e orientar o olhar foi considerada, mas permaneceu fora do escopo daquela instalação.

A próxima evolução proposta recupera essa possibilidade e amplia o comportamento da personagem. Esta seção descreve a **visão planejada**; ela não deve ser interpretada como funcionalidade já implementada ou validada.

### Princípio comportamental

**A aproximação provoca tensão e agitação. O afastamento provoca tranquilidade e, progressivamente, sono.**

A distância do visitante será um dos estímulos para as reações da personagem. Quando houver informação espacial suficiente, os olhos poderão acompanhar sua posição.

O **AWAKENING** deverá ocorrer quando uma pessoa entrar na distância máxima de interação, desde que não haja outra pessoa já dentro dessa área. Essa condição representa a chegada de um visitante a uma personagem que estava em repouso, e não qualquer pequena variação de distância enquanto alguém já está presente.

Na configuração Digital Basic, um único sensor ultrassônico fornece informação de presença/proximidade e distância. Ele não identifica a posição lateral do visitante e, sozinho, não permite direcionar o olhar para a esquerda ou para a direita.

### Estados comportamentais planejados

| Estado | Intenção | Comportamento previsto |
|---|---|---|
| **SLEEPING** | Repouso | Olhos fechados; após a animação de fechamento, displays apagados |
| **AWAKENING** | Despertar | Abertura dos olhos seguida de três ou quatro piscadas rápidas |
| **NORMAL** | Atenção | Movimento expressivo; acompanhamento do visitante quando houver dados espaciais |
| **STRESSED** | Agitação | Íris vermelha, movimentos rápidos e aleatórios quando alguém se aproxima excessivamente |
| **NUMB** | Calmaria | Redução progressiva da tensão, movimentos lentos e menor expressividade durante o afastamento |

Ciclo de referência:

`SLEEPING → AWAKENING → NORMAL → STRESSED → NORMAL → NUMB → SLEEPING`

Este é um ciclo conceitual, não uma sequência obrigatória. O percurso entre estados dependerá da presença, distância e movimento do visitante.

**NUMB não será uma faixa rígida de distância.** Será uma transição comportamental relacionada ao afastamento e à redução gradual da tensão.

Se o visitante retornar antes de a animação de fechamento terminar, a transição deverá ser interrompida ou revertida naturalmente, evitando reiniciar todo o despertar sem necessidade.

### Animações de despertar e repouso

O despertar deverá combinar abertura visual dos olhos com três ou quatro piscadas rápidas.

O adormecimento deverá fechar os olhos progressivamente. O fechamento será desenhado nos próprios displays; não implica a construção de pálpebras mecânicas.

Após a animação de fechamento, os displays poderão ser apagados. O desligamento não deverá substituir a animação: primeiro os olhos fecham graficamente, depois ocorre o apagamento.

### BLACKOUT não é SLEEPING

O **BLACKOUT** da implementação experimental existente foi acrescentado para reduzir o tempo em que os pixels permanecem continuamente iluminados. Ele cria intervalos temporários de descanso dos pixels sem alterar as cores ou representar o fechamento dos olhos.

O futuro estado **SLEEPING** é comportamental e visual: a personagem adormece, executa uma animação de fechamento e só então os displays são apagados.

São mecanismos com objetivos diferentes e não devem ser tratados como equivalentes.

### Auditoria da versão experimental

O arquivo `Pupil_Gaze.zip` foi identificado como candidato a uma evolução posterior da implementação, contendo referências aos comportamentos **STRESSED** e **BLACKOUT**.

Antes de adotá-lo como versão oficial, será necessário:

- comparar o código com o baseline congelado 002C;
- identificar exatamente as alterações de comportamento e renderização;
- confirmar que a inicialização dos dois displays foi preservada;
- compilar com as versões corretas das bibliotecas;
- validar em hardware os dois displays e todos os estados.

Até essa auditoria, o 002C permanece como referência histórica congelada. O ZIP é apenas um candidato, não uma versão oficial validada.

## Arquitetura HL-05 — Dual GC9A01 / Independent CS

Foram recebidos os arquivos `LGFX_DinoKame.h`, `LGFX_DinoKame.cpp` e `PinConfig.h`, associados à arquitetura HL-05, baseada em LovyanGFX, barramento SPI2 compartilhado e sinais CS independentes para cada display.

A configuração de pinos informada é:

| Sinal | GPIO |
|---|---:|
| SCK | 10 |
| MOSI | 11 |
| DC | 12 |
| RESET | 13 |
| CS esquerdo | 5 |
| CS direito | 21 |

Resolução informada: 240 × 240 por display.

**Status: recebido, pendente de auditoria e validação.** Os arquivos HL-05 ainda não estão publicados neste repositório. Antes de considerar essa arquitetura como baseline, será necessário revisar a configuração LovyanGFX, conferir as dependências e compilar o projeto, além de testar a inicialização e o controle independente dos dois módulos no hardware efetivamente utilizado.

A HL-05 não substitui nem altera retroativamente a configuração validada do POC-KAME-EYE-002C.

## Maria Joaquina Digital

Também está prevista uma possível versão inteiramente digital da personagem, exibida em um monitor ou TV. A intenção é permitir que outras pessoas experimentem a Maria Joaquina sem precisar possuir a caveira física ou os displays GC9A01.

### Digital Basic — conceito inicial

Componentes previstos:

- computador ou notebook;
- monitor ou TV;
- Arduino;
- um sensor ultrassônico SR4;
- aplicação Maria Joaquina Digital.

Nesta configuração, o Arduino e o sensor forneceriam informações de distância à aplicação. A personagem seria renderizada na tela do computador.

Esta é uma proposta de arquitetura, ainda sem implementação ou validação. O protocolo de comunicação, a frequência de leitura, o tratamento de leituras inválidas e o comportamento da aplicação ainda deverão ser definidos.

Com um único sensor, a Digital Basic poderá reagir à presença e à distância, mas não terá informação suficiente para determinar a posição lateral da pessoa. O olhar poderá reagir à aproximação e ao afastamento, sem rastreamento espacial lateral.

### Digital Advanced — evolução com localização espacial

A versão avançada poderá utilizar múltiplos sensores ou outra tecnologia de localização para obter informação espacial sobre o visitante. Com esses dados, a aplicação poderá estimar sua posição lateral e orientar o olhar de forma coerente.

Essa evolução é conceitual e permanece sem implementação ou validação. A tecnologia de localização, a disposição dos sensores, a fusão das leituras e a interface entre o controlador de presença e a aplicação ainda deverão ser definidos.

## Próximas etapas

1. Auditar o `Pupil_Gaze.zip` e identificar a versão real do código.
2. Receber e publicar os arquivos HL-05 com sua documentação de dependências.
3. Compilar e validar a arquitetura de dois displays com CS independentes.
4. Definir a lógica de transição entre estados e as animações de despertar/repouso.
5. Prototipar a leitura de distância e a resposta comportamental.
6. Separar a implementação física da aplicação Maria Joaquina Digital, reutilizando a mesma lógica comportamental sempre que possível.
7. Definir os requisitos e a estratégia de localização espacial da Digital Advanced, sem atribuir rastreamento lateral à configuração de sensor único.

A evolução deverá preservar o 002C como marco histórico e criar novas versões identificáveis, sem sobrescrever o código congelado.

## Resultado

Maria Joaquina foi instalada no Arthuween 2026 e fez muito sucesso com o público.

A validação deixou de ser apenas técnica: o comportamento foi observado em uma instalação cenográfica real.

## Código

`POC-KAME-EYE-002C_IrisGaze_Numb_Lifeless.ino` é a cópia versionada do código-base funcional.

---

### 🤖 Human Designed. AI Assisted.

This project was designed and developed by humans with the assistance of artificial intelligence. Technical decisions, experimentation, validation and final implementation remained under human direction.
