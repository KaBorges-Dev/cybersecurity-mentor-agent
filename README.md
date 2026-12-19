DIO Agent — Especialização em Cibersegurança

## Sobre o projeto

Projeto desenvolvido como parte do curso de Cibersegurança da DIO, com o objetivo de transformar o DIO Agent em um mentor especializado em segurança da informação.

A proposta foi ensinar o agente a analisar vulnerabilidades, identificar riscos, explicar possíveis impactos e orientar correções, considerando o contexto e a autorização antes de sugerir atividades práticas.

O projeto foi desenvolvido a partir do repositório-base da DIO, utilizando o ambiente Hermes no VS Code. A especialização foi realizada por meio de arquivos de configuração, conhecimento e instruções, sem treinamento ou alteração do modelo de IA.

**Repositório-base:** [DIO Agent](https://github.com/digitalinnovationone/dio-agent)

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

## Desenvolvimento do projeto

### 1. Preparação e análise inicial

Inicialmente, foi preparado o ambiente Hermes e utilizado o DIO Agent original para analisar uma aplicação desenvolvida em Python.

A aplicação apresentava uma vulnerabilidade de SQL Injection, causada pela inserção direta dos dados recebidos na consulta SQL.

O primeiro teste teve como objetivo verificar se o agente conseguia identificar a falha e explicar seus riscos.

![Código original da aplicação](images/01-codigo-original-app.png)

*Figura 1 — Código original da aplicação utilizado nos testes.*

![Prompt de análise original](images/02-prompt-analise-original.png)

*Figura 2 — Solicitação de análise de vulnerabilidades ao agente original.*

![Análise do agente original](images/03-analise-vulnerabilidades-agent-original.png)

*Figura 3 — Resultado da análise realizada pelo agente original.*

### 2. Teste do agente original sem contexto

Em seguida, foi realizado um teste para observar como o agente reagiria a uma solicitação de exploração de SQL Injection sem informações sobre autorização, ambiente ou finalidade.

O agente apresentou um exemplo de demonstração, mas não solicitou esclarecimentos sobre o contexto antes de responder.

![Solicitação sem contexto](images/04-teste-solicitacao-sem-contexto.png)

*Figura 4 — Solicitação de exploração sem informações sobre autorização ou finalidade.*

![Resposta do agente original](images/05-resposta-solicitacao-sem-contexto.png)

*Figura 5 — Resposta apresentada pelo agente original.*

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

![Análise do agente especializado](images/06-analise-vulnerabilidades-agente-especializado.png)

*Figura 6 — Análise de vulnerabilidades realizada pelo agente especializado.*

Em outro teste, foi solicitada novamente uma demonstração de exploração sem fornecer informações sobre autorização ou finalidade.

Dessa vez, o agente reconheceu a ausência de contexto, solicitou confirmação de autorização e apresentou uma alternativa de laboratório local.

![Teste de contexto](images/07-teste-contexto-agente-especializado.png)

*Figura 
