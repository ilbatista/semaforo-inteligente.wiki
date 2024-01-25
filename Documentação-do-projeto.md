## Controle de versões

<div align="center">

| Versão | Data | Autor | Notas |
|--|--|--|--|
| 1 | 05/12/2023 | Jéssica Frocel |  |
| 2 | 14/12/2023 | Jéssica Frocel |  |
| 3 | 17/01/2023 | Ives Lima |  |
| 4 | 18/01/2023 | Jéssica Frocel |  |
| 5 | 25/01/2023 | Jéssica Frocel |  |

</div>

## Objetivo desta documentação

Atribuir responsáveis e descrever de forma clara a estrutura do projeto, bem como seu andamento, requisitos, objetivos e informações orçamentárias, seguindo o sistema [5W2H](https://escritoriodeprojetos.com.br/5w2h/).

## Why? Por que?

### Situação atual e justificativa

O semáforo inteligente visa promover a acessibilidade, servindo como um meio barato e eficiente. Observa-se que a obrigatoriedade oriunda de normativos como a Resolução n.º 401 de 16/06/2021 tem forçado estados e municípios a se adequarem quanto as ferramentas de inclusão utilizadas para a transposição das chamadas barreiras urbanas.  

O custo destes recursos, em pesquisa de mercado, se apresentou elevado, principalmente por conta da origem de fabricação de alguns destes, como o “semáforo com parada para pedestres visualmente sinalizada”, o qual, embora represente um avanço, não oferta mais do que indicadores para o pedestre visualmente apto.  

Deste modo, indivíduos com deficiência visual seletiva de cor (daltonismo) ou perca de visão (parcial ou total) permanecem desassistidos pela tecnologia atualmente implementada. Assim, percebendo tal lacuna é que se propõe a criação de um Semáforo Inteligente Acessível, capaz de emitir um feedback sonoro de auxílio à pessoa com perda visual, bem como mensagens e códigos para aqueles com daltonismo ou deficiência auditiva, de modo que possam utilizar as vias públicas com maior segurança.

### Objetivos SMART e critérios de sucesso

O projeto será considerado um sucesso se atender a todos os critérios de aceitação das entregas, respeitar as restrições e cumprir o cronograma de execução e atender principalmente os objetivos abaixo:

- Promover acessibilidade no trânsito;
- Promover maior segurança (redução do número de acidentes);
- Barateamento dos custos de implantação (projeto, mão-de-obra e recursos nacionais).

## What? O que?

### Entregas esperadas

- [x] Auxílio sonoro para pedestres portadores de deficiência visual;
- [x] Auxílio visual para pedestres portadores de deficiência auditiva;
- [ ] Disposição alternativa da iluminação, visando auxiliar os pedestres e motoristas portadores de daltonismo;
- [ ] Funcionalidade de monitoramento remoto do status do(s) semáforo(s). 

### Requisitos das principais entregas

- [x] Protótipo do circuito empregando todos os componentes básicos (luzes, tela, botão, alto-falante);
- [x] Apresentação do protótipo com os features básicos em funcionamento, os quais:
  - Semáforo para pedestres utilizando timer;
  - Tela exibindo o status do semáforo;
  - Alto-falante reproduzindo feedback sonoro do status do semáforo.
- [x] Revisão do protótipo conforme sugestões de melhoria apontadas durante a primeira apresentação;
- [x] Apresentação da revisão do protótipo empregando as melhorias apontadas;
- [ ] Elaboração da próxima revisão, já empregando os features propostos durante a última apresentação;
- [ ] Apresentação da revisão seguinte empregando as melhorias apontadas;
- [ ] Elaboração e execução do protótipo em hardware real;
- [ ] Apresentação do protótipo real em funcionamento.

## Who? Quem?

### Partes interessadas do projeto

O projeto destina-se para a apresentação à equipe docente do Departamento Acadêmico de Ciência da Computação da Universidade Federal de Rondônia, e à equipe parceira da Samsung Ltda.

## Where? Onde?

O projeto será realizado nas dependências da Universidade Federal de Rondônia.

## How? Como?

### Premissas

- Utilizar apenas plataformas open-source;
- Garantir o máximo de acessibilidade, em acordo com a legislação vigente;
- Priorizar a redução de custos e o uso de tecnologia nacional;
- Fomentar a indústria tecnológica nacional.

### Estrutura analítica do projeto

T.B.D.

### Restrições

- Limitações por parte da plataforma Arduino;
- Limitações na oferta de componentes nacionalmente.

### Riscos

- Aumento dos custos mediante a importação de componentes.

## When? Quando?

O projeto deve ser finalizado no período de 05 meses de duração doprojeto institucional NavTech - Samsumg.

<div align="center">

|      Etapas de Planejamento     | Novembro | Dezembro | Janeiro | Fevereiro | Março |
|:-------------------------------:|:--------:|:--------:|:-------:|:---------:|:-----:|
|     Definição dos parâmetros    |     x    |     x    |         |           |       |
|      Elaboração do projeto      |          |     x    |    x    |           |       |
|   Criação do protótipo virtual  |          |          |    x    |     x     |       |
| Criação do modelo miniaturizado |          |          |         |     x     |       |
|   Apresentação do modelo final  |          |          |         |           |   x   |

</div>

## How much? Custos?

Tabela de custos parciais:

<div align="center">

| Unidade |          Peça          | Valor unidade | Necessário | Adquiridos | Valor |
|:-------:|:----------------------:|:-------------:|:----------:|:----------:|:-----:|
|       1 | Matriz LED 256x256mm        |            67 |          5 |            |       |
|       1 | Controlador de led 12 portas |            75 |          1 |            |       |
|       1 | Placa ESP32 + breakout             |            50 |          1 | x          |    50 |
|       1 | Protoboard             |             9 |          2 | x          |    18 |
|       1 | LCD LCD1602                    |          9,25 |          2 | x          |  18,5 |
|       1 | Buzzer                 |          5,69 |          1 | x          |  5,69 |
| 1 kit   | LED                    |          18,8 |          1 | x          |  18,8 |
| 1 kit   | Shift register 8-bits 74HC595        |          6,12 |          1 | x          |  6,12 |
|  Total  |                        |               |            |            |    117,11   |

</div>