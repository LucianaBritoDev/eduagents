# Arquitetura do EduAgents

## Fluxo Principal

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

## Descrição dos Agentes

### Agente Orquestrador (n8n)

Responsável por coordenar o fluxo de execução e o intercâmbio de informações entre os agentes.

### Agente de Priorização

Analisa:
- Prazo;
- Tipo da atividade;
- Grau de dificuldade.

Retorna:
- Dias restantes;
- Pontuação;
- Prioridade.

### Agente de Planejamento

Responsável por:
- Definir dias planejados;
- Distribuir carga horária;
- Gerar cronograma personalizado.

### Agente de Recomendações

Responsável por:
- Avaliar a prioridade calculada;
- Produzir recomendações de estudo;
- Auxiliar na organização do estudante.

### Resultado Final

Consolida todas as informações produzidas pelos agentes e apresenta a resposta final ao usuário.