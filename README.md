# 🤖 IA Data Analyzer - Sistema Distribuído

Sistema distribuído com múltiplos agentes de IA para análise automatizada de dados, desenvolvido para a disciplina de Sistemas Distribuídos (GCC129) da UFLA.

## 🎯 Funcionalidades

- **📊 Análise de Planilhas**: Detecção de outliers usando Isolation Forest
- **🖼️ Extração de Dados de Imagens**: OCR com EasyOCR para números em gráficos
- **🔗 Comunicação Distribuída**: MCP (Model Context Protocol) entre agentes
- **💻 Interface Web**: Frontend moderno estilo ChatGPT
- **🐳 Containerização**: Docker para todos os componentes
- **💾 Download de Resultados**: Arquivos processados disponíveis para download

## 🏗️ Arquitetura

### Componentes do Sistema

| Componente        | Tecnologia             | Função                  | Porta |
| ----------------- | ---------------------- | ----------------------- | ----- |
| Frontend          | React + Vite           | Interface do usuário    | 80    |
| MCP Orchestrator  | FastAPI                | Roteamento entre agents | 8000  |
| Spreadsheet Agent | Scikit-learn | Análise de planilhas    | 8001  |
| Image Agent       | EasyOCR      | OCR em imagens          | 8002  |

### Fluxo de Dados

Usuário → [Frontend] → [MCP Orchestrator] → [Agente Específico] → [Resultado]

## 🧠 Motivação da Arquitetura

A arquitetura de **Agentes Distribuídos** proporciona **flexibilidade, escalabilidade e resiliência** necessárias para um sistema moderno de análise de dados baseado em IA, ao mesmo tempo que cumpre o objetivo acadêmico de implementar e demonstrar um sistema distribuído funcional.

### **1. Modularidade e Escalabilidade Funcional (Agentes)**

* **Separação de Preocupações:** Cada tipo de análise (planilhas, imagens, etc.) é isolado em um **Agente de IA** (Microserviço). O `Spreadsheet Agent` e o `Image Agent` são módulos independentes, facilitando o desenvolvimento, testes e manutenção.
* **Escalabilidade Horizontal Específica:** Se a demanda por análise de planilhas aumentar, podemos escalar horizontalmente apenas o `Spreadsheet Agent` sem afetar os outros componentes. Isso otimiza o uso de recursos e o desempenho.
* **Fácil Adição de Novas Funcionalidades:** Novas funcionalidades (ex: `Text Agent` para NLP, `Audio Agent`) podem ser adicionadas simplesmente criando um novo microserviço/agente e registrando-o no `MCP Orchestrator`, sem a necessidade de modificar o código dos agentes existentes.

### **2. Comunicação e Orquestração (MCP Orchestrator)**

* **Roteamento Inteligente:** O `MCP Orchestrator` (FastAPI) atua como um ponto central de entrada e roteamento. Ele é responsável por direcionar a requisição de análise do Frontend para o agente de IA *correto* com base no tipo de dado ou na requisição do usuário.
* **Protocolo Unificado (MCP):** A definição de um protocolo de comunicação (Model Context Protocol - MCP) garante que a comunicação entre o orquestrador e os agentes seja **consistente e robusta**, desacoplando a lógica de negócio de cada agente da lógica de comunicação.

### **3. Robustez e Tolerância a Falhas**

* **Isolamento de Falhas:** Se um agente (ex: `Image Agent`) falhar ou precisar ser reiniciado, os demais componentes do sistema (Frontend, Orchestrator e outros agentes) permanecem **operacionais**, garantindo a disponibilidade parcial do sistema.
* **Containerização (Docker):** A utilização de Docker em **todos** os componentes garante a portabilidade e a execução em qualquer ambiente (dev, teste, produção), além de encapsular dependências complexas (como as do Scikit-learn e EasyOCR), assegurando que o sistema seja facilmente implantável e distribuído em máquinas diferentes.

### **4. Demonstração de Conceitos de Sistemas Distribuídos**

* **Cumprimento do Objetivo da Disciplina:** A arquitetura escolhida é a forma mais direta e eficaz de aplicar e demonstrar os principais conceitos da disciplina GCC129:
    * **Distribuição de Carga/Função:** O trabalho é dividido entre o Orquestrador e os Agentes.
    * **Comunicação entre Processos (IPC):** Uso de chamadas HTTP/API para o protocolo MCP.
    * **Tolerância a Falhas/Disponibilidade:** A natureza desacoplada dos microserviços.
    * **Virtualização/Empacotamento:** Através do uso de Docker.
