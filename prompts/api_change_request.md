# API Change Request Prompt

Use este prompt para solicitar mudanças no backend/API seguindo o contrato estabelecido.

## Template de Solicitação

### Tipo de Mudança
- [ ] Nova entidade/tabela
- [ ] Novo endpoint
- [ ] Modificação de endpoint existente
- [ ] Modificação de schema
- [ ] Nova regra de negócio
- [ ] Alteração de permissões/RLS

### Contexto
**Feature relacionada:** [nome da feature que necessita a mudança]
**Justificativa:** [por que a mudança é necessária]

### Especificação Técnica

#### Novas Entidades (se aplicável)
```yaml
entity_name:
  table: table_name
  fields:
    field1: type constraints
    field2: type constraints
```

#### Novos Endpoints (se aplicável)
```yaml
endpoint_name:
  method: GET/POST/PUT/DELETE
  path: /path
  body: {field: type}
  returns: entity_type
  auth_required: true/false
```

#### Modificações em Endpoints Existentes
**Endpoint:** [nome do endpoint]
**Mudanças:**
- [descrição das alterações]

#### Regras de Negócio
- **RLS (Row Level Security):** [políticas de acesso]
- **Validações:** [regras de validação]
- **Rate limiting:** [limites de requisição]

### Impacto
- **Breaking changes:** [mudanças que quebram compatibilidade]
- **Migração necessária:** [dados existentes precisam ser migrados?]
- **Apps afetados:** [quais apps serão impactados]

### Versionamento
- **Versão atual do contrato:** [versão atual]
- **Nova versão proposta:** [nova versão]
- **Estratégia de migração:** [como fazer a transição]

### Testes
- [ ] Testes unitários para novos endpoints
- [ ] Testes de integração
- [ ] Validação de RLS
- [ ] Teste de performance (se aplicável)

## Instruções para IA Backend
1. Analise o BACKEND_CONTRACT.yaml atual
2. Valide se a mudança é necessária e bem justificada
3. Implemente as alterações seguindo padrões estabelecidos
4. Atualize o BACKEND_CONTRACT.yaml com nova versão
5. Crie migrações SQL necessárias
6. Implemente testes apropriados
7. Documente breaking changes e estratégia de migração

## Checklist de Entrega
- [ ] BACKEND_CONTRACT.yaml atualizado
- [ ] Migrações SQL criadas
- [ ] RLS policies implementadas
- [ ] Testes criados e passando
- [ ] Documentação de mudanças
- [ ] Plano de deploy e rollback
