# App Factory Playbook (v1)

Suite de documentos, prompts e checklists para você criar apps em massa com padrão técnico, monetização por anúncios, retenção e crescimento. Copie este pacote para cada novo repositório e alimente o Cursor/IA com estes arquivos.

---

## 0) Estrutura sugerida do diretório

```
app-factory/
├─ AGENTS.md
├─ APP_SPEC_TEMPLATE.md
├─ TECH_STACK.md
├─ AUTH_SPEC.md
├─ BACKEND_CONTRACT.yaml
├─ ANALYTICS_EVENTS.md
├─ ADS_PLAYBOOK.md
├─ UX_RETENTION_CHECKLIST.md
├─ GROWTH_LAUNCH_CHECKLIST.md
├─ QA_RELEASE_CHECKLIST.md
├─ TASKBOARD.yml
├─ .env.template
└─ prompts/
   ├─ cursor_bootstrap.md
   ├─ feature_brief.md
   ├─ api_change_request.md
   └─ ab_test_plan.md
```

> Dica: crie um **repo template** com essa estrutura.

---

## 1) AGENTS.md — Agentes de IA orquestrados

**Objetivo:** padronizar como você conversa com a IA no Cursor/Chat. Cole o conteúdo abaixo em `AGENTS.md`.

### 1.1 Agente — *Arquiteta de Produto*

* **Papel:** traduzir ideia → escopo minimamente viável + roadmap em sprints.
* **Input:** `APP_SPEC_TEMPLATE.md`
* **Saídas:** user stories, critérios de aceite, cortes MVP/MMP.
* **Prompt-base:**

```
Você é a Arquiteta de Produto. Leia APP_SPEC_TEMPLATE.md e proponha:
1) Objetivo do app em 1 frase.
2) 3 personas e 5 jobs-to-be-done.
3) Lista priorizada de épicos → histórias (com critérios de aceite Given/When/Then).
4) MVP (2 semanas) e backlog de MMP (4–6 semanas).
5) Métricas norte (A1, A2, R1) e eventos mínimos de analytics (referência ANALYTICS_EVENTS.md).
Respeite padrões de AUTH_SPEC, ADS_PLAYBOOK e BACKEND_CONTRACT.
```

### 1.2 Agente — *Líder Frontend*

* **Stack padrão:** Flutter + Riverpod, arquitetura MVVM.
* **Responsabilidades:** scaffolding, roteamento, temas, acessibilidade, instrumentação de analytics, slots de anúncios.
* **Prompt-base:**

```
Você é Líder Frontend Flutter (MVVM + Riverpod). Gere telas e viewmodels respeitando:
- CONTRATO de dados em BACKEND_CONTRACT.yaml (não invente campos).
- Regras de autenticação em AUTH_SPEC.md.
- Posições e formatos de anúncios de ADS_PLAYBOOK.md (encapsule em AdService).
- Eventos mínimos de ANALYTICS_EVENTS.md (use wrapper Analytics.logEvent).
Entregue: árvore de pastas, stubs de código, TODOs explícitos.
```

### 1.3 Agente — *Líder Backend*

* **Stack padrão:** Supabase (Postgres + RLS + Functions) ou Node.js.
* **Prompt-base:**

```
Você é Líder Backend. A partir de BACKEND_CONTRACT.yaml:
- Crie esquema SQL (DDL), RLS seguras, índices e seeds mínimos.
- Gere RPCs/REST conforme contrato e testes de fumaça.
- Publique migrações versionadas.
- Exporte .env.template com variáveis necessárias.
```

### 1.4 Agente — *Monetização/Ads*

* **Meta:** \$ maximizar ARPDAU sem destruir retenção.
* **Prompt-base:**

```
Você cuida da monetização. Leia ADS_PLAYBOOK.md e insira no app:
- Colocação de banner, interstitial, rewarded, e (opcional) native.
- Frequência/limites (caps) e gatilhos.
- Backup de rede e tratamento de falha de carregamento.
- Consentimento (LGPD/GDPR) e modo sem personalização.
Entregue AdService (pseudo-código Flutter) e cenários de teste manuais.
```

### 1.5 Agente — *Analytics & Experimentação*

* **Prompt-base:**

```
Implemente eventos obrigatórios de ANALYTICS_EVENTS.md, valide nomes/parâmetros.
Crie 2 testes A/B iniciais (onboarding copy e timing de interstitial).
Entregue plano de análise e métricas de sucesso (p-valor ou bayesiano simples).
```

### 1.6 Agente — *Growth/ASO & Conteúdo*

* **Prompt-base:**

```
Produza assets de loja, descrições, palavras-chave, screenshots e um roteiro de 7 dias de conteúdo (Reels/TikTok). Alinhe com GROWTH_LAUNCH_CHECKLIST.md.
```

### 1.7 Agente — *QA & Release*

* **Prompt-base:**

```
Crie cenários de teste críticos (autenticação, fluxo principal, anúncios, offline).
Monte checklist de release baseado em QA_RELEASE_CHECKLIST.md.
```

---

## 2) APP\_SPEC\_TEMPLATE.md — Especificação do App (preencha por app)

```
# Nome do App:
# Nicho/Promessa em 1 linha:
# Público-alvo principal:
# Plataformas: iOS / Android

## 1. Funcionalidades-chave (MVP)
- [ ] Onboarding (em 3 telas)
- [ ] Autenticação (ver AUTH_SPEC)
- [ ] Fluxo Core (descreva 3–5 telas principais)
- [ ] Perfil/Configurações
- [ ] Analytics básico (ver ANALYTICS_EVENTS)
- [ ] Monetização (ver ADS_PLAYBOOK)

## 2. Conteúdo/Base de dados
- Fontes de dados (API/DB): ...
- Tabelas/coleções necessárias (resuma; contrato completo em BACKEND_CONTRACT.yaml)

## 3. Retenção & Crescimento
- Loops diários/semanais:
- Notificações push:
- Gatilhos de rewarded:

## 4. Riscos & Suposições
- R1:
- R2:

## 5. Métricas-alvo (MVP)
- D1 Retention: __%
- ARPDAU: R$ __
- Ads fill-rate: __% | eCPM alvo: R$ __
```

---

## 3) TECH\_STACK.md — Decisões padrão

* **Frontend:** Flutter, arquitetura MVVM + Riverpod, roteamento `go_router`, temas reutilizáveis.
* **Backend/DB:** Supabase (Auth, Postgres, Storage, Functions). Alternativa: Firebase (Auth, Firestore, Remote Config).
* **Auth padrão:** Email/senha + Apple + Google. (Detalhes em `AUTH_SPEC.md`)
* **Analytics:** Firebase Analytics + Crashlytics.
* **Experimentos:** Remote Config + split simples de variantes.
* **Ads (mediation mínima):** AdMob primeiro. Opcional: AppLovin/ironSource depois.
* **Privacidade:** Consentimento (LGPD/GDPR), modo não personalizado, política de privacidade pública.

---

## 4) AUTH\_SPEC.md — Padrão de Autenticação

### Objetivos

* Um fluxo único e reaproveitável para todos os apps.

### Fluxos

1. **Onboarding → Sign in**: Apple (iOS), Google, Email/senha.
2. **Sessão**: persistência segura; logout limpa caches e limpa ads state.
3. **Recuperação de senha**: link mágico/email.

### Regras

* Tokens nunca no código; usar `.env` e secret manager.
* Nome/Avatar opcional na criação de conta.
* Evento analytics: `auth_login`, `auth_signup`, `auth_error`.

### Interfaces (Frontend)

* `AuthRepository`: `signInWithApple()`, `signInWithGoogle()`, `signInEmail()`, `signUpEmail()`, `signOut()`.

---

## 5) BACKEND\_CONTRACT.yaml — Contrato de API/DB (exemplo)

```yaml
version: 1
entities:
  user_profile:
    table: profiles
    fields:
      id: uuid pk
      name: text
      email: text unique
      photo_url: text?
  app_item:
    table: app_items
    fields:
      id: uuid pk
      title: text
      body: text
      created_at: timestamptz
endpoints:
  list_items:
    method: GET
    path: /items
    returns: [app_item]
  create_item:
    method: POST
    path: /items
    body: {title: string, body: string}
    returns: app_item
rules:
  auth_required: true
  rate_limit_rpm: 120
```

> O Backend deve aderir a esse contrato (migrar conforme versões).

---

## 6) ANALYTICS\_EVENTS.md — Eventos mínimos padronizados

**Nomeclatura:** `snake_case`, máx 24 chars, parâmetros estáveis.

* `app_open` {source}
* `auth_signup` {method}
* `auth_login` {method}
* `view_screen` {screen}
* `click_cta` {screen, cta\_id}
* `content_view` {content\_id, type}
* `ad_impression` {placement, format}
* `ad_click` {placement, format}
* `ad_reward` {placement, value}
* `purchase` {sku, value}

**Coleta obrigatória:** device, country, app\_version, build.

---

## 7) ADS\_PLAYBOOK.md — Monetização por anúncios (padrão)

### Redes e SDK

* **Primária:** AdMob (Rewarded, Interstitial, Banner, Native opcional).
* **Fallback:** se fill-rate < 70% por 3 dias, ativar AppLovin/ironSource (planejado).

### Posições & Gatilhos (genéricos)

* **Banner fixo:** Home e Lista (não em telas de leitura longa).
* **Interstitial:** ao concluir uma ação natural (ex: salvar item), máx **1 a cada 2 min**, **cap 6/D**.
* **Rewarded:**

  * Desbloquear recurso brinde (ex: tema, dica premium) — valor percebido.
  * *Retry* de ação (ex: refazer exportação) — evitar frustração.
  * Cap 15/D; cooldown 30s entre tentativas.

### Boas práticas

* Carregar ad **antes** do gatilho; se falhar, seguir fluxo sem bloquear.
* Eventos: `ad_impression`, `ad_click`, `ad_reward` com `placement` e `format`.
* Consentimento: fluxo CMP (LGPD/GDPR). Modo não personalizado habilitado por padrão para novos usuários no Brasil.

### Interface (Frontend)

```
class AdService {
  Future<void> init({required bool personalized});
  Future<bool> showInterstitial(String placement);
  Future<bool> showRewarded(String placement);
  Widget banner({required String placement});
}
```

---

## 8) UX\_RETENTION\_CHECKLIST.md — Retenção e engajamento

*

---

## 9) GROWTH\_LAUNCH\_CHECKLIST.md — Lançamento & ASO

**Pré-lançamento**

*

**Pós-lançamento (semana 1)**

*

---

## 10) QA\_RELEASE\_CHECKLIST.md — Qualidade & Publicação

*

---

## 11) TASKBOARD.yml — Quadro padrão por app (importe no Trello/Linear)

```yml
- name: Sprint 0 — Bootstrap
  items:
    - Criar repo do template e copiar pacote App Factory
    - Preencher APP_SPEC_TEMPLATE.md
    - Definir contrato inicial em BACKEND_CONTRACT.yaml
    - Gerar scaffolding Flutter (tema, rotas, camadas MVVM)
    - Configurar Auth (Apple/Google/Email)
    - Instrumentar Analytics mínimos
    - AdService com slots e mocks

- name: Sprint 1 — Fluxo Core + Ads
  items:
    - Entregar 3–5 telas core
    - Conectar backend conforme contrato
    - Inserir Banner/Interstitial e 1 rewarded significativo
    - Validar eventos e caps

- name: Sprint 2 — Retenção + Growth
  items:
    - Empty states + loop diário + push básico
    - Assets de loja e primeiros anúncios pagos
    - QA completo e r
```
