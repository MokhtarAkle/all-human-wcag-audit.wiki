# Lighthouse score: 
![image](https://user-images.githubusercontent.com/45001009/197490151-74a2ff7e-ad27-46c7-8da7-ba0fb9146ea6.png)

# Problemen: 
![image](https://user-images.githubusercontent.com/45001009/197490215-cc4feb20-c297-4dd7-aea3-3a295d2d6d53.png)

# Goede punten:
![image](https://user-images.githubusercontent.com/45001009/197483888-d2b483e0-ad81-4d05-a235-58d352d5e483.png)
![image](https://user-images.githubusercontent.com/45001009/197483947-9843d9c6-ee64-4c18-bb24-4f437c024e74.png)

# Uitleg:

## Goede punten:

### ARIA
Veel van de geteste informatie gaat over het gebruik van ARIA en bepaalde regels en syntax die gevolgt moeten worden. ARIA is een manier om web content meer toegankelijk te maken voor mensen met een beperking. Dit werkt door in de HTML en/of JS, verschillende labels toe te wijzen aan elementen die geen bestaande indicator hebben voor mensen met een beperking.

### `<img>` gebruik:
Als er gebruik gemaakt wordt van een img tag om een foto toe te voegen, is het nodig om een `alt=""` attribuut toe te voegen om mensen met een beperking een manier te geven om de foto in tekstvorm te lezen.

### Informatie in HTML head:
Het HTML <head> element heeft informatie over globale instellingen voor de HTML zoals de titel en taal. Voor accessibility is het vooral belangrijk om zoem toe te staan op de pagina door geen gebruik te maken van `[user-scalable="no"]` in de `<meta name="viewport">` en door te zorgen dat `[maximum-scale]` niet lager dan 5 staat. Verder is het belangrijk om een titel toe te wijzen met `<title>` en een standaard taal met `<lang>`.

### Lijst gebruik:
Als je gebruik gemaakt van een een lijst (unordered of ordered) moeten de directe children van dit element altijd `<li>` elementen zijn. De uitzondering hiervoor zijn `<script>` en `<template>` elementen.

## Problemen:

### Names and labels:
Zoals hierboven uitgelegd is het nodig om gebruik te maken van een `alt=""` attribuut in combinatie met een `<img>` tag om een foto in tekstsvorm te beschrijven. Iframes volgen een soortgelijk verhaal maar deze maken gebruik van een `title=""` attribuut in de `<iframe>` tag om een titel mee te geven. Hiermee kunnen mensen met een beperking in tekstvorm de inhoud van de iframe begrijpen.

### Contrast:
Er is een bepaald contrast ratio nodig om kleuren goed te weergeven voor iedereen die gebruik maakt van de website. Om dit te checken kan je gebruik maken van een contrast checker zoals: https://webaim.org/resources/contrastchecker/ of https://contrastchecker.com/. Deze websites en extensies maken gebruik van de WCAG guidelines om de ratio te checken en indien deze niet voldoet, hier informatie over geeft. Ik zou dit oplossen door een andere kleur toe te wijzen aan de elementen die niet aan de standaard voldoen.

### Navigation:
Het is de bedoeling dat je met h1-h6 makkelijker structuur kan geven aan een pagina door deze in volgorde te gebruiken. Als dit niet gebeurt dan kan dit problemen opleveren als er gebruik wordt gemaakt van toetsbord navigatie of andere ondersteunde navigatie. In dit geval zou ik dit oplossen door het verkeerd geplaatste h6 element te vervangen met het h element dat in de structuur van de pagina past.
