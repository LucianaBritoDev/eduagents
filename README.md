# 🎓 EduAgents

Sistema Multiagente para Organização Inteligente de Atividades Acadêmicas.

## 📖 Sobre o projeto:

O EduAgents é um sistema multiagente desenvolvido para auxiliar estudantes na organização de atividades acadêmicas, como provas, trabalhos, seminários e projetos.

Utilizando o n8n como agente orquestrador, o sistema analisa informações fornecidas pelo usuário, determina prioridades, gera cronogramas personalizados e oferece recomendações para melhorar a organização e a produtividade acadêmica.

Este projeto foi desenvolvido como uma atividade extra para o curso de Desenvolvimento  com IA da Kodie Academy. 

---

## 🎯 Problema:

Estudantes frequentemente precisam lidar com diversas atividades simultaneamente e nem sempre conseguem identificar quais tarefas devem receber mais atenção.

A falta de priorização adequada pode resultar em atrasos, sobrecarga de trabalho e redução do desempenho acadêmico.

---

## 💡 Solução:

O EduAgents automatiza o processo de planejamento acadêmico por meio de agentes especializados que colaboram para:

- Analisar atividades acadêmicas;
- Definir prioridades;
- Gerar cronogramas personalizados;
- Produzir recomendações de estudo;
- Auxiliar na organização do tempo.

---

## 🏗️ Arquitetura do sistema:

```text
Manual Trigger
       ↓
Dados do Estudante
       ↓
Agente de Priorização
       ↓
Agente de Planejamento
       ↓
Agente de Recomendações
       ↓
Resultado Final
```

---

## 📸 Demonstração:

### Workflow completo:

![Workflow completo do EduAgents](docs/diagramas/01-workflow-completo.png)

Fluxo principal do EduAgents implementado no n8n.

### Execução do sistema:

![Execução completa do sistema EduAgents](docs/diagramas/02-execucao-completa.png)

Execução bem-sucedida do fluxo multiagente, demonstrando a comunicação entre os agentes.

### Resultado final:

![Resultado final do EduAgents](docs/diagramas/03-resultado-final.png)

Resultado consolidado produzido após a interação entre os agentes.

---

## 🤖 Agentes implementados:

### Agente Orquestrador:

Implementado através do n8n.

Responsável por:

- Coordenar o fluxo de execução;
- Encaminhar informações entre os agentes;
- Consolidar os resultados produzidos;
- Apresentar a resposta final ao usuário.

### Agente de Priorização:

Responsável por:

- Avaliar prazo da atividade;
- Avaliar tipo da atividade;
- Avaliar grau de dificuldade;
- Calcular pontuação;
- Definir nível de prioridade.

### Agente de Planejamento:

Responsável por:

- Receber as prioridades definidas;
- Gerar cronograma de estudos;
- Distribuir horas de estudo;
- Definir dias planejados.

### Agente de Recomendações:

Responsável por:

- Analisar os resultados do planejamento;
- Produzir recomendações personalizadas;
- Orientar o estudante sobre estratégias de estudo.

---

## 🔄 Comunicação entre os Agentes:

A comunicação ocorre de forma sequencial:

1. O estudante informa os dados da atividade.
2. O Agente de Priorização calcula a prioridade da atividade.
3. O Agente de Planejamento gera o cronograma de estudos.
4. O Agente de Recomendações produz orientações personalizadas.
5. O Agente Orquestrador consolida as informações e apresenta o resultado final.

Essa cooperação caracteriza a arquitetura multiagente implementada no sistema.

---

## 🧪 Exemplo de Entrada:

```json
{
  "atividade": "Trabalho de Banco de Dados",
  "tipo": "Trabalho",
  "prazo": "2026-12-10",
  "dificuldade": "Alta",
  "horasDisponiveis": 3
}
```

---

## ✅ Exemplo de Saída:

```json
{
  "atividade": "Trabalho de Banco de Dados",
  "diasRestantes": 6,
  "pontuacao": 7,
  "prioridade": "Média",
  "diasPlanejados": 5,
  "cronograma": [
    "Dia 1 - Estudar Trabalho de Banco de Dados (3h)",
    "Dia 2 - Estudar Trabalho de Banco de Dados (3h)",
    "Dia 3 - Estudar Trabalho de Banco de Dados (3h)",
    "Dia 4 - Estudar Trabalho de Banco de Dados (3h)",
    "Dia 5 - Estudar Trabalho de Banco de Dados (3h)"
  ],
  "recomendacao": "Distribua o estudo ao longo da semana para evitar acúmulo."
}
```

---

## 🛠️ Tecnologias utilizadas:

- n8n
- JavaScript
- Git
- GitHub

---

## 📁 Estrutura do projeto:

```text
eduagents/
│
├── docs/
│   ├── diagramas/
│   │   ├── arquitetura.md
│   │   ├── 01-workflow-completo.png
│   │   ├── 02-execucao-completa.png
│   │   └── 03-resultado-final.png
│   │
│   ├── requisitos.md
│   └── testes.md
│
├── workflows/
│   └── eduagents-v1.json
│
├── .env
├── .gitignore
├── package.json
└── README.md
```

---

## 🧪 Testes realizados:

O sistema foi testado com diferentes cenários acadêmicos para validar:

- Priorização automática;
- Geração de cronogramas;
- Recomendações personalizadas;
- Comunicação entre agentes;
- Consolidação dos resultados.

Os detalhes podem ser consultados em:

```text
docs/testes.md
```

---

## ✅ Resultados obtidos:

O sistema foi capaz de:

- Analisar atividades acadêmicas automaticamente;
- Calcular prioridades com base em múltiplos critérios;
- Gerar cronogramas personalizados;
- Produzir recomendações de estudo;
- Demonstrar a comunicação entre agentes especializados.

---

## 🚀 Melhorias futuras:

- Processamento de múltiplas atividades simultaneamente;
- Integração com OpenAI ou Gemini;
- Formulário de entrada para estudantes;
- Armazenamento em banco de dados;
- Dashboard para acompanhamento acadêmico.

---

## 📄 Licença:

Projeto desenvolvido para fins acadêmicos e educacionais.
