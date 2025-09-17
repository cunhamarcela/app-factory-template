# Feature Brief Prompt

Use este prompt para especificar e implementar novas funcionalidades no app.

## Template de Brief

### Nome da Feature
[Nome descritivo da funcionalidade]

### Objetivo
[Qual problema resolve e qual valor entrega]

### User Stories
- Como [persona], eu quero [ação] para [benefício]
- Como [persona], eu quero [ação] para [benefício]

### Critérios de Aceite
**Given** [contexto inicial]
**When** [ação do usuário]
**Then** [resultado esperado]

### Especificações Técnicas
- **Telas envolvidas:** [lista de telas]
- **APIs necessárias:** [endpoints do BACKEND_CONTRACT.yaml]
- **Modelos de dados:** [estruturas necessárias]
- **Dependências:** [bibliotecas ou serviços externos]

### Analytics
- **Eventos a implementar:** [baseado em ANALYTICS_EVENTS.md]
- **Parâmetros customizados:** [se necessário]

### Monetização
- **Oportunidades de ads:** [posições de banner/interstitial/rewarded]
- **Impacto na retenção:** [como a feature afeta engagement]

### Testes
- **Cenários críticos:** [fluxos que devem ser testados]
- **Edge cases:** [situações de erro ou limite]

### Definição de Pronto
- [ ] Funcionalidade implementada conforme critérios
- [ ] Analytics instrumentado
- [ ] Testes manuais realizados
- [ ] Ads integrados (se aplicável)
- [ ] Code review aprovado
- [ ] Documentação atualizada

## Instruções para IA
1. Leia o brief completo antes de começar
2. Consulte BACKEND_CONTRACT.yaml para APIs disponíveis
3. Siga padrões de TECH_STACK.md e arquitetura MVVM
4. Implemente analytics conforme ANALYTICS_EVENTS.md
5. Considere oportunidades de monetização do ADS_PLAYBOOK.md
6. Entregue código funcional e testável
