# A/B Test Plan Prompt

Use este prompt para planejar e implementar testes A/B no app.

## Template de Planejamento

### Informações Básicas
**Nome do teste:** [nome descritivo]
**Objetivo:** [o que queremos descobrir/otimizar]
**Hipótese:** [nossa suposição sobre o resultado]
**Métrica primária:** [KPI principal a ser medido]
**Métricas secundárias:** [KPIs adicionais]

### Configuração do Teste

#### Variantes
**Controle (A):** [descrição da versão atual]
**Variante B:** [descrição da nova versão]
**Variante C:** [se aplicável]

#### Segmentação
- **Público-alvo:** [todos os usuários / novos usuários / etc]
- **Critérios de inclusão:** [requisitos para participar]
- **Critérios de exclusão:** [quem não deve participar]
- **Distribuição de tráfego:** [% para cada variante]

#### Duração
- **Data de início:** [quando começar]
- **Duração mínima:** [tempo mínimo para coletar dados]
- **Critério de parada:** [quando parar o teste]

### Implementação Técnica

#### Remote Config
```json
{
  "experiment_name": {
    "variant_a": {
      "parameter": "value"
    },
    "variant_b": {
      "parameter": "value"
    }
  }
}
```

#### Analytics Events
**Eventos a rastrear:**
- `experiment_exposure` {experiment_name, variant}
- `[custom_event]` {experiment_name, variant, [outros parâmetros]}

#### Código de Implementação
```dart
// Exemplo de implementação
class ExperimentService {
  String getVariant(String experimentName) {
    // Implementar lógica de Remote Config
  }
  
  void trackExposure(String experiment, String variant) {
    Analytics.logEvent('experiment_exposure', {
      'experiment_name': experiment,
      'variant': variant,
    });
  }
}
```

### Análise Estatística

#### Tamanho da Amostra
- **Efeito mínimo detectável:** [% de melhoria esperada]
- **Poder estatístico:** [geralmente 80%]
- **Nível de significância:** [geralmente 5%]
- **Amostra necessária:** [calculada com base nos parâmetros acima]

#### Método de Análise
- [ ] Teste t (para métricas contínuas)
- [ ] Teste qui-quadrado (para métricas categóricas)
- [ ] Análise bayesiana
- [ ] Outro: [especificar]

### Riscos e Mitigações
- **Risco 1:** [descrição] → **Mitigação:** [como reduzir]
- **Risco 2:** [descrição] → **Mitigação:** [como reduzir]

### Critérios de Sucesso
- **Sucesso:** [quando consideramos que B é melhor que A]
- **Falha:** [quando paramos o teste por resultados negativos]
- **Inconclusivo:** [quando não há diferença significativa]

## Instruções para IA
1. Revise o plano de teste antes da implementação
2. Configure Remote Config conforme especificado
3. Implemente tracking de eventos apropriados
4. Crie dashboard básico para monitoramento
5. Documente como analisar os resultados
6. Prepare plano de rollout da variante vencedora

## Checklist de Implementação
- [ ] Remote Config configurado
- [ ] Código de experimentação implementado
- [ ] Analytics events configurados
- [ ] Teste de QA realizado
- [ ] Dashboard de monitoramento criado
- [ ] Documentação de análise preparada
- [ ] Plano de rollout definido
