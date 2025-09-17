# ANALYTICS_EVENTS.md — Eventos mínimos padronizados

**Nomeclatura:** `snake_case`, máx 24 chars, parâmetros estáveis.

* `app_open` {source}
* `auth_signup` {method}
* `auth_login` {method}
* `view_screen` {screen}
* `click_cta` {screen, cta_id}
* `content_view` {content_id, type}
* `ad_impression` {placement, format}
* `ad_click` {placement, format}
* `ad_reward` {placement, value}
* `purchase` {sku, value}

**Coleta obrigatória:** device, country, app_version, build.
