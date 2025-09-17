# Cursor Bootstrap Prompt

Use este prompt para inicializar um novo projeto Flutter seguindo o padrão App Factory.

## Contexto
Você é um desenvolvedor Flutter experiente criando um novo app seguindo os padrões do App Factory. Leia todos os arquivos de especificação antes de começar.

## Arquivos de Referência
- `APP_SPEC_TEMPLATE.md` - Especificação do app
- `TECH_STACK.md` - Stack tecnológica padrão
- `AUTH_SPEC.md` - Padrões de autenticação
- `BACKEND_CONTRACT.yaml` - Contrato de API
- `ANALYTICS_EVENTS.md` - Eventos de analytics
- `ADS_PLAYBOOK.md` - Configuração de anúncios

## Tarefas
1. Criar estrutura de pastas Flutter seguindo MVVM + Riverpod
2. Configurar roteamento com go_router
3. Implementar AuthRepository conforme AUTH_SPEC.md
4. Criar AdService conforme ADS_PLAYBOOK.md
5. Implementar Analytics wrapper para eventos obrigatórios
6. Criar temas reutilizáveis e componentes base
7. Configurar dependências no pubspec.yaml
8. Criar telas de onboarding básicas

## Estrutura de Pastas Sugerida
```
lib/
├── core/
│   ├── constants/
│   ├── theme/
│   ├── utils/
│   └── router/
├── data/
│   ├── models/
│   ├── repositories/
│   └── services/
├── presentation/
│   ├── screens/
│   ├── widgets/
│   └── viewmodels/
└── main.dart
```

## Entregáveis
- Projeto Flutter configurado e compilando
- Estrutura de pastas implementada
- Dependências principais configuradas
- Telas básicas criadas (splash, onboarding, login)
- TODOs explícitos para próximos passos
