<img src="./assets/painel-luis/hero.svg" alt="Luis Carlos, estudante de Análise e Desenvolvimento de Sistemas. Portfólio de automação e desenvolvimento web.">

# Luis Carlos | Automação, dados e soluções digitais

**n8n · Python · SQL · APIs REST · Docker · Desenvolvimento web**

Transformo processos repetitivos em soluções organizadas, testáveis e reproduzíveis. Meu foco é integrar sistemas, validar dados e criar relatórios úteis para equipes de operações, suporte técnico e negócios.

[**Portfólio interativo**](https://luis-carlos-dev.lunarmango4096.chatgpt.site) · [Conheça meu LinkedIn](https://www.linkedin.com/in/luis-carlos-silva-rodrigues-98810a397/) · [Explore meus repositórios públicos](https://github.com/luiscarlos15987-maker?tab=repositories)

## 01 / O que posso ajudar a construir

| Solução | Aplicação prática |
| --- | --- |
| **Automação de processos (n8n)** | Consulta de APIs, validação de registros, fluxos com aprovação e relatórios periódicos. |
| **Análise de dados (Python e SQL)** | Organizar CSVs, conferir indicadores, identificar inconsistências e visualizar resultados. |
| **Suporte técnico e IA aplicada** | Triagem de chamados, organização de diagnósticos e respostas com referência a documentos. |
| **Desenvolvimento web** | Interfaces claras, responsivas e protótipos de painéis para operações. |

Sou estudante de Análise e Desenvolvimento de Sistemas (ADS), com experiência anterior em varejo, atendimento e atividades de suporte CPD. Estou aberto a oportunidades de estágio em tecnologia, automação, dados e desenvolvimento web, preferencialmente remoto, e a conversas sobre projetos-piloto com empresas.

## 02 / Portfólio em destaque

<p>
<a href="https://github.com/luiscarlos15987-maker/Cinco-agentes-de-IA"><img src="./assets/painel-luis/projeto-1.svg" width="48%" alt="Cinco agentes de IA: Validação de dados, relatório e auditoria. n8n  ·  Docker  ·  REST"></a>
<a href="https://github.com/luiscarlos15987-maker/demonstracoes-automacao-ia"><img src="./assets/painel-luis/projeto-2.svg" width="48%" alt="Demos de automação e IA: Quatro protótipos locais com testes. Python  ·  Testes  ·  HTML"></a>
</p>
<p>
<a href="https://github.com/luiscarlos15987-maker/portfolio-ia-varejo-suporte"><img src="./assets/painel-luis/projeto-3.svg" width="48%" alt="Python e SQL para varejo: De arquivos CSV a consultas e relatórios. Python  ·  SQLite  ·  CSV"></a>
<a href="https://github.com/luiscarlos15987-maker/angular-primeiro-projeto"><img src="./assets/painel-luis/projeto-4.svg" width="48%" alt="Primeira aplicação Angular: Apresentação acadêmica com componentes. Angular  ·  TypeScript  ·  CSS"></a>
</p>

### 1. Sistema multiagente com n8n — da API ao relatório

[**Ver código, workflow e documentação →**](https://github.com/luiscarlos15987-maker/Cinco-agentes-de-IA)

**Problema:** dados vindos de um sistema precisam ser conferidos e transformados em informação útil, em vez de serem revisados registro por registro manualmente.

**Solução:** um pipeline que consulta dados de uma API, faz verificações determinísticas e organiza a análise em cinco etapas de IA, com revisão humana.

<details>
<summary><strong>Ver arquitetura, demonstração e evidências</strong></summary>

**Como funciona:**

1. O workflow recebe dados fictícios da API pública JSONPlaceholder.
2. JavaScript valida campos, IDs, duplicações e sintaxe básica de e-mail.
3. Cinco agentes especializados fazem triagem, avaliam qualidade, analisam indicadores, redigem relatório e auditam afirmações.
4. O fluxo gera um arquivo TXT para revisão do operador.
5. Testes locais e GitHub Actions verificam a estrutura, os nós Code e a ausência de credenciais embutidas.

**Tecnologias:** n8n, JavaScript, JSON, APIs REST, Docker, Python, Node.js, GitHub Actions.

**Aplicação em negócios:** conferência de cadastros e exportações, relatórios operacionais e controle de qualidade de dados. A validação prévia ajuda a evitar que registros inconsistentes sejam usados sem revisão.

**Evidência:** execução manual ponta a ponta documentada em 27/11/2026 e verificações automatizadas do workflow. [Notas da versão](https://github.com/luiscarlos15987-maker/Cinco-agentes-de-IA/blob/main/docs/VERSAO_1_0.md) · [Histórico de CI](https://github.com/luiscarlos15987-maker/Cinco-agentes-de-IA/actions).

**Demonstração:** importar o JSON sanitizado no n8n, configurar credenciais próprias e um diretório permitido, executar com exemplos fictícios e conferir o relatório. Os testes de estrutura e JavaScript podem ser executados sem chave de IA.

**Status:** demonstração técnica. Não é serviço em produção, não comprova qualidade semântica do modelo nem garantia de economia ou disponibilidade.

</details>

### 2. Inteligência operacional no varejo — dados, suporte e atendimento

[**Ver código e exemplos →**](https://github.com/luiscarlos15987-maker/portfolio-ia-varejo-suporte)

**Problema:** vendas em planilhas, perguntas recorrentes sobre procedimentos e chamados de suporte dispersos dificultam a tomada de decisão.

**Solução:** cinco demonstrações locais em Python, usando informações fictícias, com consultas SQL, recuperação de fontes, interface web e triagem revisável.

<details>
<summary><strong>Ver módulos, exemplos e testes</strong></summary>

| Módulo | Como demonstra valor |
| --- | --- |
| **Relatório de vendas** | Valida CSV, processa valores em centavos, consulta SQLite e apresenta faturamento ou unidades por setor. |
| **Busca com fontes** | Recupera trechos do manual por palavras da pergunta; pede mais evidência em vez de inventar respostas sem correspondência. |
| **Painel de suporte** | Interface local com autenticação temporária, limitação de consultas e opção separada de redação com modelo local. |
| **Experimento supervisionado** | Valida exemplos de treinamento e teste para classificação de chamados. Treinamento real ainda depende de checkpoint e medição. |
| **Atendimento comercial** | Triagem de orçamento e reunião e rascunho de retorno, mantendo confirmação e envio com o operador. |

**Passo a passo da demonstração:** abrir o repositório no VS Code; executar `py -3.12 dados.py exemplos/vendas.csv "Qual o faturamento por setor?"`; comparar os valores do exemplo (Mercearia R$ 25,00 e Hortifruti R$ 15,00); experimentar a busca e conferir as fontes. Os resultados são do conjunto fictício.

**Tecnologias:** Python, SQL, SQLite, CSV, HTML e opção de Ollama local.

**Qualidade:** 11 testes aprovados na revisão de 22/12/2026, abrangendo dados inválidos, cálculos, referências, consentimento, autenticação, limite de uso e indisponibilidade de modelo.

**Aplicação em negócios:** relatórios de loja, operações de estoque, base de conhecimento, atendimento inicial e suporte interno. Para produção, seriam necessários dados autorizados, autenticação adequada, homologação e monitoramento.

**Status:** piloto local. A geração com modelo real e o ajuste dos pesos não foram homologados nessa revisão.

</details>

### 3. Laboratório de automação — quatro soluções demonstráveis

[**Abrir o laboratório e seus quatro projetos →**](https://github.com/luiscarlos15987-maker/demonstracoes-automacao-ia)

Quatro protótipos independentes para mostrar como a automação pode apoiar vendas, suporte, produção de conteúdo e organização de tarefas, sem depender de API paga na demonstração.

<details>
<summary><strong>3.1 Central de Propostas — orçamento com aprovação e histórico</strong></summary>

**Problema:** preparar orçamentos, alterar valores e evitar envios duplicados.

**Como resolve:** recebe um pedido fictício, calcula mão de obra, materiais, despesas e reserva em centavos, cria uma revisão, solicita aprovação do conteúdo exato e registra a simulação. Uma revisão editada exige nova autorização; a mesma versão não gera dois registros de envio.

**Exemplo:** a demonstração de instalação tem total fictício de R$ 220,00. Abra o README, crie um banco SQLite de teste, aprove o hash e simule a proposta duas vezes para observar o controle de duplicação.

**Tecnologia e evidência:** Python, SQLite, SHA-256 para vincular a aprovação à revisão e 9 testes registrados. Pode auxiliar negócios de serviços em um futuro piloto.

**Limites:** não envia mensagens, não emite nota fiscal e não tem autenticação multiusuário ou integração n8n real.

[Ver demonstração e comandos →](https://github.com/luiscarlos15987-maker/demonstracoes-automacao-ia/tree/main/central-propostas-demo)

</details>

<details>
<summary><strong>3.2 Suporte técnico — triagem e relatório de diagnóstico</strong></summary>

**Problema:** chamados técnicos sem informações padronizadas dificultam identificar o que verificar primeiro.

**Como resolve:** resume achados, propõe verificações manuais e gera relatório HTML/JSON. A demonstração usa dados inventados, sem coletar informações da máquina nem realizar reparos automáticos.

**Como experimentar:** na pasta do projeto, execute `py -3 main.py --simular --avancado --saida demo-relatorios` e abra o relatório HTML indicado no terminal.

**Tecnologia e evidência:** Python; 48 testes offline registrados. A versão demonstrativa separa diagnóstico de ação e mantém relatórios reais fora do Git.

**Limites:** não é ferramenta de reparo nem garantia de saúde de equipamentos.

[Ver demonstração e segurança →](https://github.com/luiscarlos15987-maker/demonstracoes-automacao-ia/tree/main/ai-tech-support-demo)

</details>

<details>
<summary><strong>3.3 Análise de vídeo — organização de cortes curtos</strong></summary>

**Problema:** localizar trechos aproveitáveis em legendas longas pode demorar.

**Como resolve:** lê legendas SRT/WebVTT fornecidas localmente, agrupa falas próximas e sugere intervalos de 12 a 35 segundos para revisão, com início, fim e texto de apoio. O FFprobe é opcional para validar dimensões e duração do arquivo.

**Como experimentar:** execute `py -3 analise.py --exemplo` para gerar candidatos em JSON a partir de falas fictícias.

**Tecnologia e evidência:** Python, regras locais, JSON; 13 testes registrados. Nenhuma chave de API necessária na demonstração.

**Limites:** não gera, transcreve, corta nem publica vídeos automaticamente; sugestões não preveem alcance.

[Ver demonstração →](https://github.com/luiscarlos15987-maker/demonstracoes-automacao-ia/tree/main/analise-video-local)

</details>

<details>
<summary><strong>3.4 Escritório IA — painel interativo de tarefas</strong></summary>

**Problema:** visualizar funções, filas, bloqueios e aprovações de uma equipe de automação em um só lugar.

**Como resolve:** painel com oito mesas, filtros por estado, anotações e importação de JSON local. Abra o HTML no navegador, selecione uma mesa e experimente a importação de exemplo.

**Tecnologia e evidência:** HTML, CSS, JavaScript e testes de interação em DOM simulado, incluindo filtros, seleção, validação de JSON e restauração.

**Limites:** simulação visual; não executa nem monitora agentes em tempo real e não preserva anotações após recarregar.

[Ver demonstração →](https://github.com/luiscarlos15987-maker/demonstracoes-automacao-ia/tree/main/escritorio-ia-local)

</details>

### 4. Desenvolvimento web com Angular e TypeScript

[**Ver código →**](https://github.com/luiscarlos15987-maker/angular-primeiro-projeto)

**Problema:** construir uma interface organizada e aprender a separar apresentação e lógica em componentes.

**Solução:** primeira aplicação acadêmica em Angular, com componentes, interpolação em TypeScript e estrutura de apresentação.

<details>
<summary><strong>Ver execução e evolução técnica</strong></summary>

1. Clone ou baixe o projeto pelo GitHub.
2. Instale as dependências conforme o ambiente Angular.
3. Execute `ng serve` e abra `http://localhost:4200/`.
4. Explore a estrutura de componentes; use `ng build` para iniciar a compilação e `ng test` para a suíte configurada.

**Tecnologias:** Angular, TypeScript, HTML, CSS e Angular CLI.

**Aplicação:** base de aprendizado para interfaces de painéis, landing pages e aplicações web.

**Status:** exercício acadêmico de apresentação. Este repositório não contém autenticação ou login de produção.

</details>

### 5. Projetos integrados ADS — modelagem, cadastro e banco de dados

[**Ver projetos acadêmicos →**](https://github.com/luiscarlos15987-maker/projeto_integrados_ads)

**Problema:** entender requisitos de sistema e organizar dados para operações de cadastro, consulta e avaliação.

**Solução:** Clínica Vida+ (cadastro, busca, listagem e estatísticas em memória), CAMC (wireframe de avaliação em três cliques), exemplos SQL/MySQL, diagrama UML e planejamento de backlog.

<details>
<summary><strong>Ver etapas, testes e limites</strong></summary>

1. Execute `python vida_plus/main.py` com dados fictícios.
2. Experimente cadastrar e pesquisar registros.
3. Confira as funções com `python -m unittest discover -s tests -v`.
4. Abra `camc/wireframe.html` no navegador e explore a avaliação.
5. Consulte os exemplos MySQL e os documentos de modelagem.

**Tecnologias:** Python, HTML, SQL/MySQL, UML, PlantUML e Git.

**Evidência:** 5 testes Python aprovados na revisão de 22/12/2026.

**Limites:** exercício acadêmico; nenhum prontuário real, sistema médico em produção ou servidor MySQL validado. Dados pessoais acadêmicos ficam fora do repositório.

</details>

### 6. Analisador de gastos — organização financeira em Python

[**Ver projeto →**](https://github.com/luiscarlos15987-maker/ps2025)

**Problema:** ter uma visão clara do salário comprometido com despesas comuns.

**Solução:** exercício Python que recebe valores de salário e despesas, calcula totais, saldo, percentuais e identifica categorias que mais consomem o orçamento.

<details>
<summary><strong>Ver lógica e próximos passos</strong></summary>

1. Informe valores de salário, aluguel, alimentação, transporte e internet.
2. Calcule o total comprometido e o saldo disponível.
3. Compare percentuais por categoria e identifique o maior gasto.
4. Revise os alertas e as recomendações básicas.

**Tecnologias:** Python, Git e VS Code.

**Aplicação:** automatizar cálculos repetitivos e preparar uma base para relatórios simples de despesas.

**Status:** projeto de aprendizado em revisão da validação de entradas; não é consultoria ou recomendação financeira profissional.

</details>

## 03 / Meu processo de trabalho

**Entender → modelar → construir → testar → documentar → revisar.**

- **Requisitos:** identificar tarefa repetitiva, dados de entrada e saída desejada.
- **Implementação:** escolher a solução mais simples, separar regras e integrações e manter código versionado.
- **Qualidade:** testar casos normais, dados incompletos, falhas e duplicidade; registrar limitações.
- **Segurança:** não incluir credenciais ou informações pessoais nos exemplos públicos; usar aprovação humana para ações importantes.
- **Entrega:** documentar execução, evidências e pontos pendentes para facilitar reprodução e evolução.

## 04 / Stack técnica

**Automação:** `n8n` · `Docker` · `APIs REST` · `JSON`  
**Dados:** `Python` · `SQL` · `SQLite` · `CSV`  
**Web:** `Angular` · `TypeScript` · `JavaScript` · `HTML` · `CSS`  
**Qualidade e ferramentas:** `Testes automatizados` · `GitHub Actions` · `Git` · `GitHub` · `VS Code`

## 05 / Vamos conversar?

Se você é recrutador e busca um profissional em início de carreira, explore os estudos de caso e os testes documentados. Se sua empresa tem um processo manual que gostaria de automatizar, podemos conversar sobre um piloto de escopo reduzido, com metas e critérios de validação definidos antes de começar.

[**Fale comigo pelo LinkedIn →**](https://www.linkedin.com/in/luis-carlos-silva-rodrigues-98810a397/)

> Os projetos públicos usam dados fictícios ou acadêmicos. Os números de testes correspondem às versões e ao escopo registrados, e não representam contratos, clientes reais, certificação de segurança ou garantia de resultados. Nenhum repositório privado foi publicado nesta apresentação.

A atividade real de desenvolvimento pode ser consultada no gráfico nativo do GitHub abaixo.
