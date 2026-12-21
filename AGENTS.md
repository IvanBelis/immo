# Vastgoed Zoekregels (Regio Boom)

Volg bij elke zoek- en rapportageopdracht in dit project strikt deze afspraken (zie ook `README.md`):

1. **Actieve bronnen (alle 7 kanalen raadplegen & ontdubbelen):**
   - **Imino MCP (`immo-mcp_imino`)** – Primaire bron voor rechtstreekse websites van Belgische immokantoren.
   - **Apify MCP (`immo-mcp_apify`)** – Gerichte Immoweb-zoekopdrachten (beperk `maxItems` / pagina's en gebruik vooraf gefilterde zoek-URL's om gratis Apify-credits te sparen).
   - **Aanvullende portalen (actief meenemen bij elke run):** **Immoscoop** (*Avant-Première* Rupelstreek/Antwerpen), **Biddit** (notarissen), **Zimmo**, **Immovlan** en **Realo**.
   - Ontdubbel panden die op meerdere kanalen staan tot één kaart in `data/panden.json` met behoud van alle gevonden bronlinks en rijkste metadata (bouwjaar, looptijd te koop).

2. **Zoekzones rond Boom:**
   - **Zone 1 (< 5 km – komt in aanmerking voor Topkandidaat):** `2850` (Boom), `2840` (Terhagen/Reet/Rumst), `2830` (Klein-Willebroek/Willebroek), `2845` (Niel), `2870` (Ruisbroek/Sauvegarde), `2627` (Schelle), `2630` (Aartselaar).
   - **Zone 2 (5 – 10 km – komt bij 'Lichtjes afwijkend'):** `2830` (Blaasveld/Tisselt), `2870` (Puurs/Breendonk), `2620` (Hemiksem), `2550` (Kontich/Waarloos), `1880` (Kapelle-op-den-Bos), `1840` (Londerzeel), `2650`/`2610`/`2660` (Edegem/Wilrijk/Hoboken), `2570` (Duffel). *(Mechelen `2800`/`2801` en Bornem `2880` niet meenemen: te ver.)*

3. **Criteria & Classificatie:**
   - **Budget (richtbudget €220.000 – €380.000 all-in na kosten/bieden):**
     - *Bestaande bouw (2% reg.):* `220.000` – `380.000` EUR vraagprijs (verplichte bij-aan-te-kopen staanplaats/garage meetellen!). Panden rond €380.000 die al langer te koop staan zijn interessant wegens onderhandelingsruimte.
     - *Nieuwbouw (21% BTW, vaste prijs):* max. `~315.000` EUR excl. BTW (incl. verplichte staanplaats/berging).
   - **Topkandidaat:** Enkel **appartement / duplex** (géén huizen/woningen) in Zone 1 + rustige straat + instapklaar + min. 1 aparte slaapkamer + **EPC A, B of C** (ongeacht bouwjaar of buitenruimte) + parkeermogelijkheid. *Pluspunten voor hogere ranking:* bouwjaar ≥ 2011 / nieuwbouw, terras/kleine tuin, 2+ slaapkamers, eigen garage/staanplaats, lange looptijd te koop of prijsdaling.
   - **Lichtjes afwijkend:** Instapklare **woning/huis** in Zone 1, goede kandidaat in **Zone 2** (5–10 km), of appartement in **Zone 1** met **EPC D** of kleine randafwijking.
   - **Hard uitsluiten:** EPC E/F (renovatieplicht), opknappers/bouwvallen, pal aan drukke steenwegen/gewestwegen (A12, N177, N16, zware verkeersdrukte), studio's zonder aparte slaapkamer, **assistentiewoningen/serviceflats** en **lijfrente/naakte eigendom**. *(Geen m²-ondergrens en geen uitsluiting op verhuurd of ontbreken lift, wel altijd vermelden.)*

4. **Statusregister & Rapportage:**
   - Houd alle panden, prijshistoriek (`price_history`), eerste/laatste vinddatum en status (`actief`, `verkocht`, `afgekeurd`, `favoriet`) bij in `data/panden.json`. Markeer prijsdalingen opvallend en klap verkochte/afgekeurde panden onderaan in.
   - Maak vóór elke update een backup van de huidige `public/index.html` met timestamp in `backups/` (genegeerd via `.gitignore`). Genereer daarna één zelfstandig (single-file) `public/index.html` met bijwerkdatum, inklapbare interactieve filters (standaard ingeklapt op mobiel) en Google Maps/Street View-links.
   - Publiceer `public/index.html` pas naar **GitHub Pages** (`https://ivanbelis.github.io/immo/`, via `git commit` & `git push` naar `main`) wanneer de gebruiker expliciet om publicatie vraagt.
