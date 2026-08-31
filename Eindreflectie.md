## Eindreflectie

### Het proces

Deze herkansing begon moeilijk. Toen ik mijn laptop openklapte had ik bijna een paniekaanval en zag ik even niet meer hoe ik alles nog ging doen. Ik heb dat gevoel over me heen laten komen, en daarna ben ik teruggekomen met een andere insteek.

Die andere insteek was: kijk eerst wat er precies nodig is. Ik heb de randvoorwaarden goed doorgenomen, gekeken naar het werk van andere studenten voor een realistischere verwachting, en daarna eerlijk naar mijn eigen project gekeken. Wat had ik al? Wat ontbrak er nog? Wat was haalbaar binnen de tijd?

Dat leverde twee concrete conclusies op:
1. De carrousel moest opnieuw — wat ik had liep niet soepel en paste niet bij mijn ontwerp.
2. Voor de twee verplichte Web API's kon ik één idee kiezen: een equalizer met de Web Audio API, de Canvas API en de Picture-in-Picture API.

---

### Wat ik anders heb gedaan

Normaal wil ik altijd doorzetten voor wat ik in mijn hoofd heb. Dat werkt niet altijd, en zeker niet met beperkte tijd. Dit project heeft me geleerd dat een stap terug zetten soms meer oplevert dan doorgaan. De carrousel versimpelen voelde in eerste instantie als opgeven, maar het resultaat was een component dat wél werkte, wél soepel liep en wél bij het ontwerp paste.

Ik heb ook geleerd dat structuur helpt. Een snel Figma-ontwerp maken voordat ik begon met coderen zorgde ervoor dat ik niet afdwaalde. 

---

### Technisch

De onderdelen waar ik het meest van heb geleerd zijn de mobiele carrousel en de equalizer.

Een bug bij de mobiele carrousel leek op het eerste gezicht een klein probleem (het eerste en laatste record waren niet bereikbaar) maar het oplossen ervan vergde een goed begrip van hoe `scroll-snap`, `padding-block` en `scroll-padding-block` zich tot elkaar verhouden en veel doorzettingsvermogen. Ik heb meerdere oplossingen geprobeerd die elk een nieuw probleem introduceerden, totdat ik uiteindelijk met een mix van de verschillende dingen die ik had geprobeerd de carrousel wel werkend kreeg.

De equalizer was een leuke uitdaging. Ik had eerder al met de Web Audio API gewerkt, maar de combinatie met Picture-in-Picture was nieuw. Het grootste obstakel was dat de PiP API niet direct met een `<canvas>` werkt, ik moest de canvas-output via `captureStream()` naar een verborgen `<video>` sturen. Dat was een goed voorbeeld van hoe je soms een omweg moet bedenken omdat de directe route niet beschikbaar is.

---

### Wat ik nog zou doen met meer tijd

- Tijdsafhankelijke achtergrond gecombineerd met een weersverwachting
- Inlogfunctie zodat gebruikers hun eigen Discogs-collectie kunnen gebruiken
- Betere foutafhandeling: wat als een genre maar drie platen heeft maar de gebruiker om zes vroeg?
- Een uitgebreidere detailpagina per record
- Animaties en micro-interacties
- Een laadscherm met een draaiende plaat
- Astro components gebruiken voor herbruikbare UI-onderdelen

---

### Conclusie

Ik ben trots op hoe ik dit project heb aangepakt. Niet omdat alles perfect is geworden, dat is het niet, maar omdat ik het anders heb gedaan dan normaal. Ik heb prioriteiten gesteld, losgelaten wat niet haalbaar was en toch iets opgeleverd waar ik achter kan staan. Dat voelt voor mij als de grootste winst van dit vak.