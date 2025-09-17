# QA_RELEASE_CHECKLIST.md — Qualidade & Publicação

## Testes Funcionais

### Autenticação
- [ ] Sign up com email/senha
- [ ] Sign in com email/senha
- [ ] Sign in com Google
- [ ] Sign in com Apple (iOS)
- [ ] Recuperação de senha
- [ ] Logout limpa sessão e caches

### Fluxo Principal
- [ ] Onboarding completo (3 telas)
- [ ] Navegação entre telas principais
- [ ] Ações CRUD funcionando
- [ ] Estados de loading apropriados
- [ ] Tratamento de erros visível

### Monetização
- [ ] Banner ads carregam corretamente
- [ ] Interstitial respeitam caps e timing
- [ ] Rewarded ads entregam recompensas
- [ ] Fallback para falha de carregamento
- [ ] Consentimento LGPD/GDPR funcional

### Analytics
- [ ] Eventos obrigatórios sendo enviados
- [ ] Parâmetros corretos nos eventos
- [ ] Crash reporting ativo
- [ ] Performance tracking configurado

## Testes Técnicos

### Performance
- [ ] Tempo de inicialização < 3s
- [ ] Transições fluidas (60fps)
- [ ] Uso de memória estável
- [ ] Bateria não drena excessivamente

### Conectividade
- [ ] Funcionalidade offline básica
- [ ] Sincronização ao reconectar
- [ ] Timeout de requests apropriados
- [ ] Retry automático para falhas temporárias

### Dispositivos
- [ ] Testado em dispositivo low-end
- [ ] Testado em dispositivo high-end
- [ ] Orientações portrait/landscape
- [ ] Diferentes tamanhos de tela

## Pré-Release

### Configurações
- [ ] Versão e build number atualizados
- [ ] Certificados de produção configurados
- [ ] URLs de produção configuradas
- [ ] Analytics keys de produção
- [ ] Ads keys de produção

### Compliance
- [ ] Política de privacidade atualizada
- [ ] Termos de uso acessíveis
- [ ] Permissões justificadas
- [ ] Consentimento implementado
- [ ] Dados sensíveis protegidos

### Store Submission
- [ ] Screenshots atualizados
- [ ] Descrição revisada
- [ ] Keywords otimizadas
- [ ] Categorias apropriadas
- [ ] Rating de conteúdo correto
- [ ] Build uploaded e testado via TestFlight/Internal Testing
