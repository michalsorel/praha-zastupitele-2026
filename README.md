# Ženy a muži v pražských zastupitelstvech po volbách 2026

Statická stránka s podílem žen a mužů mezi zastupiteli hlavního města Prahy a 57 městských částí po komunálních volbách 9. a 10. října 2026, podle politických stran.

Stránka je jeden soubor `index.html` bez závislostí. Data jsou v něm vložená jako souhrny podle strany, bez jmen jednotlivých zastupitelů.

## Data a metoda

- Zdroj: registr kandidátů ČSÚ (`kvrk.csv`) a číselníky stran (`cns.csv`, `cpp.csv`) z [otevřených dat voleb do zastupitelstev obcí 2026](https://volby.gov.cz/opendata/kv2026/kv2026_opendata.htm), okres Praha, zvolení kandidáti (`MANDAT = A`).
- Pohlaví ČSÚ neuvádí. Je odvozené z křestního jména (končí-li na -a nebo -e, je ženské) a sporná jména jsou ověřená ručně podle tvaru příjmení a povolání. Určení je automatické, a může proto obsahovat chyby.
- „Navrhující strana“ je strana, která kandidáta navrhla; „Stranická příslušnost“ je členství ve straně.
- Souhrn za celou Prahu sčítá mandáty: 54 lidí zasedá v zastupitelstvu hlavního města i v městské části a počítají se dvakrát.
