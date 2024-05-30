# Dinsdag
## Bouwen
### Responsive design liked + sug playlist section

Ik ben begonnen met het de pagina responsive te maken, met name de liked + sub playlist section vanwege dat die helemaal niet responsive was.

<img height="300" alt="Scherm­afbeelding 2024-05-23 om 16 43 32" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/cd5ad1d7-4086-4c58-9a00-928718ce9871">

<img height="300" alt="Scherm­afbeelding 2024-05-23 om 16 46 29" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/56439403-be93-4be8-a4d6-62386e7be5de">

# Woensdag
## Analyseren
### Inspiratie

Voor de progressive enhancement-taak had ik besloten om een carousel in de site te redesignen, ik was begonnen met inspiratie op te doen van het design.

<img width="743" alt="Scherm­afbeelding 2024-05-23 om 16 52 53" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/b2c4b3a0-c90c-4587-b9e0-c3d9f4050a3f">

## Ontwerpen
### Pleasurable UI

Vanuit de inspiratie die ik had opgedaan heb ik dat toegepast in mijn ontwerp. Vanuit daar heb ik een breakdownschets gemaakt. In mijn ontwerp heb ik rekening gehouden met de [hierachy of user delight](https://www.nngroup.com/articles/theory-user-delight/#toc-hierarchy-of-user-needs-1) door met de lagen van PE te werken en pleasurable interacties toe te voegen.

<img width="427" alt="Scherm­afbeelding 2024-05-23 om 16 48 00" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/aada4d9f-8896-4f88-adbe-968f312fb2ae">

# Donderdag
## Bouwen
### Pleasurable UI carousel

Het carousel is scrollbaar, maar je kan ook buttons gebruiken om het te bedienen. Als de JS uitstaat hebben de buttons geen werking. Om die reden heb ik gekozen als de JS uitstaat dat de buttons niet zichtbaar zijn.

<img height="300" alt="Scherm­afbeelding 2024-05-23 om 16 38 09" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/7824b5de-6bf5-4e10-b853-e9481ca2aa15">
<img height="300" alt="Scherm­afbeelding 2024-05-23 om 16 44 01" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/cef1aa73-c10b-493d-9773-e6a0c00358ce">

#### Javascript uit

Als de JS uitstaat dan zijn de buttons weg. Omdat het zonder JS niet heel duidelijk is dat het een carousel is was ik nog van plan om het duidelijker te maken als de JS uitstaat.

<img width="850" alt="Scherm­afbeelding 2024-05-24 om 09 52 49" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/58040179-3535-4ebe-b480-72ceca21e84a">

#### Javascript

Om de buttons werkend te maken en het een pleasurable te maken heb ik client-side JS toegevoegd, door dit toe te voegen heb kan je het carousel bedienen met de buttons.

```
// Carousel own playlist
// Buttons click scrollevent in carousel
prevBTN.addEventListener('click', function () {
  carousel.scrollBy({
    left: -carousel.offsetWidth,
    behavior: 'smooth'
  })
});

nextBTN.addEventListener('click', function () {
  carousel.scrollBy({
    left: carousel.offsetWidth,
    behavior: 'smooth'
  })
});
```
# Vrijdag
## Integreren
### Pull request + mergen

Op vrijdag hebben we een pull request gemerged, we hebben de ['own-playlist section'](https://github.com/lisavanmansom/pleasurable-ui/pull/10) gemerged.

<img width="750" alt="Scherm­afbeelding 2024-05-24 om 11 05 08" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/a1779952-1e85-4889-ad9e-f15f64783a45">
