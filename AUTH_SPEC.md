# AUTH_SPEC.md — Padrão de Autenticação

## Objetivos

* Um fluxo único e reaproveitável para todos os apps.

## Fluxos

1. **Onboarding → Sign in**: Apple (iOS), Google, Email/senha.
2. **Sessão**: persistência segura; logout limpa caches e limpa ads state.
3. **Recuperação de senha**: link mágico/email.

## Regras

* Tokens nunca no código; usar `.env` e secret manager.
* Nome/Avatar opcional na criação de conta.
* Evento analytics: `auth_login`, `auth_signup`, `auth_error`.

## Interfaces (Frontend)

* `AuthRepository`: `signInWithApple()`, `signInWithGoogle()`, `signInEmail()`, `signUpEmail()`, `signOut()`.
