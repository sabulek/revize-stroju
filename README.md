# Revize strojů

Webový program pro kontroly zemědělských strojů podle NV č. 378/2001 Sb. včetně jejich elektrického zařízení. Vede evidenci strojů podle firem a z revizí tvoří protokoly v PDF. Autor: Dámelektriku s.r.o.

Celý program je jeden soubor `index.html`. Nic se neinstaluje, stačí ho otevřít v prohlížeči.

## Co umí

- **Firmy a stroje:** seznam strojů rozdělený podle firem (provozovatelů). Lze v něm hledat a u každého stroje je vidět stav: v pořádku, revize do 30 dnů, po termínu / nevyhovuje, bez revize.
- **Údaje stroje:** inventární číslo, název, typ, výrobce, výrobní číslo, rok výroby a umístění. Dále elektrické údaje: napájení, soustava, příkon, jmenovitý proud, hlavní jištění a jištění přívodu, napětí řídicích obvodů, třída ochrany, krytí a vnější prostředí. U každého stroje je lhůta revizí.
- **Zpráva o revizi el. instalace a kontrole bezpečnosti stroje** (podle formuláře F03, NV č. 378/2001 Sb.):
  1. Podklady a postup: číslo zprávy (`zkratka-firmy_číslo-stroje/rok`), druh kontroly, datum, postup (ČSN EN 60204-1, průvodní dokumentace, místní předpis) a měřicí přístroj.
  2. Hodnoty naměřené při revizi: spojitost ochranného obvodu, impedance smyčky, izolační odpor silových a řídicích obvodů (pod 1 MΩ nevyhovuje) a další měření.
  3. Funkční zkoušky: tlačítko STOP, nouzové zastavení, proudová relé, rozběh po obnovení napětí a vlastní zkouška.
  4. Minimální požadavky § 3 odst. 1 NV 378/2001 (písm. a–r): ANO / částečně / NE / neověřováno a způsob ověření.
  5. Závady: třída A/B/C, ustanovení normy a termín odstranění.
  6. Závěr: elektrická instalace JE / NENÍ schopná provozu a stroj SPLŇUJE / NESPLŇUJE požadavky NV. Příští kontrola se počítá podle lhůty.

  Protokol má 2 strany: 1. strana je revize elektrické instalace, 2. strana kontrola podle NV 378/2001. Starší revize se převedou automaticky.
- **Svářečky (ČSN EN 60974-4 ed. 2):** při přidání zvolíš Stroj nebo Svářečka. Svářečka má vlastní „Protokol o kontrole svařovacího zařízení“:
  - **údaje:** připojení (vidlicí / trvale), I1max, délka kabelu, svařovací obvod AC/DC, U0 ze štítku, prostředí (běžné / S / mechanizovaný hořák);
  - **vizuální prohlídka** po položkách (napájení, ovládání, svařovací obvod, kryty, hořák a svorka);
  - **měření** Rpe, Rizo I-PE, W-PE, I-W, Ipe, Id, Uo ef., Uo max. Limity se počítají samy: Rpe podle délky kabelu, Ipe podle připojení a proudu, Uo max podle prostředí;
  - **funkční zkouška, závady a závěr** „je bez závad a je schopno dalšího bezpečného provozu“;
  - **příloha** s kontrolním seznamem a použitými kritérii hodnocení.
- **Nová revize** převezme měřená místa z minulé revize.
- **Protokol o kontrole stroje (PDF):** formát A4 s náhledem, který se mění při psaní.
- **Přehled PDF:** všechny stroje firmy s poslední a příští revizí.
- **Fotka výrobního štítku:** štítek se vyfotí, nebo se fotka vybere z galerie. Z fotky se doplní údaje stroje (typ, výrobní číslo, rok, napětí, výkon, proud, krytí). Před zápisem je zkontroluješ. Štítek se čte třemi způsoby:
  - na claude.ai ho přečte Claude, bez dalšího nastavení;
  - na GitHubu s vlastním Claude API klíčem (okno Technik) ho přečte také Claude. Je to nejpřesnější a platí se za použití API. Klíč zůstane jen v zařízení a nejde do zálohy;
  - na GitHubu bez klíče čte text přímo telefon (Tesseract). Je to zdarma, ale méně přesné. Poprvé se stáhne asi 10 MB dat a je k tomu potřeba internet.
- **Hromadné mazání:** dlouhým podržením stroje v seznamu se zapne výběr. Smazání jde 20 s vrátit.
- **Záloha:** v okně Technik a přístroj lze uložit a načíst `.json` se všemi firmami, stroji a revizemi.

## Spuštění

- **Lokálně:** otevři `index.html` v prohlížeči.
- **GitHub Pages:** v repozitáři otevři Settings → Pages, jako zdroj zvol větev `main` a složku `/` (root).
- **Aplikace na iPhonu / iPadu:** otevři `https://sabulek.github.io/revize-stroju/` v Safari a dej **Sdílet → Přidat na plochu**. Program pak:
  - běží přes celou obrazovku s vlastní ikonou,
  - funguje i bez signálu (`sw.js`),
  - ukládá PDF přes systémové sdílení (Soubory, WhatsApp, e-mail).

  Data jsou v tomto režimu uložená v zařízení. Mezi zařízeními je sdílí **soukromý GitHub repozitář**:
  1. Na GitHubu založ **soukromý** (Private) repozitář, např. `revize-stroju-data`.
  2. Vytvoř token: Settings → Developer settings → Fine-grained tokens → Generate new token. U položky Repository access zvol jen `revize-stroju-data`. U Permissions nastav Contents: **Read and write**.
  3. Na každém zařízení otevři Technik a přístroj → Sdílení mezi zařízeními a zadej repozitář a token.

  Data jsou v souboru `revize-data.json`. Změny se odešlou do pár sekund. Ostatní zařízení si je načtou při otevření aplikace a pak každých 30 s. Do veřejného repozitáře program data neuloží. Bez signálu se ukládá v zařízení a odešle se po připojení.
- **claude.ai:** program běží i jako artefakt. Tam má data v cloudu pod účtem, stejná na počítači i na iPadu, a umí číst štítky z fotky.

## Formát zálohy (JSON)

```jsonc
{
  "cfg": { "technik": "Michal Sabol", "osv": "", "firma": "Dámelektriku s.r.o.", "adresa": "…", "ico": "17433061",
           "tel": "", "misto": "…", "lhuta": 12, "prist": "METREL Eurotest XD MI 3155", "pvc": "…", "kal": "…" },
  "firms": [ { "id": "f_…", "nazev": "…", "kod": "Agro", "adresa": "…", "ico": "…", "kontakt": "…" } ],
  "machines": [ {
    "id": "m_…", "firmId": "f_…", "cislo": "33", "nazev": "Šrotovník", "typ": "…", "vyrobce": "…", "vc": "…", "rok": "…",
    "umisteni": "…", "napeti": "3×400 V / 50 Hz", "soustava": "TN-C-S", "prikon": "15 kW", "proud": "29 A",
    "jisteni": "jistič C32/3", "trida": "I", "ip": "IP54", "privod": "…", "lhuta": 12, "pozn": "",
    "revs": [ {
      "id": "r_…", "cislo": "Agro_33/2026", "druh": "pravidelná", "datum": "2026-11-18", "predano": "2026-11-20",
      "prevzal": "", "pred": ["ČSN EN 60204-1 ed. 3", "ČSN 33 1500"], "prist": "", "pvc": "", "kal": "", "popis": "…",
      "prohl": { "dok": "V", "kry": "N", "nz": "-" },          // V vyhovuje, N nevyhovuje, - netýká se
      "mer": [ { "id": "x…", "misto": "PE svorka → kostra", "vel": "Rpe", "jed": "Ω", "hod": "0,08", "lim": "≤ 0,3" } ],
      "zav": [ { "id": "z…", "popis": "…", "cl": "ČSN EN 60204-1, čl. 6.2.2", "sev": "B", "termin": "do 31. 12. 2026" } ],
      "zaver": "auto",                                          // auto | ano | ne
      "dalsi": "",                                              // příští revize, prázdné = podle lhůty
      "pozn": ""
    } ]
  } ]
}
```
