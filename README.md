[Nederlands](README.md)

![Version](https://img.shields.io/badge/Version-1.0.0-red)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026%2B-blue.svg)](https://www.home-assistant.io/)
[![Automation](https://img.shields.io/badge/Home%20Assistant-Automation-success.svg)](Automations.yaml)
[![Dashboard](https://img.shields.io/badge/Home%20Assistant-Dashboard-success.svg)](Dashboard.yaml)

# Waterverbruik monitor – Home Assistant

Een uitgebreide waterverbruikmonitor voor Home Assistant, gebaseerd op een HomeWizard-watermeter.

Met dit project registreer je het dagelijkse, wekelijkse, maandelijkse en jaarlijkse waterverbruik. Daarnaast controleert Home Assistant automatisch of het waterverbruik afwijkt van het normale patroon en of er 's nachts onverwacht water stroomt.

Het project bevat ook een optionele koppeling met Google Sheets voor het automatisch vastleggen van meetgegevens.

<p align="center">
  <img src="Afbeelding1.png" width="500">
</p>

<p align="center">
  <img src="Afbeelding2.png" width="500">
</p>

<p align="center">
  <img src="Afbeelding3.png" width="500">
</p>

<p align="center">
  <img src="Afbeelding4.png" width="500">
</p>

<p align="center">
  <img src="Afbeelding5.png" width="500">
</p>

---

## Wat doet dit project?

De waterverbruikmonitor verzamelt en analyseert waterverbruiksgegevens en maakt afwijkingen inzichtelijk.

De belangrijkste functies zijn:

- Registratie van het dagelijkse waterverbruik.
- Berekening van het gemiddelde week- en maandverbruik.
- Berekening van een voortschrijdend gemiddelde over zeven volledige dagen.
- Automatische detectie van afwijkend waterverbruik.
- Een waarschuwing wanneer het verbruik meerdere dagen achtereen te hoog is.
- Detectie van langdurige waterstroming tijdens de nacht.
- Automatische registratie van meetgegevens in Google Sheets (optioneel).
- Een dashboard waarop de belangrijkste gegevens overzichtelijk worden weergegeven.

Het doel is niet alleen om waterverbruik te meten, maar vooral om veranderingen en mogelijke problemen tijdig te signaleren.

## Benodigdheden

Voor dit project heb je het volgende nodig:

- Een HomeWizard-watermeter.
- De HomeWizard-integratie in Home Assistant.
- Een werkende notificatie-integratie.

Voor de optionele Google Sheets-registratie is daarnaast een geschikte Google Sheets-integratie nodig.

### Gebruikte HomeWizard-entiteiten

| Entiteit | Functie | Eenheid |
|---|---|---|
| `sensor.watermeter_195200_water_gebruik` | Actueel waterdebiet | L/min |
| `sensor.watermeter_195200_totaal_water_verbruik` | Totaal gemeten waterverbruik | m³ |
| `sensor.watermeter_reading` | Gecorrigeerde totaalstand | m³ |

De gecorrigeerde sensor `sensor.watermeter_reading` vormt de basis voor de Utility Meters.

**Let op:** controleer of jouw HomeWizard-integratie dezelfde entiteitsnamen gebruikt. Pas deze zo nodig aan in de YAML-bestanden.

## Correctie van de watermeterstand

De HomeWizard-watermeter levert een cumulatieve waterstand. Voor dit project wordt een aanvullende templatesensor gebruikt om de bestaande beginstand van de watermeter mee te nemen.

Bij ingebruikname van de HomeWizard-watermeter stond de watermeter op:

**88,005 m³**

De gecorrigeerde sensor telt deze beginstand op bij de door HomeWizard gemeten totaalstand.
Vervang 88.005 door de meterstand die gold toen jouw HomeWizard-watermeter in gebruik werd genomen.
Hierdoor ontstaat één doorlopende watermeterstand die als bron kan dienen voor de Utility Meters.

De sensor heeft de volgende eigenschappen:

- `device_class: water`
- `state_class: total_increasing`
- Eenheid: m³

Gebruik de gecorrigeerde sensor als bron voor alle Utility Meters. Zo voorkom je dat verschillende onderdelen van de registratie met verschillende beginstanden werken.

## Utility Meters

Met de Utility Meter-integratie wordt het totale waterverbruik automatisch verdeeld over verschillende perioden.

| Entiteit | Meetperiode |
|---|---|
| `sensor.waterverbruik_dag` | Dag |
| `sensor.waterverbruik_week` | Week |
| `sensor.waterverbruik_maand` | Maand |
| `sensor.waterverbruik_jaar` | Jaar |

De meters worden automatisch gereset aan het begin van de betreffende periode.

### Dagelijkse verbruikshistorie

Voor het berekenen van het gemiddelde worden zeven helpers gebruikt:

- `input_number.water1`
- `input_number.water2`
- `input_number.water3`
- `input_number.water4`
- `input_number.water5`
- `input_number.water6`
- `input_number.water7`

De volgorde is als volgt:

| Helper | Betekenis |
|---|---|
| `water1` | Gisteren |
| `water2` | Twee dagen geleden |
| `water3` | Drie dagen geleden |
| `water4` | Vier dagen geleden |
| `water5` | Vijf dagen geleden |
| `water6` | Zes dagen geleden |
| `water7` | Zeven dagen geleden |

Iedere dag worden de waarden één positie doorgeschoven. Het verbruik van gisteren wordt opgeslagen in `water1`.

### Overige helpers

| Helper | Functie |
|---|---|
| `input_number.water_geldige_dagen` | Houdt bij hoeveel volledige meetdagen beschikbaar zijn |
| `counter.water_boven_alarmdrempel_dagen` | Telt opeenvolgende dagen met afwijkend verbruik |
| `input_boolean.water_nachtmelding_verstuurd` | Voorkomt herhaalde nachtelijke meldingen |

Voor de optionele Google Sheets-registratie zijn aanvullende helpers opgenomen.

## Templates

De templates berekenen aanvullende waarden op basis van de gemeten gegevens en de opgeslagen historie.

De belangrijkste templatesensors zijn:

| Sensor | Functie |
|---|---|
| `sensor.water_weekgemiddelde` | Gemiddeld verbruik per dag in de huidige kalenderweek |
| `sensor.water_maandgemiddelde` | Gemiddeld verbruik per dag in de huidige kalendermaand |
| `sensor.water_7_dagen_gemiddelde` | Gemiddeld verbruik over zeven volledige dagen |
| `sensor.water_alarmdrempel` | Alarmgrens op basis van het zevendaags gemiddelde |
| `sensor.water_geldige_meetdagen` | Aantal beschikbare volledige meetdagen |

De alarmdrempel wordt berekend op basis van het gemiddelde over zeven volledige dagen.
De grens ligt **25% boven dit gemiddelde**.

Voorbeeld:

| Berekening | Waarde |
|---|---:|
| Gemiddeld dagverbruik | 0,300 m³ |
| Alarmdrempel (+25%) | 0,375 m³ |

Wanneer het dagelijkse verbruik boven deze grens uitkomt, wordt dit als een afwijkende dag geregistreerd.
De templates voor nachtelijke stroming en de bijbehorende meldstatus zijn eveneens opgenomen in `Templates.yaml`.

### Opbouw van de meetgeschiedenis

De monitor heeft eerst zeven volledige meetdagen nodig voordat de afwijkingscontrole actief wordt.
Tot die tijd wordt de historische meetreeks opgebouwd. Hierdoor wordt voorkomen dat een onvolledig gemiddelde tot onterechte waarschuwingen leidt.

## Automatiseringen

De automatiseringen vormen het hart van de waterverbruikmonitor.

### Dagelijkse registratie

Iedere dag wordt het verbruik van de voorgaande dag opgeslagen.
De historische waarden worden één positie doorgeschoven. Op deze manier blijft altijd een reeks van zeven volledige dagen beschikbaar.

### Controle op afwijkend verbruik

Iedere dag wordt het verbruik van de afgelopen dag vergeleken met de ingestelde alarmdrempel.

- Ligt het verbruik onder de alarmdrempel, dan wordt de teller teruggezet.
- Ligt het verbruik boven de alarmdrempel, dan wordt de teller met één verhoogd.
- Na drie opeenvolgende afwijkende dagen wordt een waarschuwing verstuurd.

Door meerdere dagen achtereen te controleren, wordt voorkomen dat een eenmalig hoger waterverbruik direct een alarm veroorzaakt.

### Nachtelijke stroming

De monitor controleert of er tijdens de nacht langdurig water stroomt.

De gebruikte instellingen zijn:

- Detectiegrens: meer dan 0,1 liter per minuut.
- Vertraging: 15 minuten onafgebroken stroming.
- Controleperiode: 00:00 tot 06:15 uur.

Wanneer de stroming gedurende deze periode aanhoudt, wordt een melding verstuurd.
De vertraging voorkomt meldingen door korte waterafnames, bijvoorbeeld het gebruik van een toilet.
De melding wordt maximaal één keer per nacht verstuurd. De volgende dag wordt de meldbeveiliging automatisch gereset.

## Google Sheets (optioneel)

De waterverbruikmonitor kan worden uitgebreid met automatische registratie in Google Sheets.
Hiermee ontstaat een historisch overzicht dat ook buiten Home Assistant beschikbaar blijft.

De registratie bevat onder andere:

| Kolom | Inhoud |
|---|---|
| Datum | Registratiedatum |
| Dag | Dag van de week |
| Dagverbruik_m3 | Waterverbruik van de vorige dag |
| Zevendaags_gemiddelde_m3 | Gemiddeld verbruik |
| Alarmdrempel_m3 | Berekende alarmgrens |
| Opeenvolgende_afwijkende_dagen | Stand van de afwijkingsteller |
| Nachtstroming_na_dag | Of er een nachtelijke melding is verstuurd |

De registratie vindt dagelijks plaats om 06:20 uur.

De gebruikte referentiewaarden worden tijdens de dagelijkse registratie veiliggesteld, zodat de waarden in Google Sheets overeenkomen met de controle die eerder die nacht heeft plaatsgevonden.
De Google Sheets-functionaliteit is optioneel. Zonder deze uitbreiding blijft de volledige waterverbruikmonitor functioneren.

## Entity-ID's aanpassen

De entity-ID's in dit project zijn voorbeelden uit mijn eigen Home Assistant-installatie.

Vervang deze door de overeenkomstige entity-ID's uit jouw eigen installatie.

Controleer daarbij alle YAML-bestanden, waaronder:

- Templates.
- Automatiseringen.
- Helpers.
- Dashboard.
- Notificatieservices.

Meer informatie over het aanpassen van entity-ID's vind je in mijn aparte handleiding:

[Entities – Entity-ID's aanpassen](https://github.com/henkhoekema/Entities).

## Disclaimer

Deze automatisering wordt aangeboden als hulpmiddel voor monitoring en analyse van elektriciteitsverbruik.

De auteur aanvaardt geen aansprakelijkheid voor schade, letsel, gevolgschade of gemiste meldingen die voortvloeien uit het gebruik, de werking of het niet functioneren van deze automatisering.

Gebruik ervan geschiedt volledig op eigen risico. De automatisering vervangt nooit geschikte elektrische beveiligingen, professionele controles of de geldende veiligheidsvoorschriften.

## Licentie en gebruiksvoorwaarden

Deze automatisering mag vrij worden gebruikt en aangepast voor eigen gebruik.

Bij het publiceren, verspreiden of delen van deze automatisering, of van geheel of gedeeltelijk daarop gebaseerde aangepaste versies, is bronvermelding verplicht. Daarbij moet de oorspronkelijke auteur worden vermeld en moet, waar redelijkerwijs mogelijk, een verwijzing naar de oorspronkelijke repository worden opgenomen.

Het is niet toegestaan deze automatisering of afgeleide versies als volledig eigen oorspronkelijk werk te presenteren zonder de oorspronkelijke auteur te erkennen.

Deze automatisering wordt aangeboden zonder enige garantie. Gebruik en aanpassing geschieden op eigen risico.
