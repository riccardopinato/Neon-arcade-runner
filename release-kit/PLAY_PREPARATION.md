# Neon Arcade Runner — percorso Google Play preliminare (NON STORE READY)

Checklist PDF App Factory 09/12/2026, sez. 1–12. Snapshot 53cfae4b6cca45ce0e3b9d5c74a483a16329f374, stato **WEB_CAPACITOR_ANDROID_BRIDGE_MISSING**: React/TypeScript/Vite, config Capacitor, nessun android/ native scaffold, Ads/Billing web mock

## Obblighi specifici
- [ ] In-game ads/monetization: reward opt-in, interstitial naturali; bridge AndroidAdMobBridge/AndroidPlayStoreBilling dichiarati ma non certificati e non presenti come release Play funzionante.
- [ ] Battle Pass, Lucky Wheel e prodotti del gioco: evitare claim di premi reali o gambling; verificare target age, acquisti e disclosure appropriati.
- [ ] Licenze di grafica/audio/ship e analytics, supporto 16 KB se plugin nativi e screenshot reali su Android; non usare mock web come prova di fatturazione.

## Gate comuni non effettuati
- [ ] Portare il progetto a un applicationId Android stabile, Gradle/SDK aggiornati, build AAB riproducibile con firma e SHA.
- [ ] Verificare permessi app, dati locali e rete, SDK terzi, backup/retention, eventuale Firebase/Ads/Billing e transitive deps.
- [ ] Privacy Policy HTTPS specifica per questa app + link in-app, Data Safety nel portale e cancellazione account se esiste.
- [ ] Definire trader/merchant/fisco/prezzo/paesi/target age con titolare e professionista.
- [ ] Diritti asset, contenuti, font/audio, scheda Store localizzata, screenshot veri, test device e track Play.
- [ ] Adottare Release Kit formale solo dopo che manifest reale e package sono verificati; nessun PASS senza evidenza indipendente.

STAGING.json è **solo un blocco di preparazione**; non prova che si possa installare o monetizzare l'app su Google Play.
