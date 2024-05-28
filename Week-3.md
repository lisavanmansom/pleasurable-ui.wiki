# Maandag 28 mei
## 
### Standup

We zijn vandaag begonnen met een standup. Daarin hebben we ons werk laten zien en besproken wat we gaan doen deze komende dagen. Bij de 'own-playlist' section hadden we besproken dat de header-styling aangepast moet worden om het meer pleasurable te maken.

## Bouwen
### Pleasurable UI

De 'own-playlist' header had ik de styling veranderd naar neon-styling ook heb ik om het meer pleasurable te maken bij de bedienknoppen een hover/click interactie toegevoegd. De achtergrond wordt donkerder als je clickt/hovered, hierdoor is het voor de gebruiker duidelijk dat ze gebruik maken van de hover.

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

