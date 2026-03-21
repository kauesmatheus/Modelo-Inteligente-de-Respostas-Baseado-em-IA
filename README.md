# Modelo Inteligente de Respostas com RAG (Retrieval-Augmented Generation)

## Descrição do Projeto

Este projeto consiste na construção de um modelo inteligente de respostas baseado em Inteligência Artificial, utilizando a técnica de RAG (Retrieval-Augmented Generation) para responder perguntas com base em documentos externos no formato PDF.

A proposta principal é permitir que o modelo não dependa apenas do seu conhecimento pré-treinado, mas sim que busque informações relevantes em uma base de dados personalizada, tornando as respostas mais precisas, contextualizadas e atualizadas.

---

## Conceitos Utilizados

- Inteligência Artificial aplicada a NLP  
- Retrieval-Augmented Generation (RAG)  
- Busca semântica vetorial  
- Embeddings  
- Processamento de documentos PDF  
- Engenharia de prompts  

---

## Arquitetura do Projeto

O pipeline do projeto segue as principais etapas de um sistema RAG moderno:

### 1. Leitura de Documentos

Os arquivos PDF são carregados utilizando loaders da biblioteca LangChain:

- `PyPDFDirectoryLoader`  
- Permite ingestão automática de múltiplos documentos  

---

### 2. Chunking (Divisão do Texto)

Os documentos são divididos em partes menores (chunks) para melhorar a recuperação de contexto:

- Utilizado: `RecursiveCharacterTextSplitter`  
- Configurações:  
  - `chunk_size = 1000`  
  - `chunk_overlap = 200`  

Essa etapa é essencial para:

- Melhorar a precisão da busca semântica  
- Evitar perda de contexto  
- Otimizar o uso de tokens  

---

### 3. Criação de Embeddings

Cada chunk é transformado em um vetor numérico (embedding), que representa semanticamente o conteúdo do texto:

- Modelo utilizado: `text-embedding-ada-002`  
- Provider: OpenAI  

---

### 4. Armazenamento em Vector Store

Os embeddings são armazenados em uma base vetorial:

- Utilizado: `InMemoryVectorStore`  

Essa estrutura permite:

- Busca por similaridade  
- Recuperação eficiente de contexto relevante  

---

### 5. Recuperação Semântica (Retriever)

Quando o usuário faz uma pergunta:

- O sistema busca os chunks mais relevantes com base na similaridade vetorial  
- Método utilizado:  
  - `similarity_search`  

---

### 6. Geração de Resposta (Generator)

Após recuperar os documentos relevantes:

- O modelo de linguagem gera a resposta com base no contexto encontrado  
- Modelo utilizado:  
  - `gpt-4o-mini` (OpenAI)  

A resposta é construída com base em:

- Pergunta do usuário  
- Contexto recuperado  

---

### 7. Orquestração com LangGraph

O fluxo do sistema foi estruturado utilizando LangGraph, permitindo organizar o pipeline em etapas:

- `retrieve` → busca contexto relevante  
- `generate` → gera resposta final  

---

## Tecnologias Utilizadas

- Python  
- LangChain  
- LangGraph  
- OpenAI API  
- PyPDF  
- Unstructured  
- Google Colab  

---

## Exemplo de Uso

Este projeto é um exemplo prático de como construir um sistema de perguntas e respostas utilizando dados próprios, sendo altamente aplicável em:

- Atendimento automatizado  
- Sistemas educacionais  
- Análise de documentos  
- Assistentes corporativos

---

## Objetivo do Projeto

Este projeto foi desenvolvido com foco em:

- Aprendizado prático de RAG  
- Aplicação de IA em recuperação de informação  
- Construção de sistemas inteligentes baseados em contexto  
- Preparação para aplicações reais no mercado (chatbots, assistentes, sistemas de busca inteligente)  

---

## Autor

Desenvolvido por Kauê Siva Matheus 
Estudante de Ciência da Computação com foco em IA, RAG e sistemas inteligentes.
