# ADS_PLAYBOOK.md — Monetização por anúncios (padrão)

## Redes e SDK

* **Primária:** AdMob (Rewarded, Interstitial, Banner, Native opcional).
* **Fallback:** se fill-rate < 70% por 3 dias, ativar AppLovin/ironSource (planejado).

## Posições & Gatilhos (genéricos)

* **Banner fixo:** Home e Lista (não em telas de leitura longa).
* **Interstitial:** ao concluir uma ação natural (ex: salvar item), máx **1 a cada 2 min**, **cap 6/D**.
* **Rewarded:**

  * Desbloquear recurso brinde (ex: tema, dica premium) — valor percebido.
  * *Retry* de ação (ex: refazer exportação) — evitar frustração.
  * Cap 15/D; cooldown 30s entre tentativas.

## Boas práticas

* Carregar ad **antes** do gatilho; se falhar, seguir fluxo sem bloquear.
* Eventos: `ad_impression`, `ad_click`, `ad_reward` com `placement` e `format`.
* Consentimento: fluxo CMP (LGPD/GDPR). Modo não personalizado habilitado por padrão para novos usuários no Brasil.

## Interface (Frontend)

```
class AdService {
  Future<void> init({required bool personalized});
  Future<bool> showInterstitial(String placement);
  Future<bool> showRewarded(String placement);
  Widget banner({required String placement});
}
```
