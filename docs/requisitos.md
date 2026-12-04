# Requisitos do Projeto EduAgents

## Nome do Projeto

EduAgents

---

## Descrição

O EduAgents é um sistema multiagente desenvolvido para auxiliar estudantes na organização de atividades acadêmicas. O sistema utiliza uma arquitetura baseada em agentes especializados e o n8n como agente orquestrador para analisar informações fornecidas pelo usuário, definir prioridades, gerar cronogramas personalizados e fornecer recomendações de estudo.

---

## Problema

Estudantes frequentemente precisam lidar simultaneamente com provas, trabalhos, seminários, projetos e outras atividades acadêmicas. A falta de organização e priorização adequada pode resultar em atrasos, baixo desempenho acadêmico e dificuldade na gestão do tempo.

---

## Objetivo

Automatizar a análise de atividades acadêmicas e gerar um plano de ação personalizado, ajudando o estudante a organizar melhor seu tempo e focar nas tarefas mais importantes.

---

## Usuário-Alvo

O sistema é destinado a:

- Estudantes universitários;
- Estudantes de cursos técnicos;
- Estudantes do ensino médio;
- Qualquer pessoa que necessite organizar tarefas de estudo e aprendizagem.

---

## Entradas

O usuário deverá fornecer as seguintes informações:

- Nome da atividade;
- Tipo da atividade (prova, trabalho, seminário, projeto, apresentação, exercício, entre outros);
- Data de entrega ou realização;
- Nível de dificuldade (Baixa, Média ou Alta);
- Quantidade de horas disponíveis para estudo.

### Exemplo de Entrada

- Trabalho de Banco de Dados
- Tipo: Trabalho
- Prazo: 10/12/2026
- Dificuldade: Alta
- Horas disponíveis: 3 horas por dia

---

## Saídas

O sistema deverá fornecer:

- Nível de prioridade da atividade;
- Dias restantes para conclusão;
- Pontuação calculada pelo agente de priorização;
- Cronograma sugerido de estudo;
- Recomendações para otimização dos estudos.

### Exemplo de Saída

- Prioridade: Média
- Dias Restantes: 6
- Pontuação: 7

Cronograma:

- Dia 1 - Estudar Trabalho de Banco de Dados (3h)
- Dia 2 - Estudar Trabalho de Banco de Dados (3h)
- Dia 3 - Estudar Trabalho de Banco de Dados (3h)
- Dia 4 - Estudar Trabalho de Banco de Dados (3h)
- Dia 5 - Estudar Trabalho de Banco de Dados (3h)

Recomendação:

- Distribua o estudo ao longo da semana para evitar acúmulo.

---

## Requisitos Funcionais

### RF01
O sistema deve permitir o cadastro de atividades acadêmicas.

### RF02
O sistema deve receber informações sobre prazo, tipo e dificuldade da atividade.

### RF03
O sistema deve calcular automaticamente os dias restantes até o prazo definido.

### RF04
O sistema deve analisar a urgência da atividade com base em múltiplos critérios.

### RF05
O sistema deve atribuir uma pontuação de prioridade à atividade.

### RF06
O sistema deve classificar a atividade em níveis de prioridade (Alta, Média ou Baixa).

### RF07
O sistema deve gerar um cronograma de estudos personalizado.

### RF08
O sistema deve produzir recomendações de estudo de acordo com a prioridade calculada.

### RF09
O sistema deve consolidar os resultados produzidos pelos agentes especializados.

---

## Requisitos Não Funcionais

### RNF01
O sistema deverá possuir interface simples e intuitiva.

### RNF02
O processamento das atividades deverá ocorrer de forma automática.

### RNF03
O sistema deverá utilizar o n8n como orquestrador do fluxo multiagente.

### RNF04
O sistema deverá ser desenvolvido utilizando JavaScript.

### RNF05
O sistema deverá apresentar os resultados de forma clara e organizada.

### RNF06
O sistema deverá permitir futuras integrações com ferramentas de Inteligência Artificial.

---

## Arquitetura do Sistema

O EduAgents utiliza uma arquitetura baseada em múltiplos agentes especializados que colaboram para resolver problemas relacionados ao planejamento acadêmico.

### Componentes

- Agente Orquestrador (n8n)
- Agente de Priorização
- Agente de Planejamento
- Agente de Recomendações

---

## Agentes

### Agente Orquestrador

Responsável por coordenar todo o fluxo do sistema utilizando o n8n.

Funções:

- Receber os dados do usuário;
- Encaminhar informações aos agentes especialistas;
- Consolidar os resultados;
- Apresentar a resposta final.

---

### Agente de Priorização

Responsável por analisar as características da atividade.

Funções:

- Calcular os dias restantes até o prazo;
- Avaliar o grau de dificuldade;
- Avaliar o tipo da atividade;
- Gerar uma pontuação de prioridade;
- Definir o nível de prioridade da atividade.

---

### Agente de Planejamento

Responsável pela elaboração do plano de estudos.

Funções:

- Receber os dados analisados pelo Agente de Priorização;
- Definir a quantidade de dias planejados;
- Distribuir as horas disponíveis;
- Gerar um cronograma personalizado.

---

### Agente de Recomendações

Responsável por orientar o estudante com base na prioridade calculada.

Funções:

- Analisar os resultados do planejamento;
- Gerar recomendações personalizadas;
- Sugerir estratégias de estudo;
- Auxiliar na organização do tempo.

---

## Fluxo de Funcionamento

1. O estudante informa os dados da atividade.
2. O Agente Orquestrador recebe as informações.
3. O Agente de Priorização:
   - Calcula os dias restantes;
   - Avalia o prazo;
   - Analisa a dificuldade;
   - Analisa o tipo da atividade;
   - Calcula a pontuação;
   - Define a prioridade.
4. O Agente de Planejamento:
   - Recebe os dados analisados;
   - Calcula os dias planejados;
   - Gera o cronograma de estudo.
5. O Agente de Recomendações:
   - Analisa a prioridade;
   - Gera recomendações personalizadas.
6. O Agente Orquestrador consolida as informações.
7. O sistema apresenta os resultados ao usuário.

---

## Fluxo Implementado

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

## Exemplo de Utilização

### Entrada

Atividade: Trabalho de Banco de Dados

Tipo: Trabalho

Prazo: 10/12/2026

Dificuldade: Alta

Horas disponíveis: 3 horas por dia

### Processamento

- O Agente de Priorização calcula os dias restantes e a pontuação.
- O Agente de Planejamento gera o cronograma.
- O Agente de Recomendações sugere estratégias de estudo.

### Resultado

Prioridade: Média

Pontuação: 7

Dias Restantes: 6

Cronograma:

- Dia 1 - Estudar Trabalho de Banco de Dados (3h)
- Dia 2 - Estudar Trabalho de Banco de Dados (3h)
- Dia 3 - Estudar Trabalho de Banco de Dados (3h)
- Dia 4 - Estudar Trabalho de Banco de Dados (3h)
- Dia 5 - Estudar Trabalho de Banco de Dados (3h)

Recomendação:

- Distribua o estudo ao longo da semana para evitar acúmulo.

---

## Tecnologias

- n8n
- JavaScript
- Git
- GitHub

---

## Benefícios Esperados

- Melhor organização das atividades acadêmicas;
- Gestão mais eficiente do tempo;
- Redução de atrasos em entregas;
- Maior produtividade nos estudos;
- Automatização do planejamento acadêmico;
- Aplicação prática dos conceitos de sistemas multiagentes.

---

## Status do Projeto

✅ MVP Concluído

Versão atual implementada com:

- Agente de Priorização;
- Agente de Planejamento;
- Agente de Recomendações;
- Agente Orquestrador (n8n);
- Workflow funcional e exportado.