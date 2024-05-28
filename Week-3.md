# Maandag 28 mei
## 
### Standup

We zijn vandaag begonnen met een standup. Daarin hebben we ons werk laten zien en besproken wat we gaan doen deze komende dagen. Bij de 'own-playlist' section hadden we besproken dat de header-styling aangepast moet worden om het meer pleasurable te maken.

## Bouwen
### Pleasurable UI

De 'own-playlist' header had ik de styling veranderd naar neon-styling ook heb ik om het meer pleasurable te maken bij de bedienknoppen een hover/click interactie toegevoegd. De achtergrond wordt donkerder als je clickt/hovered, hierdoor is het voor de gebruiker duidelijk dat ze gebruik maken van de hover.

Ik heb het carousel gebouwd via de principes van [hierachy of users delight](https://www.nngroup.com/articles/theory-user-delight/#toc-hierarchy-of-user-needs-1), ik ben begonnen door het eerst functioneel te maken, dit heb ik gedaan door in de eerste laag en 2e laag (html) de buttons op hidden te zetten in html en het reliable te maken. Ik heb het usable gemaakt door de buttons, hierdoor kan je het bedienen door op de buttons te klikken. Om het pleasurable te maken heb ik scrollbehavior op smooth gezet en heb ik de buttons een hover gegeven zodat het duidelijk is voor de gebruiker dat ze de buttons gebruiken.

<img height="300" alt="Scherm­afbeelding 2024-05-28 om 13 17 57" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/77e0a0c2-9bc0-4753-afc8-d1a736de9be1">
<img height="300" alt="Scherm­afbeelding 2024-05-28 om 13 18 22" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/cc9ae47b-258b-4a72-bb05-8dce25844fdf">


#### Javascript
```
prevBTN.addEventListener('mousedown', () => {
  prevBTN.classList.add('button-background');
});

prevBTN.addEventListener('mouseup', () => {
    setTimeout(() => {
      prevBTN.classList.remove('active');
    }, delay);
});

prevBTN.addEventListener('mouseleave', () => {
    // This ensures the class is removed if the mouse leaves the button while it's pressed
    setTimeout(() => {
      prevBTN.classList.remove('button-background');
    }, delay);
});

// hover & click event button
nextBTN.addEventListener('mousedown', () => {
  nextBTN.classList.add('button-background');
});

nextBTN.addEventListener('mouseup', () => {
    setTimeout(() => {
      nextBTN.classList.remove('active');
    }, delay);
});

nextBTN.addEventListener('mouseleave', () => {
    // This ensures the class is removed if the mouse leaves the button while it's pressed
    setTimeout(() => {
      nextBTN.classList.remove('button-background');
    }, delay);
});
```

# Dinsdag 29 mei
## Integreren
### live-link

Op woensdag heb ik een aantal kleine aanpassingen gemaakt aan het carousel en heb ik de main-branch live-gezet.

[Live-link](https://pleasurable-ui-1.onrender.com/)

## Analyseren
### Readme

https://github.com/lisavanmansom/pleasurable-ui/blob/main/README.md

# Woensdag 30 mei
## Integreren
### Mergen

