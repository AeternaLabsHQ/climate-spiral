## 2026-09-10 — GISTEMP August 2026 eingespielt, gerendert und veröffentlicht
NASA hat den August (+1,40 °C, wärmster August der Reihe) planmäßig um 17:00 MESZ veröffentlicht; ein Wächter hat den Release abgepasst. Der Refresh brachte 320 rückwirkende Revisionen über die gesamte Reihe seit 1880, deshalb wurde `data/global_gistemp.json` komplett aus der Quell-CSV neu aufgebaut statt ergänzt. Anschließend alle 8 Clips in 4K neu gerendert, 24 Objekte nach R2, Seite deployt und live verifiziert. Nebenbei repariert: `deploy.mjs` und `publish-media.mjs` waren seit dem Public-Release-Umbau durch eine falsche Wurzel unbrauchbar (jetzt getrennt in ROOT und OPS, `wrangler.jsonc` nach `private/` verschoben).
→ private/deploy/deploy.mjs, private/deploy/publish-media.mjs

## 2026-08-21 — GitHub-Veröffentlichung Klimaspirale abgeschlossen
Repo `Z:\gistemp` vollständig für die öffentliche GitHub-Publikation bereinigt (Privacy-Sweep, Lizenz-Paket, README-Umbau, mehrere History-Rewrites) und als https://github.com/AeternaLabsHQ/climate-spiral veröffentlicht — public, v1.0.0 getaggt, Historie auf einen Commit gesquasht. Deploy-Tooling, Europa-Datensatz, web/-Landingpage, docs/review/ und .claude/ auf Nutzerwunsch komplett entfernt (liegen lokal in private/).
→ https://github.com/AeternaLabsHQ/climate-spiral
