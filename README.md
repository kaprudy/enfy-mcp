# enfy.nl energievergelijker: MCP-server

Een gratis, openbare [MCP-server](https://modelcontextprotocol.io) waarmee een AI-assistent (Claude, ChatGPT, Cursor, VS Code en andere MCP-clients) **stroom- en gascontracten van Nederlandse energieleveranciers** voor je kan doorrekenen. De bedragen komen uit dezelfde rekenkern als de vergelijker op [enfy.nl](https://enfy.nl): met energiebelasting, netbeheerkosten, teruglevering en btw, per maand doorgerekend.

- **Adres:** `https://enfy.nl/mcp`
- **Transport:** Streamable HTTP (`POST /mcp`), versie 1.15.1 (wijzigingen: [onderaan](#wijzigingen))
- **Inloggen of API-sleutel:** niet nodig
- **Alleen-lezen, op één tool na.** De rekentools sluiten niets af, versturen niets en wijzigen niets. Alleen `aanmelden_updates` doet iets: die stuurt een bevestigingsmail als je je wilt aanmelden voor mails over je contract (zie [Privacy](#privacy)).

Deze repository bevat alleen documentatie, de registervermelding (`server.json`) en het icoon; geen code. De server zelf draait op enfy.nl.

## Wat de server doet

- De goedkoopste contracten voor jouw verbruik berekenen. Vast en variabel staan op volgorde van kosten in het eerste jaar; dynamisch staat apart, als schatting met een bandbreedte.
- Je huidige contract doorrekenen met de tarieven van je jaarnota en laten zien wat overstappen oplevert, met een indicatie van de opzegvergoeding.
- Dynamische stroom- en gasprijzen van vandaag en morgen, netbeheerkosten, energiebelasting, prijswijzigingen en prijshistorie.
- Uitrekenen of een thuisbatterij of zonnepanelen lonen, met de regels vanaf 2027 (geen salderen), en welke thuisaccu en welk contract samen het best passen.

Elk antwoord linkt naar een pagina op enfy.nl met dezelfde cijfers, zodat je de berekening kunt nalezen. Gaf je iets niet op (verbruik, postcode, aansluitwaarde), dan zegt het antwoord wat we aannamen (`defaults_used`), zodat de assistent gericht kan doorvragen.

## Tools

| Tool | Wat het doet |
|---|---|
| `vergelijk_energie` | Goedkoopste stroom- en gascontracten voor een huishouden: maandbedrag en kosten eerste jaar, de goedkoopste per contractvorm (vast 1, 2 of 3 jaar, variabel, dynamisch, hybride), vast en variabel op kosten, dynamisch apart als schatting. Invoer zoals op de jaarnota (kWh normaal en dal, m³ gas, teruglevering, aansluitwaarde) en de netbeheerder of alleen de 4 cijfers van de postcode. Zonder teruglevering maar met het vermogen van je zonnepanelen (Wp) schat de rekenkern opwek, eigen gebruik en teruglevering. |
| `eigen_contract_vergelijken` | Rekent je huidige contract door met de tarieven van je jaarnota en zet het naast de goedkoopste aanbiedingen: besparing per jaar en hoeveel aanbiedingen goedkoper zijn. Met de einddatum van je vaste contract ook een indicatie van de opzegvergoeding en vanaf wanneer overstappen loont. |
| `dynamisch_of_vast` | Goedkoopste vast, variabel en dynamisch contract naast elkaar, plus de kosten van dynamisch in een paar marktjaren (zoals 2022 en 2024) en de afgelopen 30 dagen. |
| `netbeheerder` | Netbeheerder voor stroom en gas bij de 4 cijfers van een postcode, met de netbeheerkosten van dit en volgend jaar. |
| `gemiddelde_energieprijs` | Wat stroom en gas nu gemiddeld kosten per kWh, per m³ en per maand, per contractvorm over alle leveranciers, en vanaf welke prijs een contract goedkoop of duur is. |
| `verwachting_energieprijzen` | Wat de markt verwacht voor de komende 12 maanden (termijnprijzen), per kWh en m³ incl. belasting en btw, tegenover het afgelopen jaar, en wat er op 1 januari verandert aan energiebelasting en netbeheerkosten. |
| `stroomprijs_vandaag` | Dynamische stroomprijs (day-ahead) per uur en kwartier voor een dag, kaal en all-in, eventueel met de inkoopvergoeding van een leverancier. |
| `stroomprijs_komende_dagen` | Welke van de komende dagen (tot 6 dagen vooruit) stroom met een dynamisch contract waarschijnlijk goedkoop, normaal of duur wordt, met het verwachte gemiddelde per dag, de reden in woorden en hoe betrouwbaar de verwachting is. Geen verwachte prijs per uur. Bronnen: enfy.nl en het [Nationaal Energie Dashboard (NED)](https://ned.nl/nl). |
| `gasprijs_vandaag` | Dynamische gasprijs per gasdag (06:00 tot 06:00), kaal en all-in. |
| `leverancier_tarieven` | De tarieven per product van één leverancier, zoals op diens pagina op enfy.nl, met de kosten voor een gemiddeld huishouden. |
| `prijswijzigingen` | Gecontroleerde tariefwijzigingen van leveranciers, nieuwste ingangsdatum eerst, met het effect per maand voor een gemiddeld huishouden. |
| `prijshistorie` | Stroom, gas, energiebelasting en day-ahead-prijzen per jaar en over de laatste 13 maanden, met bronnen. |
| `energiebelasting` | Schijven van de energiebelasting en de belastingvermindering voor een jaar, excl. en incl. btw. |
| `thuisbatterij_berekenen` | Of een thuisbatterij loont: per uur doorgerekend over de afgelopen 12 maanden, met advies, besparing per jaar, terugverdientijd, beste grootte en de verliezen bij laden en ontladen, plus drie echte voorbeelddagen per uur (prijs, laden en ontladen) voor dat huis en die batterij. |
| `accu_en_contract_berekenen` | Thuisaccu en energiecontract samen voor een huis met zonnepanelen: welke accu financieel het best uitkomt, wat die bespaart, wanneer je hem terugverdient en welke leverancier dan het goedkoopst is, met gas. Alle contracten zonder accu en nog eens met wat de accu op de meter verandert, op volgorde van de totale kosten. Werkt ook als je je teruglevering niet weet. Noemt altijd het advies van Milieu Centraal. |
| `zonnepanelen_berekenen` | Wat zonnepanelen opleveren vanaf 2027 (geen salderen): opwek per dakvlak naar richting (ook oost-west), hellingshoek en schaduw, hoeveel je zelf gebruikt en teruglevert, de besparing per contract (vast, variabel, dynamisch), de terugverdientijd met een richtprijs of je offerte, het beste aantal panelen, welke omvormer past en wat je wel en niet moet doen. Ook met een warmtepomp, een elektrische auto of een tweede dakvlak. |
| `methode_en_dekking` | Hoe we vergelijken (volgorde alleen op kosten, wat wel en niet meetelt, privacy) en hoe volledig en actueel de gegevens zijn: leveranciers en producten in de vergelijking, laatste tariefcontrole, marktprijzen en de jaren van energiebelasting en netbeheer. Optioneel voor één leverancier. |

Daarnaast:
- **Prompt** `jaarnota_vergelijken`: vraagt de cijfers van je jaarnota één voor één uit.
- **Resource** `energievergelijker://methode`: hoe de vergelijking werkt (volgorde, invoer, aannames, privacy). Hetzelfde, met dekking en actualiteit, als tool `methode_en_dekking`.

## Koppelen

Gebruik overal hetzelfde adres: `https://enfy.nl/mcp`. Authenticatie: geen. Of je eigen connectors kunt toevoegen, hangt bij ChatGPT en Claude af van je abonnement.

**Claude (claude.ai en de desktop-app)**
1. Ga naar Instellingen → Connectors → *Aangepaste connector toevoegen*.
2. Geef een naam (bijvoorbeeld "enfy.nl") en vul de URL in.
3. Zet de connector aan in een gesprek via het menu met tools.

**Claude Code**
```bash
claude mcp add --transport http energievergelijker https://enfy.nl/mcp
```

**Claude-plugin (MCP-server + skill)**: de plugin in deze repository koppelt de server en voegt de skill `enfy-energie` toe, die Claude vertelt wanneer en hoe hij enfy.nl gebruikt. In Claude Code:
```bash
claude plugin marketplace add kaprudy/enfy-mcp
claude plugin install enfy@enfy-nl
```
In claude.ai voeg je `kaprudy/enfy-mcp` toe als marketplace bij de plugins.

**Alleen de skill** (open standaard Agent Skills): [`plugins/enfy/skills/enfy-energie/SKILL.md`](plugins/enfy/skills/enfy-energie/SKILL.md), ook op <https://enfy.nl/.well-known/agent-skills/enfy-energie/SKILL.md>. Voor claude.ai als ZIP: <https://enfy.nl/.well-known/agent-skills/enfy-energie.zip> (uploaden bij Skills). De skill wordt gemaakt uit de instructies van de server en de API-beschrijving en bevat geen bedragen.

**ChatGPT**
1. Ga in je browser naar [chatgpt.com/plugins](https://chatgpt.com/plugins), kies het plusje en dan *Add custom MCP server* (alleen op het web).
2. Geef hem een naam, vul de URL in en kies *No authentication*.
3. Typ in een nieuw gesprek `@` en kies de server.

**Cursor** (`~/.cursor/mcp.json` of `.cursor/mcp.json` in je project)
```json
{
  "mcpServers": {
    "energievergelijker": { "url": "https://enfy.nl/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`, of *MCP: Add Server* → HTTP)
```json
{
  "servers": {
    "energievergelijker": { "type": "http", "url": "https://enfy.nl/mcp" }
  }
}
```

**Gemini CLI** (als extensie, met korte instructies voor het model)
```bash
gemini extensions install https://github.com/kaprudy/enfy-mcp
```

**Andere MCP-clients:** voeg een server toe met transport `http` (Streamable HTTP) en de URL hierboven.

## Voorbeeldvragen

- "Vergelijk mijn energiecontract. Mijn jaarnota: 2.100 kWh normaal, 1.400 kWh dal, 1.150 m³ gas, aansluiting 3x25, postcode 3511."
- "Hier zijn het verbruik en de tarieven van mijn jaarnota. Wat kost mijn huidige contract per jaar en hoeveel bespaar ik als ik overstap?"
- "Mijn vaste contract loopt nog tot oktober 2028. Kost overstappen nu een opzegvergoeding, en loont het toch?"
- "Ik heb zonnepanelen en lever 2.800 kWh per jaar terug. Is een dynamisch contract dan goedkoper dan een vast contract?"
- "Loont het om 12 zonnepanelen op mijn oost-westdak te leggen? We verbruiken 3.200 kWh en hebben een warmtepomp."
- "Wat kost stroom morgen per uur, en wanneer is het het goedkoopst?"
- "Welke netbeheerder hoort bij postcode 7707 en wat kost die per jaar?"
- "Wordt Eneco per 1 januari duurder?"
- "Ik heb 12.000 Wp zonnepanelen en een dynamisch contract. Loont een thuisbatterij van 10 kWh?"
- "Zonnepanelen 7.200 Wp, 4.000 kWh stroom, 1.500 m³ gas, teruglevering onbekend, vast contract: welke thuisaccu past bij mij en welke leverancier is dan het goedkoopst?"
- "Hoe bepalen jullie de volgorde, en hoe actueel zijn de tarieven?"
- In het Engels: "What is the cheapest energy contract for 2,800 kWh and 1,100 m3 of gas in postcode 3511?"

## Privacy

- **Geen persoonsgegevens nodig om te rekenen.** Alleen de 4 cijfers van de postcode (daaruit leiden we de netbeheerder af). Een volledige postcode, huisnummer of toevoeging wordt geweigerd. Naam, adres, klantnummer of rekeningnummer zijn nooit nodig.
- **Geen account, geen sleutel, geen cookies.** We bewaren geen IP-adressen en nooit het gesprek met de assistent. Van elke tool-aanroep bewaren we 90 dagen de tool, de meegestuurde getallen en keuzes (postcode alleen 4 cijfers, geen vrije tekst) en een samenvatting van ons antwoord, om onze antwoorden te controleren.
- **Aanmelden voor mails (`aanmelden_updates`, sinds 1.7.0).** Alleen als jij dat vraagt, met je eigen e-mailadres. We sturen een bevestigingsmail die noemt welke mails je krijgt (herinnering als je contract afloopt, maandoverzicht, prijswijzigingen van je leverancier); pas na je klik (binnen 24 uur) maken we een account aan. Zonder klik verwijderen we het adres binnen 48 uur. Het adres komt niet in ons logboek en ons antwoord noemt het niet. Aanbiedingen kun je zo niet aanzetten. Zie https://enfy.nl/privacy#mcp-aanmelden.
- Voor de limiet tellen we verzoeken onder een versleutelde code die elke dag verandert en na een minuut vervalt. Per dag tellen we alleen het aantal verzoeken per tool, per soort client en per uitkomst.
- Links in antwoorden hebben `utm_source=mcp`, `utm_medium=ai` en de tool als `utm_campaign`. Zo zien we hoeveel mensen via een assistent op de site komen; de pagina's tonen dezelfde cijfers.
- Volledige privacyverklaring: <https://enfy.nl/privacy#api>

## Bronnen en bronvermelding

- **Tarieven:** de openbare tariefpagina's en -documenten van de leveranciers zelf. Elke tariefversie gaat door een validatiestap voordat hij op de site en in de server komt.
- **Dynamische prijzen:** day-ahead-prijzen van ENTSO-E, gecontroleerd tegen een tweede bron; gasprijzen per gasdag.
- **Verwachte goedkope en dure dagen:** een eigen berekening met gegevens van het [Nationaal Energie Dashboard (NED)](https://ned.nl/nl) over wind, zon en stroomverbruik, en onze eigen prijshistorie.
- **Energiebelasting:** de tarieven van de Belastingdienst.
- **Netbeheer:** de tarieven van de netbeheerders; postcode naar netbeheerder uit de open data van Liander, Enexis, Stedin, Westland Infra, Coteq en RENDO.
- **Thuisbatterij:** weergegevens van het KNMI en de beursprijzen van de afgelopen 12 maanden.

Vrij te gebruiken met bronvermelding: noem "enfy.nl" als bron en link naar de pagina uit het antwoord. Geaggregeerde cijfers mag je hergebruiken onder [CC BY 4.0](https://enfy.nl/open-data).

Bij de verwachte goedkope en dure dagen noem je twee bronnen, met een link: enfy.nl en het [Nationaal Energie Dashboard (NED)](https://ned.nl/nl). Ze staan samen in `citation.text`. Deze verwachting valt niet onder CC BY 4.0.

## Limieten

- Standaard 60 MCP-verzoeken per minuut per client. Daarboven volgt status 429 met `Retry-After`. De actuele limieten staan op <https://enfy.nl/api#limieten>.
- Antwoorden zijn compact: de tekst bevat de samenvatting met links, de gegevens staan één keer in `structuredContent` (met een `outputSchema` per tool). Gedeelde aannames staan één keer bovenaan, per aanbieding alleen wat afwijkt.
- De lijsten (`tools/list`, prompts, resources) mogen clients een uur cachen (`ttlMs`, `cacheScope: public`); ze veranderen alleen bij een nieuwe versie.

## Voorwaarden

- Gratis te gebruiken. Een berekening is geen aanbod van een leverancier: wie wil overstappen, controleert de voorwaarden bij de leverancier.
- **Volgorde alleen op kosten** in het eerste jaar. Een betaalde positie staat nooit in die volgorde, maar apart met het label "Betaalde positie". Hoe de site geld verdient: <https://enfy.nl/hoe-wij-vergelijken#verdienmodel>.
- Antwoorden linken alleen naar pagina's op enfy.nl, nooit naar een leverancier of een affiliate-link. Alleen als bronvermelding staan er soms links naar openbare bronnen (ACM, CBS, NED, wetten.overheid.nl, Belastingdienst). De eigen bron van een leverancier (bijvoorbeeld over groene stroom) staat op onze leverancierspagina; het antwoord linkt daarheen.
- Fout gezien in een uitkomst? Meld het via <https://enfy.nl/fout-melden>.

## Links

- Uitleg voor consumenten: <https://enfy.nl/energie-vergelijken-met-ai>
- API en MCP voor ontwikkelaars: <https://enfy.nl/api> (OpenAPI: <https://enfy.nl/openapi.json>)
- Methode: <https://enfy.nl/hoe-wij-vergelijken>
- Contact: info@enfy.nl
- Repository (alleen documentatie): <https://github.com/kaprudy/enfy-mcp>

---

## English

**enfy.nl energievergelijker** is a free, public MCP server for the Dutch energy market. It lets an AI assistant compare electricity and gas contracts from Dutch energy suppliers for a household's own usage, with energy tax, grid costs, feed-in and VAT included. Tool output is in Dutch (questions in English work too; the tool descriptions carry English keywords) and every answer links to a page on enfy.nl with the same figures. Inputs that were not given are listed in `defaults_used` (e.g. average usage or grid operator), so the assistant can ask a follow-up question.

- **Endpoint:** `https://enfy.nl/mcp` (Streamable HTTP, version 1.15.1). No account or API key. Changelog: see [Wijzigingen](#wijzigingen) below.
- **Tools (read-only, except `aanmelden_updates`):** `vergelijk_energie` (cheapest contracts), `eigen_contract_vergelijken` (your current contract vs. the market), `dynamisch_of_vast` (dynamic vs. fixed), `netbeheerder` (grid operator and grid costs from a 4-digit postcode), `gemiddelde_energieprijs` (average price per kWh, m³ and month, and what is cheap or expensive), `verwachting_energieprijzen` (market expectation for the next 12 months), `stroomprijs_vandaag` and `gasprijs_vandaag` (dynamic prices), `stroomprijs_komende_dagen` (forecast of cheap and expensive electricity days, up to 6 days ahead, new in 1.12.0), `leverancier_tarieven` (one supplier's tariffs), `prijswijzigingen` (price changes), `prijshistorie` (price history), `energiebelasting` (energy tax), `thuisbatterij_berekenen` (does a home battery pay off), `accu_en_contract_berekenen` (home battery and cheapest supplier together, including gas, new in 1.11.0), `zonnepanelen_berekenen` (do solar panels pay off: yield by roof direction, tilt and shade, savings per contract, payback, best number of panels and inverter, new in 1.9.0), `methode_en_dekking` (how we rank, coverage of suppliers and how current the data is, new in 1.6.0) and `aanmelden_updates` (sign up for e-mails about your contract with double opt-in, new in 1.7.0).
- **Connect:** Claude (Settings → Connectors → Add custom connector), ChatGPT (chatgpt.com/plugins → Add custom MCP server, no authentication), Claude Code (`claude mcp add --transport http energievergelijker https://enfy.nl/mcp`), Claude plugin with the MCP server and the `enfy-energie` skill (`claude plugin marketplace add kaprudy/enfy-mcp`, then `claude plugin install enfy@enfy-nl`; the skill alone: <https://enfy.nl/.well-known/agent-skills/enfy-energie/SKILL.md>), Cursor and VS Code (HTTP server with the URL above, see the JSON snippets in the Dutch section), Gemini CLI (`gemini extensions install https://github.com/kaprudy/enfy-mcp`).
- **Privacy:** no personal data to calculate. Signing up for e-mails (`aanmelden_updates`) takes your e-mail address only when you ask for it, with a confirmation mail (double opt-in); the address is not logged. Only the first 4 digits of a postcode are accepted; house numbers are refused. No cookies, no IP addresses stored. Daily counts per tool, client family and outcome, and a minimised log of tool calls (numbers and choices only, no free text, no IP) kept for 90 days to check our answers.
- **Ranking:** by first-year cost only. Any paid position is shown separately and labelled. Answers link only to enfy.nl (plus public sources such as the ACM or CBS as citations), never to suppliers or affiliate links.
- **Sources and attribution:** suppliers' own published tariffs (validated), ENTSO-E day-ahead prices, Dutch tax authority, grid operators' tariffs and open data, KNMI weather. Free to use with attribution; aggregated figures under CC BY 4.0. The forecast of cheap and expensive days uses data from [Nationaal Energie Dashboard (NED)](https://ned.nl/nl): name both enfy.nl and NED, with a link (both are in `citation.text`). That forecast is not under CC BY 4.0.
- **Limits:** 60 MCP requests per minute per client by default (HTTP 429 with `Retry-After` above that).
- **More:** <https://enfy.nl/api> · <https://enfy.nl/privacy#api>

---

## Wijzigingen

### 1.15.1 (2-1-2027)
- Dynamische contracten: de bandbreedte (`estimate_range`, en de besparing die daarvan afhangt) is breder en eerlijker. Hij laat zien tussen welke bedragen het in gewone jaren meestal uitkomt, gemeten sinds 2018 zonder de energiecrisis van 2021 en 2022. Eerder was het alleen het verschil tussen dure en goedkope maanden binnen één jaar. De velden zijn gelijk gebleven.
- De beursprijs van de afgelopen 30 dagen is het gemiddelde van 30 hele dagen tot en met gisteren, en overal hetzelfde getal.

### 1.15.0 (1-1-2027)
- `vergelijk_energie` en `eigen_contract_vergelijken`: nieuw veld `cheapest_per_form` en een blok in de tekst met de goedkoopste aanbieding van elke contractvorm: vast per looptijd, variabel, dynamisch en hybride. Bij je eigen contract ook met de besparing per vorm. De lijsten op kosten blijven zoals ze waren.
- Per aanbieding: `product.smart_meter_required` (heb je een slimme meter nodig?), `product.gas_contract` (looptijd van het gas bij hybride), `feed_in` (vergoeding, terugleverkosten en saldo van je teruglevering) en `dynamic_terms` (opslag op de beursprijs en vaste kosten). Ook in de tekst, zonder `details=true`.
- `bonus.early_exit`: wat de leverancier zegt dat er met de welkomstbonus gebeurt als je eerder opzegt. `null` = niet genoemd.
- `tariff.checked_at` is de laatste keer dat we de prijs bij de leverancier controleerden. Eerst was dat de dag waarop de prijs voor het laatst wijzigde.
- `leverancier_tarieven`: alleen nog de teruglevering zonder salderen in de tekst, en voorwaarden die pas op de ingangsdatum van het tarief beginnen staan er nu ook bij.
- Teksten over het einde van salderen staan in de verleden tijd.

### 1.14.0 (29-12-2026)
- Een welkomstbonus waarvan het bedrag van het verbruik afhangt (nu bij Mega, Innova Energie, Gewoon Energie en Budget Thuis) telt weer mee, met het bedrag dat bij het verbruik hoort: stroom min teruglevering, en gas. `bonus_depends_on_usage` is alleen nog `true` als we dat bedrag niet kennen; `bonus` is dan `null`.
- `leverancier_tarieven`: `discounts[].by_usage` met de bedragen per verbruik.

### 1.13.1 (29-12-2026)
- Hangt het bedrag van de welkomstbonus af van het verbruik (nu Mega, Innova Energie, Gewoon Energie en Budget Thuis), dan telt die niet mee. `bonus` is dan `null` en het nieuwe veld `bonus_depends_on_usage` is `true`. De volgorde (kosten zonder bonus) verandert niet; `rank_with_bonus` wel.
- `leverancier_tarieven`: `discounts[].depends_on_usage`; het bedrag is dan alleen een voorbeeld bij ons referentieverbruik.

### 1.13.0 (13-12-2026)
Na een echte gebruikssessie in claude.ai. Bestaande aanroepen zonder nieuwe parameters geven dezelfde volgorde.
- `vergelijk_energie`: hybride contracten (dynamische stroom met een vaste of variabele gasprijs) staan in een eigen groep `hybrid`, niet meer in `dynamic`; `contract: dynamisch` sluit ze uit en `contract: hybride` vindt ze (dat gaf eerder niets). Zonder gas telt een hybride als dynamisch.
- `vergelijk_energie`: per aanbieding `electricity_year1` en `gas_year1` (de vermindering energiebelasting staat bij stroom), `contract_total_with_bonus_cents`, `rank_cost` en `rank_with_bonus`; de bonus- en looptijdbedragen in centen staan nu ook in structuredContent. De tekst noemt "(stroom € X, gas € Y)".
- `vergelijk_energie`: nieuw optioneel `sorteer` (`kosten` standaard, `kosten_met_bonus_jaar1`, `kosten_looptijd_met_bonus`).
- Nieuwe optionele invoer `kwh_soort` (`eigen_verbruik` standaard, `afname_net`: met zonnepanelen_wp schatten we het eigen verbruik) en `kwh_inclusief_auto` (de laadstroom gaat van het verbruik af).
- `kwh: 0` telt als 0 kWh (alleen vaste kosten en netbeheer van de aansluiting), niet meer als gemiddeld verbruik.
- Zonder gas toont de productnaam alleen het stroomdeel.
- Het blok "Einde salderen" zegt waarmee de goedkoopste aanbieding vergeleken wordt, en laat die regel weg als de aanbieding voor een deel van het jaar geen teruglevervoorwaarden noemt.
- Leverancierstekst (zoals kortingsvoorwaarden, nu tot 600 tekens) wordt op een zinsgrens afgekapt, nooit midden in een bedrag.
- `dynamisch_of_vast`: contract_advice vergelijkt 3 jaar met 1 jaar vast voor het opgegeven huishouden; het gemiddelde huishouden staat er ter vergelijking bij.
- De serverinstructies zijn korter (onder 3.500 tekens), met de belangrijkste regels bovenaan.

### 1.12.2 (december 2026)
- Elke tool geeft nu zelf aan of hij alleen leest (`readOnlyHint`), iets kan overschrijven of iets doet wat niet terug te draaien is (`destructiveHint`), buiten onze eigen gegevens komt (`openWorldHint`) en bij herhaling niets extra's doet (`idempotentHint`). Bij de 17 tools die alleen lezen, staat `destructiveHint` nu expliciet op `false`; verder veranderen ze niet.
- `aanmelden_updates` heeft nu `readOnlyHint: false` en `destructiveHint: true` (dat was `false`). De tool stuurt een mail die je niet kunt terughalen. Bij een bestaand account vervangen de meegestuurde gegevens na je bevestiging de oude. Je assistent kan daarom eerst om bevestiging vragen. De tool werkt verder hetzelfde.
- `dynamisch_of_vast`: het scenario "Als het zo duur blijft als de afgelopen 30 dagen" noemt het 30-dagengemiddelde zelf naast het jaargemiddelde met het gebruikelijke patroon over het jaar; de andere scenario's zeggen "gemiddeld over het jaar". De toolbeschrijving zegt nu dat de schatting met de termijnprijzen rekent. Live sinds 8-12-2026.
- `thuisbatterij_berekenen`: met `kwh_per_jaar` noemt het antwoord het opgegeven jaarverbruik; nieuw veld `input.given_yearly_kwh`. Live sinds 8-12-2026.
- `eigen_contract_vergelijken`: een "Let op" als het daltarief hoger is dan het normaaltarief. Live sinds 8-12-2026.
- `vergelijk_energie`, `eigen_contract_vergelijken` en `dynamisch_of_vast` eindigen niet meer met een tip om je aan te melden voor mails. Volgens de serverinstructies en de beschrijving van `aanmelden_updates` gebruikt je assistent die tool alleen als de gebruiker er zelf om vraagt, en biedt hij hem niet zelf aan.
- `aanmelden_updates`: de beschrijving zegt nu dat gegevens van een bestaand account na de klik worden vervangen en dat nog een keer aanroepen een nieuwe bevestigingsmail kan sturen.
- `netbeheerder`: het antwoord eindigt niet meer met een link om leveranciers te vergelijken (`compare_url` blijft in de data).
- Serverbeschrijving en teksten zeggen "Nederlandse energieleveranciers" in plaats van "alle".

### 1.12.1 (1-12-2026)
- `stroomprijs_komende_dagen`: de verwachte afwijking per dag (`margin_micro`) groeit mee met de prijs. Het is een deel van de verwachte kale prijs, of van de gemiddelde kale prijs van de laatste 7 dagen als die hoger is. Bij hoge prijzen was de vaste afwijking te klein. De velden zijn gelijk gebleven. `average_error` is nog steeds de gemiddelde fout over alle verwachtingen samen; gebruik die niet als afwijking van één dag.

### 1.12.0 (1-12-2026)
- Nieuwe tool `stroomprijs_komende_dagen`: welke van de komende dagen (tot 6 dagen vooruit) stroom met een dynamisch contract waarschijnlijk goedkoop, normaal of duur wordt, vergeleken met de andere dagen. Per dag het verwachte gemiddelde in hele centen met de gemiddelde afwijking, de reden in woorden (wind, zon en verbruik) en de waarschijnlijk goedkoopste 3 uur achter elkaar, plus hoe betrouwbaar de verwachting is. Een verwachting, geen vaste prijs, en geen verwachte prijs per uur. Optioneel met de inkoopvergoeding van één leverancier.
- Die tool gebruikt gegevens van het Nationaal Energie Dashboard (NED). `attribution` en `citation.text` noemen daar twee bronnen, enfy.nl en NED, elk met een link: neem de hele regel over. Bij alle andere tools verandert de bronvermelding niet.

### 1.11.0 (30-11-2026)
- Nieuwe tool `accu_en_contract_berekenen`: thuisaccu en energiecontract in één keer. Eerst de accu (zoals `thuisbatterij_berekenen`, met advies per soort), dan alle contracten van de gekozen soort, zonder accu en met wat de accu op de meter verandert (`meter`). De volgorde (`ranked_on`) is op de totale kosten in het eerste jaar, met gas: met accu als die zich binnen de levensduur terugverdient, anders zonder. Ook het goedkoopste contract met welkomstbonus en het contract met de hoogste netto opbrengst van terugleveren, met de plek op kosten. Zonder `teruglevering` schatten we die uit het vermogen van de panelen. Het contract begint niet voor 1 januari 2027. Bij een dynamisch contract staan de contracten zonder accu. `safety` noemt het advies van Milieu Centraal.

### 1.10.0 (30-11-2026)
- Nieuwe tool `gemiddelde_energieprijs`: de gemiddelde prijs per kWh en per m³ (incl. energiebelasting en btw, en als leveringstarief) en het gemiddelde maandbedrag per contractvorm, met per vaste en variabele contractvorm vanaf welke prijs een contract goedkoop of duur is. Geen invoer nodig.
- Nieuwe tool `verwachting_energieprijzen`: wat de markt verwacht voor de komende 12 maanden (gemiddelde van de termijnprijzen), met de periode, de datum van de verwachting en de dag van onze controle, en wat er op 1 januari verandert aan energiebelasting en netbeheerkosten. Geen invoer nodig; geen eigen voorspelling.
- `tools/list` geeft alle tools op één pagina.

### 1.9.0 (23-11-2026)
- Nieuwe tool `zonnepanelen_berekenen`: wat zonnepanelen een huishouden opleveren vanaf 2027, per uur doorgerekend met de zonnestraling van het KNMI (en de beursprijzen bij dynamisch). Opwek per dakvlak naar richting, hellingshoek en schaduw (oost-west = de helft van de panelen op elk dakvlak, of een tweede dakvlak), eigen gebruik en teruglevering, de besparing per contract, de terugverdientijd met onze richtprijs of de prijs van je offerte, het beste aantal panelen, de omvormer (string, optimizers of micro) en wat je wel en niet moet doen. Met warmtepomp en elektrische auto. Het antwoord linkt naar dezelfde berekening op enfy.nl (/rekenhulp/zonnepanelen/bereken).
- `vergelijk_energie`: met teruglevering ook `saldering_end`, wat het einde van salderen per 1 januari 2027 kost, met één typisch vast contract en met de goedkoopste aanbieding.

### 1.8.0 (21-11-2026)
- `eigen_contract_vergelijken`: nieuw argument `eigen_contractvorm` (vast, variabel of dynamisch) voor je huidige contract. Bij variabel geen einddatum en geen opzegvergoeding; bij dynamisch de inkoopvergoeding in plaats van een stroomprijs. `contract` blijft een filter op de aanbiedingen; staat het er zonder `eigen_contractvorm`, dan zegt het antwoord bovenaan wat het filter deed.
- `vergelijk_energie` en `eigen_contract_vergelijken`: `aantal` boven het maximum (10) geeft geen fout meer maar de 10 aanbiedingen, met een "Let op"-regel en `input_notes`.
- De meest gevraagde berekeningen (vergelijken, vast of dynamisch, thuisbatterij) staan vooraf klaar, ook direct na nieuwe tarieven: geen wachttijd van enkele seconden meer bij de eerste vraag.

### 1.7.0 (19-11-2026)
- Nieuwe tool `aanmelden_updates`: aanmelden voor mails van enfy.nl (herinnering 8 en 2 weken voordat je contract afloopt, maandoverzicht van de goedkoopste contracten, prijswijzigingen van je leverancier). Dubbele bevestiging: wij sturen een mail met precies wat je krijgt, pas na je klik gaat het in. Alleen met jouw toestemming en je eigen e-mailadres; het adres komt niet in ons logboek. Geen aanbiedingen.
- De rekenende tools (`vergelijk_energie`, `eigen_contract_vergelijken`, `dynamisch_of_vast`) sluiten af met een korte tip dat aanmelden kan.
- `eigen_contract_vergelijken`: de bandbreedte van een dynamisch contract staat in dezelfde volgorde als de jaarkosten, in hele euro's ("€ 341 tot € 759 duurder").
- Links in de tekst: een punt of komma na een link valt niet meer in de link.
- Dynamische contracten rekenen met de verwachte beursprijs voor de komende 12 maanden (gemiddelde van de termijnprijzen, dynamische-energieprijzen.nl) in plaats van het gemiddelde van de afgelopen 12 maanden; die en "zo duur als de afgelopen 30 dagen" staan als scenario in `dynamisch_of_vast`.

### 1.6.6 (19-11-2026)
- **`thuisbatterij_berekenen`: verlies in de voorbeelddagen.** Per dag `loss_kwh` (verlies bij laden en ontladen), `grid_charge_price_micro` (gemiddelde prijs van de stroom die uit het net in de batterij ging) en `grid_charge_price_after_loss_micro` (wat een kWh uit de batterij daardoor kost: ÷ het rendement), en `day_profiles.round_trip_efficiency`. Het verlies zat al in de opbrengst en in de keuzes van de slimme sturing; nu staat het er ook als getal.

### 1.6.5 (19-11-2026)
- **`thuisbatterij_berekenen`: voorbeelddagen per uur** (`day_profiles`). Voor het huis en de batterij van het antwoord drie echte dagen uit de afgelopen 12 maanden, per uur de prijs van kopen en terugleveren (incl. btw), de zonnestroom, het verbruik, laden (zon of net), ontladen (huis of net) en wat er in de batterij zit: 2026 dynamisch met salderen (goedkoop laden en duur terugleveren), een zomerdag in 2027 met een vast of variabel contract (laden met zonnestroom) en 2027 dynamisch (goedkoop inkopen voor eigen gebruik). Per dag de opbrengst, het gemiddelde per dag en de opbrengst per jaar met die regels, en waarom juist deze dag (de middelste). Dezelfde rekenkern als de grafieken op <https://enfy.nl/rekenhulp/thuisbatterij>.

### 1.6.4 (18-11-2026)
- **Titel `enfy.nl energievergelijker (Nederland)`** (was `enfy …`), gelijk aan de servernaam en de bronvermelding.
- **Publieke repository** met deze documentatie, `server.json` en het icoon: <https://github.com/kaprudy/enfy-mcp> (geen code; de server draait op enfy.nl). `server.json` noemt hem als `repository`.

### 1.6.3 (18-11-2026)
- **Servernaam `enfy.nl`**: `serverInfo.name` is nu het domein, gelijk aan de bronvermelding (was `enfy`). De registernaam `nl.enfy/energievergelijker` en de URL `https://enfy.nl/mcp` blijven gelijk; bestaande koppelingen werken door.

### 1.6.2 (18-11-2026)
- **Bronvermelding noemt het domein**: `citation.text`, `citation.name`, `attribution` en `meta.source` zeggen "enfy.nl" in plaats van "enfy" ("Bron: enfy.nl (18 november 2026), https://enfy.nl/…"), ook in de REST-API.
- **Links weer met `utm_medium=ai`**: elke link naar enfy.nl in een antwoord heeft `utm_source=mcp&utm_medium=ai&utm_campaign=<tool>` (in 1.6.0 en 1.6.1 zonder `utm_medium`).

### 1.6.1 (18-11-2026)
- **`dynamisch_of_vast`: scenario's met de gasprijs van dat jaar.** Het 2022-scenario rekende gas met de terugvalprijs (€ 0,35/m³) omdat er voor 2021–2022 te weinig dubbel gecontroleerde gasprijzen waren; de rekenkern gebruikt nu alleen gecontroleerde prijzen als dat er genoeg zijn, anders alle prijzen van die periode. Het scenario "zo duur als de afgelopen 30 dagen" schaalt ook de gasprijs. Per scenario `gas_market_avg`, in `market` het gasniveau, en `scenario_gas_follows_market` (false = gasprijs van het contract is vast of variabel, alleen stroom beweegt). Een scenario dat op een terugvalprijs zou rekenen, valt weg.
- **`dynamisch_of_vast`: de kop vergelijkt ook met de goedkoopste vaste (elke looptijd) of variabele aanbieding**, naast vast 1 jaar; nieuw veld `dynamic_minus_best_fixed_or_variable_year1_cents`.
- **Filtertekst**: `eigen_contract_vergelijken` en `vergelijk_energie` noemen de gefilterde set ("alle 48 vaste contracten van 1 jaar", "variabele contracten met groene stroom uit Nederland") in plaats van altijd "vaste en variabele aanbiedingen"; `eigen_contract_vergelijken` geeft ook `filters` terug.
- **Instructies**: roep alleen tools aan die in je toollijst staan; met een oudere lijst zonder `methode_en_dekking` de resource `methode`.

### 1.6.0 (18-11-2026)
- **Nieuwe tool `methode_en_dekking`**: hoe we vergelijken (volgorde alleen op kosten, welkomstbonus, wat wel en niet meetelt, privacy, geen betaalde volgorde) en hoe volledig en actueel de gegevens zijn: leveranciers en producten in de vergelijking (en welke niet, met reden), de laatste tariefcontrole per leverancier met de oudste en nieuwste, tot welke dag we stroom- en gasprijzen hebben en welke jaren energiebelasting en netbeheertarieven (definitief, voorlopig of voorstel). Met `leverancier` voor één leverancier.
- **`defaults_used`** in `vergelijk_energie`, `eigen_contract_vergelijken`, `dynamisch_of_vast` en `thuisbatterij_berekenen`: welke invoer we aannamen (`field`, `value`, `label`, `ask`), plus één regel "Aangenomen … Preciezer met …" in de tekst. Nieuwe invoer `ingang` (ingangsdatum).
- **Slankere antwoorden** (`vergelijk_energie` op echte data: tekst −27%, `structuredContent` −23%): geen link meer per aanbieding in de tekst (de slotregel linkt naar alle aanbiedingen), per aanbieding `anchor` in plaats van de hele `url` (link = `result_url` + `#` + `anchor`), gedeelde aannames één keer in `offer_assumptions` en `dynamic_assumptions` met per aanbieding alleen `extra_assumptions`, het lege veld `product.green` weg, en de links zonder `utm_medium=ai`.
- **Alleen links naar enfy.nl** (en openbare bronnen): `green_origin.*.source_url` (de site van de leverancier) is vervangen door `green_origin.evidence_url`, het deel van onze leverancierspagina met die bron en de controledatum. De REST-API is ongewijzigd.
- **Neutrale slotregel** in plaats van "Volgende stap … stap over": "Alle aanbiedingen en de berekening per aanbieding: [onze vergelijking](…)".
- **serverInfo** met titel, beschrijving, website en het enfy-icoon (PNG 512 en SVG). De lijsten zijn een uur cachebaar voor iedereen (`ttlMs: 3600000`, `cacheScope: public`).
- **Engels**: Engelse trefwoorden in de toolbeschrijvingen en de instructies (Nederlands eerst, toolnamen ongewijzigd).

### 1.5.0 (18-11-2026)
- Gepubliceerd in het officiële MCP Registry als `nl.enfy/energievergelijker` (domeinverificatie via enfy.nl, icoon).
- Sinds 1.4.0 (additief): herkomst van groene stroom per aanbieding (`green_origin`, filter `groen_nl`), leveranciersnamen linken naar hun pagina op enfy.nl, advies over de soort thuisbatterij (`installatie=advies`, `recommendation`), `contract_advice` in `dynamisch_of_vast`, een geminimaliseerd logboek van tool-aanroepen (90 dagen, zonder IP) en rekenende tools in de rekenlimiet.
