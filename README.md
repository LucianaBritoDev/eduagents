<img width="1068" height="808" alt="04-workflow-gemini png" src="https://github.com/user-attachments/assets/0339ec7d-a614-43d6-ad84-ae4c60f040e8" />
# 🎓 EduAgents

### Sistema Multiagente para Organização Inteligente de Atividades Acadêmicas com Google Gemini

O EduAgents é um sistema multiagente desenvolvido para auxiliar estudantes na organização, priorização e planejamento de suas atividades acadêmicas.

O projeto utiliza **n8n, JavaScript e Google Gemini**, combinando automação baseada em regras com Inteligência Artificial para gerar análises, cronogramas e recomendações personalizadas.

**Status:** 🚀 Versão 3.0 — Integração com Gemini implementada.

---

## 📖 Sobre o Projeto

O EduAgents foi desenvolvido como uma atividade extra para o curso de **Desenvolvimento com IA da Kodie Academy**.

O objetivo é aplicar conceitos de Sistemas Multiagentes, automação de processos e Inteligência Artificial na resolução de um problema comum entre estudantes: a dificuldade de organizar atividades acadêmicas e administrar o tempo disponível.

O sistema recebe informações sobre uma atividade, analisa seus critérios de prioridade e utiliza agentes especializados para construir um plano de estudos.

Com a integração ao Google Gemini, o EduAgents também produz uma avaliação inteligente, acompanhada de justificativa e nível de urgência.

---

## 🎯 Problema

Estudantes frequentemente precisam lidar com provas, trabalhos, seminários, projetos e outras responsabilidades acadêmicas.

Entre as principais dificuldades estão:

- Identificar atividades prioritárias;
- Gerenciar prazos de entrega;
- Organizar o tempo disponível;
- Evitar sobrecarga de estudos;
- Planejar a execução das tarefas;
- Manter uma rotina acadêmica organizada.

A falta de planejamento pode resultar em atrasos, sobrecarga e redução do desempenho acadêmico.

---

## 💡 Solução

O EduAgents automatiza parte do processo de organização acadêmica por meio de agentes especializados.

### Funcionalidades implementadas

- ✅ Análise de atividades acadêmicas;
- ✅ Cálculo de dias restantes;
- ✅ Identificação de atividades atrasadas;
- ✅ Classificação automática de prioridades;
- ✅ Integração com Google Gemini;
- ✅ Análise inteligente com justificativa;
- ✅ Consolidação de dados através de Merge;
- ✅ Geração automática de cronogramas;
- ✅ Classificação da carga de estudo;
- ✅ Recomendações personalizadas;
- ✅ Tratamento de atividades vencidas;
- ✅ Organização visual do workflow por etapas.

Atualmente, o fluxo principal processa uma atividade acadêmica por execução.

---

## 🏗️ Arquitetura do Sistema

O EduAgents utiliza uma arquitetura de processamento sequencial com uma ramificação dedicada à análise por Inteligência Artificial.

### Fluxo principal

1. Manual Trigger
2. Dados do Estudante
3. Agente de Priorização
4. Agente IA Gemini
5. Agente de Integração IA
6. Consolidação de Dados IA
7. Agente de Planejamento
8. Agente de Carga de Trabalho
9. Agente de Recomendações
10. Resultado Final

### Comunicação entre os componentes

O Agente de Priorização envia seus resultados por dois caminhos:

**Caminho 1:** os dados calculados são enviados diretamente para a Consolidação de Dados IA.

**Caminho 2:** os dados são enviados ao Google Gemini para análise inteligente. A resposta é processada pelo Agente de Integração IA e encaminhada à Consolidação.

O nó Merge combina as duas entradas e encaminha o resultado aos agentes responsáveis pelo planejamento.

Essa separação permite preservar os dados originais enquanto o Gemini acrescenta informações à análise.

---

## 📸 Demonstração

### 1. Workflow Inicial

![Workflow inicial do EduAgents](docs/diagramas/01-workflow-completo.png)

Primeira versão do EduAgents, desenvolvida com agentes especializados e regras de decisão.

---

### 2. Execução do Sistema

![Execução completa do EduAgents](docs/diagramas/02-execucao-completa.png)

Execução do workflow demonstrando a comunicação entre os agentes.

---

### 3. Resultado da Primeira Versão

![Resultado inicial do EduAgents](docs/diagramas/03-resultado-final.png)

Resultado produzido pela versão inicial do sistema.

---

### 4. Workflow com Inteligência Artificial

![EduAgents com Google Gemini](docs/diagramas/04-workflow-gemini.png)


Versão atualizada do EduAgents, incluindo:

- Integração com Google Gemini;
- Agente de Integração IA;
- Consolidação de dados utilizando Merge;
- Agente de Carga de Trabalho;
- Organização visual em cinco etapas.

As seções coloridas representam:

🔵 Entrada de Dados

🟣 Análise e Inteligência Artificial

🟡 Consolidação de Dados

🟢 Planejamento e Recomendações

🔵 Resultado Final

---

## 🤖 Agentes e Componentes Implementados

### 1. Agente Orquestrador — n8n

Responsável por coordenar a execução do workflow e o fluxo de informações entre os agentes especializados.

### 2. Agente de Priorização

Analisa:

- Prazo da atividade;
- Tipo da atividade;
- Grau de dificuldade;
- Dias restantes;
- Situação de atraso.

Produz:

- Pontuação;
- Prioridade;
- Dias restantes;
- Dias de atraso;
- Identificação de atividades vencidas.

### 3. Agente IA Gemini

Utiliza o modelo de Inteligência Artificial Google Gemini para analisar as informações acadêmicas.

Produz:

- Prioridade sugerida pela IA;
- Nível de urgência;
- Justificativa da avaliação.

O Gemini complementa a classificação baseada em regras.

### 4. Agente de Integração IA

Responsável por processar a resposta recebida do Gemini.

Suas funções incluem:

- Interpretar a resposta JSON;
- Extrair a prioridade sugerida;
- Extrair o nível de urgência;
- Extrair a justificativa;
- Preparar os dados para consolidação.

### 5. Consolidação de Dados IA — Merge

Combina:

- Dados originais e resultados da priorização;
- Informações produzidas pelo Gemini.

Produz um conjunto de dados consolidado para os agentes seguintes.

### 6. Agente de Planejamento

Responsável por:

- Definir os dias planejados;
- Considerar o prazo disponível;
- Gerar cronogramas;
- Considerar as horas diárias disponíveis;
- Produzir planejamento emergencial para atividades atrasadas.

### 7. Agente de Carga de Trabalho

Analisa a disponibilidade diária de estudo.

Classifica a carga como:

- Leve;
- Moderada;
- Intensa.

Essa informação é utilizada pelo Agente de Recomendações.

### 8. Agente de Recomendações

Produz orientações de estudo com base nas informações recebidas.

As recomendações podem considerar:

- Prioridade da atividade;
- Carga de estudo;
- Situação de atraso.

### 9. Resultado Final

Consolida e apresenta os resultados do processamento.

---

## 🔄 Comunicação entre os Agentes

A comunicação ocorre por meio do workflow orquestrado pelo n8n.

O processo funciona da seguinte forma:

1. O estudante fornece os dados da atividade.
2. O Agente de Priorização calcula a pontuação e a prioridade.
3. O Gemini recebe os dados e produz uma análise inteligente.
4. O Agente de Integração IA interpreta a resposta do modelo.
5. O Merge reúne os resultados das duas análises.
6. O Agente de Planejamento gera o cronograma.
7. O Agente de Carga de Trabalho classifica a disponibilidade de estudo.
8. O Agente de Recomendações produz orientações personalizadas.
9. O sistema apresenta o resultado consolidado.

Essa arquitetura demonstra especialização de responsabilidades, comunicação e cooperação entre componentes.

---

## 🧪 Exemplo de Entrada

```json
{
  "atividade": "Trabalho de Banco de Dados",
  "tipo": "Trabalho",
  "prazo": "2026-12-10",
  "dificuldade": "Alta",
  "horasDisponiveis": 3,
  "dataReferencia": "2026-12-02"
}
```

**Observação:** o campo `dataReferencia` é utilizado para reproduzir cenários de teste. Sem esse campo, o sistema utiliza a data do ambiente de execução.

---

## ✅ Exemplo de Saída

O exemplo abaixo representa um cenário de teste do EduAgents com Gemini.

```json
{
  "atividade": "Trabalho de Banco de Dados",
  "tipo": "Trabalho",
  "prazo": "2026-12-10",
  "dificuldade": "Alta",
  "horasDisponiveis": 3,
  "dataReferencia": "2026-12-02",
  "dataHoje": "2026-12-02",
  "diasRestantes": 8,
  "diasAtraso": 0,
  "atrasada": false,
  "pontuacao": 6,
  "prioridade": "Média",
  "prioridadeIA": "Alta",
  "urgencia": "Média",
  "justificativa": "Embora restem 8 dias, a atividade apresenta alta dificuldade e exige planejamento antecipado.",
  "diasPlanejados": 5,
  "cronograma": [
    "Dia 1 - Estudar Trabalho de Banco de Dados (3h)",
    "Dia 2 - Estudar Trabalho de Banco de Dados (3h)",
    "Dia 3 - Estudar Trabalho de Banco de Dados (3h)",
    "Dia 4 - Estudar Trabalho de Banco de Dados (3h)",
    "Dia 5 - Estudar Trabalho de Banco de Dados (3h)"
  ],
  "cargaEstudo": "Moderada",
  "recomendacao": "Distribua o estudo ao longo da semana para manter a produtividade."
}
```

A justificativa apresentada é ilustrativa. O texto produzido pelo Gemini pode variar entre execuções.

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Aplicação |
|---|---|
| n8n | Orquestração e automação |
| JavaScript | Lógica dos agentes |
| Google Gemini | Análise com IA |
| JSON | Estruturação e comunicação de dados |
| Git | Controle de versão |
| GitHub | Hospedagem do código e documentação |
| VS Code | Organização e desenvolvimento |

---

## 📁 Estrutura do Projeto

```text
eduagents/
│
├── docs/
│   ├── diagramas/
│   │   ├── arquitetura.md
│   │   ├── 01-workflow-completo.png
│   │   ├── 02-execucao-completa.png
│   │   ├── 03-resultado-final.png
│   │   └── 04-workflow-gemini.png
│   │
│   ├── requisitos.md
│   └── testes.md
│
├── workflows/
│   ├── eduagents-v1.json
│   └── eduagents-v3-gemini.json
│
├── .env
├── .gitignore
├── package.json
└── README.md
```

O arquivo `.env` é utilizado para configurações locais e não deve ser publicado no GitHub.

---

## ▶️ Como Executar o Projeto

### Pré-requisitos

- Ambiente n8n configurado;
- Acesso ao Google Gemini;
- Credencial de API configurada no n8n.

### Importar o Workflow

1. Clone ou baixe este repositório.
2. Abra o n8n.
3. Crie um workflow.
4. Utilize a opção de importar um arquivo JSON.
5. Selecione:

`workflows/eduagents-v3-gemini.json`

6. Configure a credencial do Google Gemini.
7. Confira os dados de entrada.
8. Execute o workflow.
9. Consulte a saída no nó Resultado Final.

### Observação

A versão atual utiliza um gatilho manual e um nó com dados de teste.

Uma interface para entrada de dados pelo usuário será implementada em uma etapa futura.

---

## 🔐 Segurança

A chave de API do Gemini deve permanecer protegida.

Boas práticas adotadas:

- Utilizar o gerenciador de credenciais do n8n;
- Não incluir chaves de API no código-fonte;
- Não publicar arquivos `.env`;
- Não compartilhar credenciais no GitHub;
- Revisar os arquivos JSON antes da publicação.

---

## 🧪 Testes

O EduAgents foi desenvolvido e validado por meio de execuções no n8n.

Os testes realizados durante o desenvolvimento incluíram:

- Cálculo de prioridades;
- Identificação de atividades atrasadas;
- Tratamento de datas;
- Geração de cronogramas;
- Classificação de carga de trabalho;
- Integração com Gemini;
- Consolidação das respostas;
- Geração de recomendações.

Os registros dos testes iniciais estão disponíveis em:

`docs/testes.md`

---

## ✅ Resultados Obtidos

O projeto demonstrou a possibilidade de combinar automação baseada em regras com modelos de Inteligência Artificial.

Entre os resultados alcançados estão:

- Desenvolvimento de um workflow multiagente;
- Integração com Google Gemini;
- Processamento de respostas em JSON;
- Consolidação de informações de diferentes agentes;
- Automatização de cronogramas;
- Classificação de prioridades;
- Organização visual do workflow;
- Estruturação da documentação para versionamento.

---

## 🚀 Próximas Melhorias

### Backend

Desenvolvimento de uma API utilizando Node.js e Express para comunicação com o n8n.

### Frontend

Criação de uma interface web para permitir que estudantes cadastrem atividades e visualizem os resultados.

### Integração Frontend e Backend

Implementação da comunicação entre a interface web, a API e o workflow do EduAgents.

### Múltiplas Atividades

Permitir o processamento e a classificação de várias atividades acadêmicas em uma mesma solicitação.

### Banco de Dados

Armazenamento de atividades, históricos e cronogramas.

### Dashboard

Desenvolvimento de um painel para acompanhamento acadêmico.

### Evolução da Inteligência Artificial

Aprimoramento dos prompts, validação das respostas e criação de recomendações cada vez mais contextualizadas.

---

## 📊 Evolução do Projeto

### EduAgents v1

- Implementação inicial dos agentes;
- Regras de priorização;
- Geração de cronogramas;
- Recomendações de estudo.

### EduAgents v2

- Evolução da priorização;
- Tratamento de atividades atrasadas;
- Planejamento emergencial;
- Análise da carga de trabalho.

### EduAgents v3

- Integração com Google Gemini;
- Análise inteligente;
- Processamento de respostas JSON;
- Consolidação com Merge;
- Organização visual do workflow.

---

## 📄 Licença

Projeto desenvolvido para fins acadêmicos e educacionais.

O código ainda não possui uma licença de software definida.

---

Desenvolvido por **Luciana Brito**.

Projeto de estudo e portfólio na área de Desenvolvimento com Inteligência Artificial.
