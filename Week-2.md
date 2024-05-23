# Dinsdag
## Bouwen
### Responsive design liked + sug playlist section

<img height="300" alt="Scherm­afbeelding 2024-05-23 om 16 43 32" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/cd5ad1d7-4086-4c58-9a00-928718ce9871">

<img height="300" alt="Scherm­afbeelding 2024-05-23 om 16 46 29" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/56439403-be93-4be8-a4d6-62386e7be5de">

# Woensdag
## Analyseren
### Inspiratie

<img width="743" alt="Scherm­afbeelding 2024-05-23 om 16 52 53" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/b2c4b3a0-c90c-4587-b9e0-c3d9f4050a3f">

## Ontwerpen
### Pleasurable UI

<img width="427" alt="Scherm­afbeelding 2024-05-23 om 16 48 00" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/aada4d9f-8896-4f88-adbe-968f312fb2ae">

# Donderdag
## Bouwen
### Pleasurable UI carousel

<img height="300" alt="Scherm­afbeelding 2024-05-23 om 16 38 09" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/7824b5de-6bf5-4e10-b853-e9481ca2aa15">
<img height="300" alt="Scherm­afbeelding 2024-05-23 om 16 44 01" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/cef1aa73-c10b-493d-9773-e6a0c00358ce">

#### Javascript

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