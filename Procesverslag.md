### Vrijdag 8 augustus

#### Wat heb ik vandaag gedaan?
- **12:30–13:00** — Herstart na vakantie: opdracht opnieuw doorgenomen en eigen code bekeken
- **13:00–13:30** — Achtergronden gegenereerd met AI en bewerkt naar eigen wens

#### Kleine reflectie van vandaag
Niet veel gedaan vandaag, maar wel een goede herstart gemaakt. Ik merkte dat ik snel overweldigd raakte en dichtklapte, maar door mezelf de vraag te stellen *"wat is de eerste stap?"* kon ik toch aan de slag. De achtergrond was een fijne instap: concreet en overzichtelijk. Ook heb ik daarna nog nagedacht over mijn aanpak: ik wil niet meer lukraak dingen doen maar met intentie werken. Het hoeft niet perfect, het moet haalbaar zijn.

De img die ik heb gegenereerd met ai, ik wil op basis van de tijd waarop de gebruiker de site bezoekt een andere afbeelding laten zien. 
<img width="400" height="auto" alt="21a0b245-d710-4d6f-b633-73a94fcba8ae" src="https://github.com/user-attachments/assets/0069af8a-32f7-47de-8d56-6d3ce3995fd3" />
<img width="400" height="auto" alt="2d2b874a-5130-446d-a6b6-d98e2ba50914" src="https://github.com/user-attachments/assets/b00588dc-cb4f-44c1-8ff2-c0f049bd9f9e" />

---

### Zaterdag 9 augustus

#### Wat heb ik vandaag gedaan?
- **13:00–13:15** — Werk van klasgenoten bekeken om een realistisch beeld te krijgen van de verwachtingen
- **13:15–14:15** — Nagedacht over welke web API's ik wil gebruiken, CSS opgeschoond
- **14:15–18:00** — Carrousel versimpeld en opnieuw opgezet; eerst een nieuw ontwerp gemaakt in Figma

#### Kleine reflectie van vandaag
Ik ben trots op de beslissing om de carrousel te versimpelen. Normaal wil ik altijd doorzetten voor wat ik in mijn hoofd heb, maar dat werkt niet altijd goed, zeker niet met beperkte tijd. Het Figma-ontwerp hielp me structuur te geven zodat ik niet afdwaalde. Een bewuste keuze: liever iets werkends opleveren dan blijven hangen in een idee dat te veel tijd kost.

oude carrousel:
<img width="400" height="auto" alt="image" src="https://github.com/user-attachments/assets/83e7b693-2705-41b8-9856-1491a0a8bbdc" />

nieuw figma ontwerp:
<img width="400" height="auto" alt="image" src="https://github.com/user-attachments/assets/4051a1fd-38ed-4d66-bccd-ddde3f70ca3c" />

ontwerp voor mobile:
<img width="400" height="auto" alt="image" src="https://github.com/user-attachments/assets/5b270e20-183e-491f-a4f3-06638e24aa63" />

evolutie van de mobile carrousel:
<img width="400" height="auto" alt="image" src="https://github.com/user-attachments/assets/c6fda2af-cd3a-48c5-ad20-9002cae87423" />


---

### Woensdag 13 augustus

#### Wat heb ik vandaag gedaan?
- **Ochtend/middag** — Equalizer gebouwd met de Web Audio API, Canvas API en Picture-in-Picture API

#### Toelichting
Ik wilde een visualizer toevoegen die reageert op microfooninput en in een zwevend venster getoond wordt via de Picture-in-Picture API. Dit heb ik stap voor stap opgebouwd:

1. **HTML opgezet** — een knop om de visualizer te starten, een verborgen `<canvas>` voor de tekening en een verborgen `<video>` element.
2. **Microfooninput** — via `getUserMedia` en de Web Audio API wordt het microfoongeluid ingeladen en door een `AnalyserNode` gehaald die de frequentiedata uitleest.
3. **Canvas tekening** — de frequentiedata wordt gebruikt om balkjes te tekenen op de canvas. De stijl sluit aan bij de rest van de site: donkere achtergrond, 8bit/ pixelvibe, en kleuren van blauw naar paars naar roze op basis van frequentie.
4. **Picture-in-Picture** — de canvas-output wordt via `captureStream()` naar een `<video>` element gestuurd, waarna `requestPictureInPicture()` het zwevende venster opent.

#### Problemen
- **Canvas werkt niet direct in PiP**, de Picture-in-Picture API werkt alleen met een `<video>` element, niet met een `<canvas>`. De oplossing was om `canvas.captureStream()` te gebruiken om de canvas-output als videostream door te sturen naar een verborgen `<video>`, en dát element in PiP te zetten.
- **Browserondersteuning** — Document Picture-in-Picture is niet in alle browsers beschikbaar. Ik heb daarom gekozen voor de standaard Video PiP API, die breder ondersteund wordt.

#### Gebruikte API's
| Onderdeel | API |
|---|---|
| Microfooninput | Web Audio API (`getUserMedia` + `AudioContext`) |
| Frequentiedata uitlezen | `AnalyserNode` + `getByteFrequencyData` |
| Visualisatie tekenen | Canvas API |
| Zwevend venster | Picture-in-Picture API |

---

### Donderdag 14 augustus

#### Wat heb ik vandaag gedaan?
- **10:50–12:00** — Figma-ontwerp voor de knoppen geïmplementeerd en een terugknop toegevoegd
- **12:00–12:15** — Mergeproblemen opgelost (ik was niet ingelogd bij Discogs)
- **12:15–12:30** — Favicon gemaakt en toegevoegd
- **12:30–13:00** — Index code opgeschoond
- **13:00–13:30** — Lunch
- **13:30–14:40** — Results code opgeschoond

#### Kleine reflectie van vandaag
Lekker bezig geweest met alle kleine dingetjes en deze afgerond zodat ik verder kon. Ik heb geprobeerd niet te lang in losse onderdelen te blijven hangen. Het hielp zeker dat ik een concreet Figma-ontwerp had om naartoe te werken.

---

### Zaterdag 16 augustus

#### Wat heb ik vandaag gedaan?
- **11:50–12:30** — CSS opgeschoond: `general.css`
- **12:30–12:45** — CSS opgeschoond: `index`
- **12:45–13:10** — CSS opgeschoond: `results`
- **13:10–14:20** — Bugs gefixed: eerste/laatste record niet bereikbaar op mobiel, layout responsiever gemaakt, fallback toegevoegd voor records zonder albumhoes
- **14:20–15:30** — Lunch
- **15:30–16:00** — Verder met mobiele carrousel bug

#### Toelichting mobiele carrousel bug
De mobiele carrousel had een probleem: de laatste record was niet bereikbaar vanuit de op één na laatste record. Dit had meerdere oorzaken die ik stap voor stap heb opgelost:

**Probleem 1 — eerste en laatste record bereiken het midden niet**
Omdat alle records `scroll-snap-align: center` hadden, kon het eerste en laatste record fysiek nooit het midden van de carrousel bereiken — er is immers geen inhoud voor of na de lijst om tegenaan te scrollen. De browser had dus geen geldig snap-punt voor die records.

Eerste poging: padding blok toevoegen voor meer ruimte. Dit zag er alleen niet mooi uit omdat er veel wit ruimte was

Te veel ruimte: 
<img width="475" height="865" alt="Screenshot 2026-08-16 134149" src="https://github.com/user-attachments/assets/89a7a739-bba2-44b2-a1bc-b336c687d0ec" />

Daarna het geprogeerd op te lossen met: `scroll-snap-align: start` voor het eerste en `end` voor het laatste record, gecombineerd met `scroll-padding-block: 0`. Dit maakte de records bereikbaar, maar ze snapten terug zodra je je vinger losliet.

**Probleem 2 — terugsnappen**
De browser zag het snap-punt van het vorige gecentreerde record als dichter bij dan het `start`/`end` punt van het rand-record, en trok de scroll dus terug. Overstappen op `scroll-snap-type: y proximity` hielp iets maar na ~2 seconden snapte het alsnog terug.

**Uiteindelijke oplossing — `padding-block` als echte scrollruimte**
De definitieve fix was om echte scrollruimte toe te voegen via `padding-block` op de lijst zelf, zodat het eerste en laatste record wél fysiek gecentreerd konden worden:

```css
@media (max-width: 600px) {
    #recordList {
        padding-block: 3rem;
        scroll-snap-type: y mandatory;
        scroll-padding-block: 0;
    }

    #recordList li {
        scroll-snap-align: center;
        scroll-snap-stop: always;
    }
}