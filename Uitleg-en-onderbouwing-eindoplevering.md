## Over het project

### Concept
Een webiste waarmee je op basis van je favoriete genres en een gewenst aantal platen een gepersonaliseerde playlist krijgt uit mijn Discogs-platencollectie. De site haalt records op uit de Discogs API, filtert ze op de gekozen genres en toont een willekeurige selectie in een interactieve carrousel.

---

### Hoe het werkt

**Startpagina (`index`)**
De gebruiker kiest op de startpagina een of meerdere genres en een aantal records.

**Resultatenpagina (`results`)**
Na het invullen van de keuzes worden de records opgehaald uit de Discogs API. De collectie wordt gefilterd op de gekozen genres en er wordt een willekeurige selectie gemaakt. Deze records worden getoond in een carrousel.

**De carrousel**
De carrousel toont meerdere records tegelijk. Het record dat centraal staat is actief: de albumhoes wordt kleiner en er verschijnt informatie zoals titel, artiest, jaar en genres.

**De equalizer**
Via een knop kan de gebruiker een equalizer openen. De equalizer luistert via de microfoon naar het omgevingsgeluid en visualiseert de frequenties als balkjes in een zwevend venster via de Picture-in-Picture API. Het venster blijft zichtbaar terwijl je door de carrousel scrollt. Ik heb dit met de microfoon gedaan omdat als je platen luistert je dit via je platenspeler doet

---

### Gebruikte technologieën

| Onderdeel | Technologie |
|---|---|
| Framework | Astro (server-side rendering) |
| Content API | Discogs API |
| Web API 1 | Web Audio API (equalizer data) |
| Web API 2 | Canvas API (equalizer visuals) |
| Web API 3 | Picture-in-Picture API (zwevend equalizer venster)

---

### Randvoorwaarden

**Gebouwd in Astro**
De applicatie is volledig gebouwd in Astro. De pagina's worden server-side gerenderd. De Discogs API wordt server-side aangeroepen zodat de API-sleutel niet zichtbaar is in de browser.

**Minimaal een overzichts- en detailpagina**
- De **startpagina** (`index`) is de startpagina waar de gebruiker zijn keuzes maakt.
- De **resultatenpagina** (`results`) is de overzichtspagina waar de geselecteerde records worden getoond met alle bijbehorende informatie.
- Wanneer een record **actief** is in de carousel worden de details van dat record laten zien. 

**Minimaal één content API**
De **Discogs API** levert alle recorddata: albumhoezen, titels, artiesten, jaren en genres.

**Minimaal twee Web API's**
1. **Web Audio API** — microfooninput wordt uitgelezen via `getUserMedia` en verwerkt door een `AnalyserNode` die frequentiedata genereert.
2. **Canvas API** — de frequentiedata wordt gebruikt om de equalizer te tekenen op een `<canvas>` element.
3. **Picture-in-Picture API** — de canvas-output wordt via `captureStream()` als videostream naar een verborgen `<video>` gestuurd en in een zwevend PiP-venster getoond.