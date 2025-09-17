# TECH_STACK.md — Decisões padrão

* **Frontend:** Flutter, arquitetura MVVM + Riverpod, roteamento `go_router`, temas reutilizáveis.
* **Backend/DB:** Supabase (Auth, Postgres, Storage, Functions). Alternativa: Firebase (Auth, Firestore, Remote Config).
* **Auth padrão:** Email/senha + Apple + Google. (Detalhes em `AUTH_SPEC.md`)
* **Analytics:** Firebase Analytics + Crashlytics.
* **Experimentos:** Remote Config + split simples de variantes.
* **Ads (mediation mínima):** AdMob primeiro. Opcional: AppLovin/ironSource depois.
* **Privacidade:** Consentimento (LGPD/GDPR), modo não personalizado, política de privacidade pública.
