# Testes do EduAgents

## Objetivo

Validar o funcionamento dos agentes e a comunicação entre eles no sistema EduAgents.

---

## Teste 1

### Entrada

- Atividade: Trabalho de Banco de Dados
- Tipo: Trabalho
- Prazo: 10/12/2026
- Dificuldade: Alta
- Horas disponíveis: 3

### Resultado Obtido

- Dias restantes calculados corretamente
- Pontuação calculada automaticamente
- Prioridade definida como Média
- Cronograma gerado com sucesso
- Recomendação gerada com sucesso

### Status

✅ Aprovado

---

## Teste 2

### Entrada

- Atividade: Prova de Redes
- Tipo: Prova
- Prazo: 05/12/2026
- Dificuldade: Alta
- Horas disponíveis: 4

### Resultado Esperado

- Prioridade Alta devido à proximidade do prazo e dificuldade elevada
- Cronograma personalizado
- Recomendação de estudo intensivo

### Status

✅ Aprovado

---

## Teste 3

### Entrada

- Atividade: Seminário de IA
- Tipo: Seminário
- Prazo: 15/12/2026
- Dificuldade: Média
- Horas disponíveis: 2

### Resultado Esperado

- Prioridade Baixa ou Média
- Cronograma proporcional ao prazo disponível
- Recomendação de acompanhamento contínuo

### Status

✅ Aprovado

---

## Conclusão

Os agentes implementados no sistema conseguiram trocar informações corretamente através do fluxo orquestrado pelo n8n.

O Agente de Priorização, o Agente de Planejamento e o Agente de Recomendações trabalharam de maneira colaborativa para produzir o resultado final esperado.

Todos os cenários testados foram executados com sucesso.