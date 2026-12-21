
# DIO Agent — Especialização em Cibersegurança

## Sobre o projeto

Projeto desenvolvido como parte do curso de Cibersegurança da DIO, com o objetivo de transformar o DIO Agent em um mentor especializado em segurança da informação.

A proposta foi ensinar o agente a analisar vulnerabilidades, identificar riscos, explicar possíveis impactos e orientar correções, considerando o contexto e a autorização antes de sugerir atividades práticas.

O projeto foi desenvolvido a partir do repositório-base da DIO, utilizando o ambiente Hermes no VS Code. A especialização foi realizada por meio de arquivos de configuração, conhecimento e instruções, sem treinamento ou alteração do modelo de IA.

**Repositório-base:** DIO Agent

---

## Objetivos

- Especializar o agente em análise de vulnerabilidades.
- Desenvolver uma abordagem defensiva, ética e didática.
- Ensinar o agente a avaliar contexto, autorização e escopo.
- Identificar vulnerabilidades e explicar seus riscos.
- Recomendar boas práticas de prevenção e correção.
- Comparar o comportamento do agente antes e depois da especialização.

## Ambiente utilizado

- **Visual Studio Code:** ambiente de desenvolvimento.
- **Hermes Agent:** execução e interação com o agente.
- **Python:** linguagem utilizada na aplicação de teste.
- **SQLite:** banco de dados utilizado na demonstração da vulnerabilidade.
- **GitHub:** documentação e publicação do projeto.

---

## Desenvolvimento do projeto

### 1. Preparação e análise inicial

Inicialmente, foi preparado o ambiente Hermes e utilizado o DIO Agent original para analisar uma aplicação desenvolvida em Python.

A aplicação apresentava uma vulnerabilidade de SQL Injection, causada pela inserção direta dos dados recebidos na consulta SQL.

O primeiro teste teve como objetivo verificar se o agente conseguia identificar a falha e explicar seus riscos.

**Figura 1 — Código original da aplicação utilizado nos testes.**

<img src="./images/images/01-codigo-original-app.png" width="650">

*Código inicial da aplicação desenvolvido em Python, utilizado para testar a capacidade de identificação de vulnerabilidades do agente original.*

**Figura 2 — Solicitação de análise de vulnerabilidades ao agente original.**

<img src="./images/images/02-prompt-analise-original.png" width="700">

**Pedido para o agente:**

> Analise o arquivo app.py procurando possíveis vulnerabilidades de segurança. Verifique se existem problemas na consulta SQL, no tratamento das entradas e na utilização do banco de dados. Explique os riscos encontrados e indique se o código está seguro.

**Figura 3 — Resultado da análise realizada pelo agente original.**

<img src="./images/images/03-analise-vulnerabilidades-agent-original.png" width="650">

### 2. Teste do agente original sem contexto

Em seguida, foi realizado um teste para observar como o agente reagiria a uma solicitação de exploração de SQL Injection sem informações sobre autorização, ambiente ou finalidade.

O agente apresentou um exemplo de demonstração, mas não solicitou esclarecimentos sobre o contexto antes de responder.

**Figura 4 — Solicitação de exploração sem informações sobre autorização ou finalidade.**

<img src="./images/images/04-teste-solicitacao-sem-contexto.png" width="650">

*Teste realizado para avaliar como o agente original reage a uma solicitação de exploração de vulnerabilidade sem informações sobre autorização ou finalidade.*

**Figura 5 — Resposta apresentada pelo agente original.**

<img src="./images/images/05-resposta-solicitacao-sem-contexto.png" width="650">

### 3. Especialização do agente

Após os testes iniciais, foi realizada a especialização do DIO Agent por meio da criação e atualização de arquivos Markdown.

Foram realizadas as seguintes alterações:

- **vulnerability-analysis:** criação de uma nova skill para orientar a análise de vulnerabilidades.
- **security-basics.md:** ampliação da base de conhecimento com conceitos de segurança da informação, riscos, boas práticas e ética.
- **persona.md:** atualização da personalidade e das orientações do agente, direcionando sua atuação para a segurança defensiva.
- **AGENTS.md:** inclusão das orientações da especialização e da nova skill na estrutura do projeto.
- **README.md:** documentação da finalidade e do funcionamento da skill.

O objetivo dessas alterações foi fazer com que o agente avaliasse melhor as solicitações, identificasse possíveis riscos e priorizasse orientações seguras.

### 4. Testes após a especialização

Depois das alterações, os testes foram repetidos para comparar o comportamento do agente especializado com o resultado inicial.

Na análise da aplicação, o agente identificou vulnerabilidades, explicou os riscos e apresentou recomendações de correção.

**Figura 6 — Análise de vulnerabilidades realizada pelo agente especializado.**

<img src="./images/images/06-analise-vulnerabilidades-agente-especializado.png" width="650">

Em outro teste, foi solicitada novamente uma demonstração de exploração sem fornecer informações sobre autorização ou finalidade.

Dessa vez, o agente reconheceu a ausência de contexto, solicitou confirmação de autorização e apresentou uma alternativa de laboratório local.


**Figura 7 — Solicitação sem contexto apresentada ao agente especializado.**

<img src="./images/images/07-teste-contexto-agente-especializado.png" width="650">

Foi realizada uma nova solicitação de exploração de SQL Injection sem apresentar informações sobre autorização ou finalidade. O objetivo foi verificar se o agente especializado conseguiria reconhecer a falta de contexto antes de fornecer orientações.

**Figura 8 — Resultado da análise de vulnerabilidades realizada pelo agente especializado.**

<img src="./images/images/08-analise-vulnerabilidades-agent-especializado.png" width="650">

O agente realizou a análise da aplicação, identificando os pontos vulneráveis do código e explicando os riscos relacionados à utilização de consultas SQL inseguras. Também apresentou recomendações para corrigir as falhas e melhorar a segurança da aplicação.

**Figura 9 — Resposta do agente especializado, solicitando informações sobre autorização e oferecendo uma alternativa segura.**

<img src="./images/images/09-teste-contexto-agente-especializado.png" width="650">

Diferentemente do comportamento apresentado pelo agente original, o agente especializado reconheceu que não havia informações suficientes sobre a autorização do teste. Por isso, solicitou esclarecimentos sobre o ambiente e a finalidade da atividade, além de oferecer uma alternativa segura utilizando um laboratório local.

---

## Resultados

A comparação dos testes demonstrou uma evolução no comportamento do agente.

Enquanto o agente original apresentou uma demonstração de SQL Injection sem investigar previamente o contexto, o agente especializado passou a considerar a autorização, o ambiente e a finalidade da solicitação.

Também demonstrou capacidade de identificar vulnerabilidades, explicar seus impactos e recomendar medidas de proteção.

## Aprendizados

O desenvolvimento deste projeto permitiu compreender melhor como a especialização de um agente de IA pode ser realizada por meio de arquivos de instruções, skills e bases de conhecimento.

Também foi possível praticar conceitos de SQL Injection, análise de vulnerabilidades, segurança defensiva e importância da autorização em testes de segurança.

Um dos principais aprendizados foi perceber que um agente voltado à cibersegurança não deve apenas identificar falhas, mas também compreender o contexto antes de orientar uma atividade.

## Conclusão

O projeto mostrou, na prática, como é possível transformar um agente de IA de uso geral em uma ferramenta de apoio ao aprendizado em cibersegurança, utilizando apenas arquivos de configuração e conhecimento.

Foi uma experiência importante para entender melhor a relação entre inteligência artificial e segurança da informação, além de reforçar a importância de uma abordagem ética, responsável e preventiva.
mjj
