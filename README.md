# 📘 Miniguia de Estudos: Data-Driven Marketing — BI e Análise de Dados na Performance de Campanhas com NotebookLM

## 🎯 Contexto e Objetivos
Neste projeto, explorei o uso do **NotebookLM** como uma ferramenta de aprendizagem ativa para aprofundar meus conhecimentos em inteligência de mercado e tomada de decisão baseada em dados. O objective principal deste caderno temático é compreender como o Business Intelligence (BI) e a análise de métricas de performance podem ser aplicados para otimizar campanhas publicitárias e impulsionar estratégias de negócios.

Com este material, busco demonstrar maturidade técnica na interpretação de dados de mercado, curadoria de fontes corporativas e engenharia de prompts voltada para a resolução de problemas de negócios e análise de dados.

---

## 📚 Curadoria de Fontes
Para alimentar a inteligência artificial do NotebookLM e garantir análises fundamentadas em negócios e tecnologia, selecionei as seguintes fontes:

1. **Métricas de Marketing Digital (Rock Content)** - Guia detalhando o cálculo e a análise de métricas essenciais como ROI (Retorno sobre Investimento) e CAC (Custo de Aquisição de Cliente). [Acessar Fonte](https://rockcontent.com/br/blog/metricas-de-marketing-digital/)
2. **Conceitos de Business Intelligence (Tableau)** - Artigo explicando como o BI transforma dados brutos em decisões estratégicas de negócios. [Acessar Fonte](https://www.tableau.com/pt-br/learn/articles/business-intelligence)
3. **Guia Completo sobre SQL (Alura)** - Artigo técnico que aborda o funcionamento de bancos de dados relacionais e como extrair informações estruturadas usando SQL. [Acessar Fonte](https://www.alura.com.br/artigos/o-que-e-sql)
4. **Introdução à Linguagem Python (Alura)** - Artigo introdutório sobre os conceitos do Python, destacando sua aplicação em análise de dados e automação de processos. [Acessar Fonte](https://www.alura.com.br/artigos/python)

---

## 🧠 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)
Abaixo estão documentados os testes de prompts realizados no NotebookLM para extrair insights analíticos das fontes fornecidas.

### 🔥 Prompt 1: O Teste Inicial (Foco em BI)
* **Prompt Utilizado:** *"Como o BI ajuda no marketing?"*
* **Resultado Obtido:** A IA trouxe uma resposta muito conceitual e teórica, sem focar nas ferramentas ou na parte técnica.
* **Lição Aprendida:** Falta de especificidade. Para análise de dados, os prompts precisam exigir o uso de métricas ou cenários lógicos.

### 🚀 Prompt 2: Refinado e Estruturado (Foco em SQL e Regras de Negócio)
* **Prompt Utilizado:** *"Agindo como uma Analista de Business Intelligence sênior, analise as fontes e explique como a métrica de CAC (Custo de Aquisição de Cliente) é calculada. Em seguida, descreva a lógica de como esses dados de clientes seriam estruturados em uma tabela SQL simples."*
* **Resultado Obtido:** Excelente. A IA detalhou a fórmula matemática do CAC com base nos textos e montou uma estrutura lógica de colunas (ID_Cliente, Custo_Campanha, Data) que simula o pensamento de banco de dados.

### ⚠️ Cicatrizes & Desafios (Troubleshooting)
* **Dificuldade com Código Puro:** O NotebookLM é excelente para analisar contextos textuais, mas ao pedir para ele gerar scripts complexos de Python, ele tendeu a fugir do escopo dos documentos de origem.
* **Como resolvi:** Entendi que o papel do NotebookLM neste estudo é consolidar a **lógica de negócios e conceitos estratégicos**, deixando a escrita de códigos brutos para ambientes de desenvolvimento específicos, limitando o prompt a pedir "a lógica por trás da automação com Python" e não o script final.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📌 Resumo Estruturado do Assunto
* **Visão Geral:** A cultura orientada a dados (Data-Driven) transforma a intuição publicitária em decisões baseadas em fatos e métricas reais. Utilizar ferramentas de BI permite monitorar o comportamento do consumidor em tempo real, identificando quais canais trazem o melhor retorno financeiro para a empresa.
* **Pontos-Chave:**
  * **Cultura Data-Driven:** Tomada de decisão baseada em evidências geradas por dados estruturados, reduzindo riscos de investimento.
  * **Extração e Automação:** A importância de entender linguagens como SQL (para coletar dados de bancos de dados) e Python (para automatizar relatórios manuais e exaustivos).
  * **Métricas de Performance:** O acompanhamento constante de indicadores financeiros para garantir a saúde do negócio.

### 📝 Glossário de Conceitos-Chave
* **BI (Business Intelligence):** Conjunto de estratégias e ferramentas que transformam dados brutos em informações úteis para a tomada de decisões de negócios.
* **SQL (Structured Query Language):** Linguagem padrão utilizada para interagir, buscar e manipular informações dentro de bancos de dados relacionais.
* **KPIs (Key Performance Indicators):** Indicadores-chave de desempenho utilizados para medir o sucesso de uma ação ou estratégia (ex: ROI, CAC).

### ♻️ Prompts Reutilizáveis para Revisão
Copie e cole estes prompts no seu NotebookLM para revisar este tema no futuro:

> 💡 **Prompt para Simulado de Negócios:**
> *"Com base nas fontes fornecidas, atue como um Diretor de Marketing avaliando meus conhecimentos. Faça uma pergunta teórica sobre como otimizar o ROI de uma campanha usando dados e aguarde minha resposta para me avaliar."*

> 💡 **Prompt para Simplificação de Termos Técnicos:**
> *"Explique a diferença entre um banco de dados relacional (SQL) e uma automação simples de dados em Python usando uma analogia simples do cotidiano."*
