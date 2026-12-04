# rodokmen

Společný rodinný rodokmen – webová stránka, do které může vyplňovat celá rodina najednou (podobně jako Google Docs).

- Data se ukládají do Supabase (tabulky a funkce `rodokmen_*`, fotky v bucketu `rodokmen`).
- Do jednoho políčka může psát vždy jen jeden člověk; po kliknutí jinam se uvolní.
- Historie změn s možností vrátit cokoli zpět.
- Funguje i bez internetu – změny se odešlou po připojení.

Stránka je čisté HTML bez sestavování: `index.html`, `sw.js`, `manifest.json`, ikony.
