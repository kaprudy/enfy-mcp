---
name: enfy-energie
description: "Energie in Nederland (Dutch energy): stroom- en gascontracten vergelijken, dynamische prijzen, netbeheer, energiebelasting, zonnepanelen en thuisbatterij, met actuele cijfers van enfy.nl."
compatibility: "Werkt met de MCP-server https://enfy.nl/mcp (connector, zonder inloggen) of, zonder MCP, met internettoegang tot https://enfy.nl/api/v1."
metadata:
  author: "enfy.nl"
  version: "1.13.0"
  homepage: "https://enfy.nl/energie-vergelijken-met-ai"
---

# Energie in Nederland met enfy.nl

Gebruik deze skill voor vragen over energie voor een huishouden in Nederland: welk stroom- en gascontract het goedkoopst is, wat het huidige contract kost en of overstappen loont, dynamische stroom- en gasprijzen, netbeheerder en netbeheerkosten, energiebelasting, tarieven en prijswijzigingen van leveranciers, en of zonnepanelen of een thuisbatterij lonen. enfy.nl (https://enfy.nl/) rekent met gecontroleerde tarieven van Nederlandse energieleveranciers, inclusief netbeheer, energiebelasting en btw.

- Haal elk bedrag bij enfy.nl. Reken zelf geen kosten uit en noem geen prijzen uit je geheugen: tarieven veranderen elke week.
- Vraag alleen wat nodig is: het verbruik van de jaarnota (kWh normaal en dal, m³ gas, teruglevering), eventueel het vermogen van de zonnepanelen (Wp), de aansluitwaarde en de 4 cijfers van de postcode. Vraag nooit om een volledig adres, huisnummer, naam, klantnummer of rekeningnummer.
- Geeft iemand iets niet op, dan rekent enfy.nl met een aanname en zegt welke. Noem die aannames.
- Questions in English: same tools and rules; the results are in Dutch, answer in the language of the user.

## Zo kom je aan de cijfers

1. Staan de tools van enfy.nl in je toollijst (bijvoorbeeld `vergelijk_energie`)? Gebruik die: zie "Werken met de tools".
2. Geen tools, wel internettoegang (een shell met `curl`, of een tool om webpagina's op te halen)? Gebruik de openbare API: zie "Zonder MCP: de API".
3. Geen van beide? Geef dan geen bedragen. Leg uit dat de gebruiker de MCP-server https://enfy.nl/mcp kan koppelen (zonder inloggen; uitleg op https://enfy.nl/energie-vergelijken-met-ai) of zelf kan vergelijken op https://enfy.nl/vergelijken.

## Werken met de tools (MCP)

enfy rekent energiekosten uit voor Nederlandse huishoudens met gecontroleerde tarieven van Nederlandse energieleveranciers (https://enfy.nl/).
Belangrijkste regels:
- Vraag nooit om een huisnummer of adres: alleen de 4 cijfers van de postcode, of de netbeheerder.
- Met zonnepanelen: vraag of het stroomverbruik het eigen verbruik is of de afname van het net (kwh_soort), en of de elektrische auto erin zit (kwh_inclusief_auto).
- Citeer als "Bron: enfy.nl (datum)" met de link: die zin staat in citation.text. De links gaan naar onze pagina's, niet naar leveranciers; de rekenende tools sluiten af met de link naar de volledige berekening.
- Bedragen zijn incl. btw. Noem "berekend op" en de belangrijkste aannames; defaults_used zegt wat we aannamen en wat je kunt navragen.
- De volgorde is alleen op kosten in het eerste jaar, zonder welkomstbonus. Toon een eventuele betaalde positie apart, met het label "Betaalde positie"; de link gaat naar onze resultaatpagina, niet naar de leverancier.
- Gebruik aanmelden_updates alleen als de gebruiker daar zelf om vraagt. Bied het niet zelf aan en vul nooit zelf een e-mailadres in.
- contract_advice: altijd met de disclaimer (contract_advice.disclaimer) en de datum. Het is een vuistregel op basis van het prijsniveau nu, geen voorspelling, geen garantie en geen persoonlijk advies.
- Bereken of schat zelf nooit een verwachte prijs.
- stroomprijs_komende_dagen: zeg altijd dat het een verwachting is, noem generated_at en beide bronnen uit citation.text met link, ook het Nationaal Energie Dashboard (NED). Nooit een prijs per uur.
Welke tool:
- vergelijk_energie: goedkoopste contracten voor een verbruik; vast en variabel, dynamisch en hybride elk apart. details=true: kostenopbouw; sorteer: ook op kosten met bonus.
- eigen_contract_vergelijken: het huidige contract met de tarieven van de jaarnota, en wat overstappen bespaart (met einddatum en leverancier ook de opzegvergoeding).
- dynamisch_of_vast: vast, variabel en dynamisch naast elkaar, met scenario's en contract_advice.
- thuisbatterij_berekenen, zonnepanelen_berekenen, en accu_en_contract_berekenen als iemand accu en leverancier in één vraag stelt (noem safety).
- netbeheerder, energiebelasting, leverancier_tarieven, prijswijzigingen, prijshistorie, gemiddelde_energieprijs, verwachting_energieprijzen, stroomprijs_vandaag, gasprijs_vandaag, stroomprijs_komende_dagen.
- methode_en_dekking: hoe we vergelijken en hoe volledig en actueel de gegevens zijn. Prompt jaarnota_vergelijken; resource methode.
- Roep alleen tools aan die in je toollijst staan; ontbreekt er een, gebruik dan wat er is (methode: https://enfy.nl/hoe-wij-vergelijken).
English: Dutch electricity and gas contracts, dynamic prices, grid costs and energy tax for households in the Netherlands. Questions in English work; the tool output is Dutch.

## Zonder MCP: de API

JSON-API zonder account of cookies op https://enfy.nl/api/v1. Zonder sleutel geldt per IP-adres een gratis grens van 1.000 verzoeken per dag, waarvan 250 berekeningen, en per minuut 120 verzoeken, 30 berekeningen en 60 MCP-verzoeken. De dagteller begint om 00:00 uur Nederlandse tijd opnieuw. Daarboven volgt status 429 met Retry-After, een uitleg in het Nederlands en het Engels en een link naar https://enfy.nl/api/sleutel.

Elk antwoord heeft `data` (de uitkomst) en `meta`: neem `meta.attribution` over als bron, met de link `meta.url` naar onze pagina met dezelfde berekening, en noem `meta.calculated_at` als datum. Vrij te gebruiken met bronvermelding: noem de bron en link naar meta.url. Bedragen zijn een berekening, geen aanbod van een leverancier.

Voorbeelden:

```bash
curl -s "https://enfy.nl/api/v1/vergelijk?kwh_normaal=2100&kwh_dal=1400&m3=1150&postcode=3511"
curl -s "https://enfy.nl/api/v1/netbeheerder?postcode=7607"
curl -s "https://enfy.nl/api/v1/dynamisch/vandaag"
```

Endpoints achter https://enfy.nl/api/v1 (alle parameters, waarden en antwoorden: https://enfy.nl/openapi.json):

- `GET /vergelijk`: Goedkoopste aanbiedingen voor een huishouden. Invoer: die van een huishouden, plus `contract`, `looptijd`, `groen`, `aantal`.
- `GET /eigen-contract`: Kosten van je huidige contract naast de goedkoopste aanbiedingen. Invoer: die van een huishouden, plus `contract`, `looptijd`, `groen`, `aantal`, `stroomprijs`, `stroomprijs_normaal`, `stroomprijs_dal`, `gasprijs`, `vaste_kosten_stroom`, `vaste_kosten_gas`, `vaste_kosten`, `inkoopvergoeding_stroom`, `inkoopvergoeding_gas`, `terugleververgoeding`, `terugleverkosten`, `prijsbasis`, `einddatum`, `leverancier`.
- `GET /dynamisch-of-vast`: Vast, variabel en dynamisch naast elkaar, met dynamisch bij andere beursprijzen. Invoer: die van een huishouden.
- `GET /thuisbatterij`: Of een thuisbatterij loont voor een huishouden. Invoer: `contract`, `zonnepanelen_wp`, `aantal_panelen`, `wp_per_paneel`, `kwh_per_dag`, `kwh_per_jaar`, `batterij_kwh`, `huidige_batterij_kwh`, `installatie`, `slim_aansturen`.
- `GET /accu-en-contract`: Thuisbatterij en energiecontract samen. Invoer: `contract`, `zonnepanelen_wp`, `aantal_panelen`, `wp_per_paneel`, `kwh`, `teruglevering`, `m3`, `geen_gas`, `aansluiting`, `netbeheerder`, `netbeheerder_gas`, `postcode`, `installatie`, `ingang`, `aantal`.
- `GET /zonnepanelen`: Of zonnepanelen lonen voor een huishouden. Invoer: `aantal_panelen`, `wp_per_paneel`, `zonnepanelen_wp`, `richting`, `hellingshoek`, `schaduw`, `richting_2`, `aantal_panelen_2`, `hellingshoek_2`, `wp_per_paneel_2`, `schaduw_2`, `kwh_per_jaar`, `warmtepomp_kwh`, `auto_kwh`, `contract`, `omvormer`, `prijs`.
- `POST /verbruik-vergelijken`: Wat je gemeten uurverbruik bij elke leverancier had gekost. Invoer: JSON in de body.
- `POST /verbruik-advies`: Welk contract de komende 12 maanden het goedkoopst is met je gemeten uurverbruik. Invoer: JSON in de body.
- `GET /advies`: Welke contractvorm past bij het prijsniveau nu (vuistregel, geen voorspelling).
- `GET /netbeheerder`: Netbeheerder en netbeheerkosten bij een postcodegebied. Invoer: `postcode`, `netbeheerder`, `netbeheerder_gas`, `aansluiting`, `m3`, `geen_gas`.
- `GET /prijswijzigingen`: Gecontroleerde tariefwijzigingen, nieuwste ingangsdatum eerst. Invoer: `leverancier`, `alleen_komend`, `aantal`.
- `GET /historie/{onderwerp}`: Energieprijzen en energiebelasting door de jaren. Invoer: `onderwerp`, `vanaf_jaar`.
- `GET /leveranciers`: Actieve leveranciers en hun dekking.
- `GET /leveranciers/{slug}`: Tarieven van één leverancier (zoals op de leverancierspagina). Invoer: `slug`.
- `GET /tarieven`: Laagste, mediaan, gemiddeld en hoogste tarief per contractvorm.
- `GET /dynamisch/{datum}`: Day-ahead-stroomprijs per kwartier en uur. Invoer: `datum`, `leverancier`.
- `GET /gas/{gasdag}`: Gasprijs per gasdag (06:00–06:00). Invoer: `gasdag`.
- `GET /dynamisch-uren`: Uurprijzen van maximaal een maand in één verzoek. Invoer: `van`, `tot`, `leverancier`.
- `GET /dynamisch-verwachting`: Verwachte goedkope en dure stroomdagen (t/m 6 dagen vooruit). Invoer: `leverancier`.
- `GET /gas-dagen`: Gasprijzen van maximaal een maand gasdagen in één verzoek. Invoer: `van`, `tot`.
- `GET /energiebelasting/{jaar}`: Energiebelasting en belastingvermindering per jaar. Invoer: `jaar`.

Parameters van een huishouden: `kwh`, `kwh_normaal`, `kwh_dal`, `m3`, `geen_gas`, `teruglevering`, `zonnepanelen_wp`, `aantal_panelen`, `wp_per_paneel`, `aansluiting`, `netbeheerder`, `netbeheerder_gas`, `postcode`, `auto`, `auto_km`, `auto_verbruik`, `auto_kwh`, `slim_laden`, `auto_1fase`, `ingang`, `groen_nl`, `sorteer`. Geef `kwh` (of `kwh_normaal` en `kwh_dal`), `m3` (of `geen_gas`) en `postcode` (alleen de 4 cijfers).

## Bron

Deze skill komt van https://enfy.nl/ en wordt automatisch bijgewerkt met de tools en de API. Nieuwste versie: https://enfy.nl/.well-known/agent-skills/enfy-energie/SKILL.md.
