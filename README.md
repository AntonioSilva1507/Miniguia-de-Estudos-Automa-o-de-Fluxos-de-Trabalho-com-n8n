# 📓 Miniguia de Estudos: Automação de Fluxos de Trabalho com n8n

## 🎯 1. Contexto e Objetivos

Neste NotebookLM, exploro o ecossistema do **n8n**, uma ferramenta poderosa de automação de fluxo de trabalho baseada em nós (node-based). 

**Meus principais objetivos de estudo com este material são:**
* Compreender os conceitos fundamentais do n8n (Nodes, Triggers, Workflows).
* Entender como estruturar automações que conectam diferentes APIs e serviços de forma autônoma.
* Criar uma base de conhecimento rápida para consultar durante o desenvolvimento de projetos práticos de automação para clientes.

---

## 📚 2. Curadoria de Fontes

Para alimentar o NotebookLM e garantir que a IA tivesse um contexto sólido, técnico e direto ao ponto, utilizei as seguintes fontes abertas em formato PDF/Texto (extraídas das documentações e guias oficiais):

1. **https://docs.n8n.io/data/**: Documentação oficial sobre a arquitetura da plataforma e como os dados fluem entre os nós.
2. **https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/**: Artigo técnico detalhando como receber e enviar requisições HTTP para sistemas externos.
3. **https://docs.n8n.io/advanced-ai/examples/introduction/**: Guia sobre o uso dos nós de "Advanced AI" para incorporar modelos de linguagem em fluxos automatizados.

---

## 🛠️ 3. Engenharia de Prompts

Durante a interação com o NotebookLM, testei diferentes abordagens para extrair as melhores explicações. Abaixo está o registro do meu processo ("troubleshooting" e refinamento de prompts):

* **Tentativa 1 (Prompt Básico):** 
  > *"O que é n8n e como ele funciona?"*
  * **Resultado:** A IA deu uma resposta muito genérica, parecendo um texto de marketing. Não servia para um estudo técnico aprofundado.

* **Tentativa 2 (Prompt Contextualizado):** 
  > *"Com base no documento 'Core Concepts', explique a diferença entre um Trigger Node e um Action Node no n8n. Dê um exemplo prático de um fluxo simples."*
  * **Resultado:** Melhorou bastante. A IA explicou os conceitos, mas o exemplo prático inventou nós que não existiam nativamente nas fontes fornecidas.

* **Tentativa 3 (Prompt Estruturado e Delimitado - O Vencedor):** 
  > *"Atuando como um Engenheiro de Automação Sênior, resuma os fundamentos do n8n usando estritamente os documentos fornecidos. Estruture a resposta em: 1. Definição de Workflow, 2. O papel do JSON na passagem de dados, 3. Como os Webhooks iniciam processos. Use bullet points para facilitar a leitura."*
  * **Resultado:** Resposta cirúrgica, tecnicamente correta e baseada apenas nos fatos dos PDFs curados.

---

## 📖 4. Miniguia de Estudo

### Resumos Estruturados
* **A Arquitetura Visual:** O n8n opera através de uma interface visual onde cada etapa de um processo é um "Nó" (Node). Um conjunto de nós interligados forma um "Workflow".
* **A Linguagem dos Dados:** A comunicação entre os nós é feita quase exclusivamente via formato **JSON**. A saída de um nó se torna automaticamente a entrada (input) do nó seguinte.
* **Flexibilidade e Código:** Embora seja uma plataforma *low-code*, o n8n permite a inserção de nós de "Code" (geralmente usando JavaScript) para manipulação complexa de dados que os nós padrão não resolvem sozinhos.

### Glossário de Conceitos
* **Workflow:** O fluxo completo de automação; a "receita" que conecta todos os serviços.
* **Node (Nó):** Uma etapa individual dentro do workflow. Pode ser uma ação (enviar um email) ou uma lógica (If/Else).
* **Trigger Node:** O nó que inicia a automação. Ele fica "escutando" um evento acontecer (ex: um novo email chegar, um agendamento de horário, um webhook ser ativado).
* **Webhook:** Um ponto de entrada (URL) que permite que sistemas externos enviem dados para dentro do seu workflow no n8n em tempo real.
* **Credentials:** O sistema seguro do n8n para armazenar chaves de API, tokens e senhas, permitindo que os nós se autentiquem em serviços de terceiros sem expor dados sensíveis no fluxo.

### 🔄 Prompts Reutilizáveis para Revisão
Guarde estes prompts para usar no NotebookLM (ou em outras IAs como o Gemini) sempre que precisar revisar o tema:
1. *"Gere um quiz de 5 perguntas de múltipla escolha sobre [CONCEITO/FERRAMENTA] com base nos meus documentos. Mostre o gabarito apenas no final."*
2. *"Estou tentando conectar o n8n com a API do [NOME DO SISTEMA]. Com base nas boas práticas de Webhooks e requisições HTTP, quais são os 3 passos principais que devo configurar?"*
3. *"Explique o conceito de [TERMO TÉCNICO] usando uma analogia simples do dia a dia, como se estivesse explicando para alguém que trabalha na administração de uma escola."*

---
*Projeto desenvolvido para o Desafio de Projeto da DIO - Trilha de Inteligência Artificial.*
