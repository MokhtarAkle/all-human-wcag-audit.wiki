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

# Handmatige tests:

## Keyboard test:
De keyboard test wordt uitgevoerd door de website volledig te proberen navigeren door alleen gebruik te maken van het toetsenbord. Op Nu.nl begin je hier met een focus op het logo waarna je door de verschillende kopjes van de header gaat.

![image](https://user-images.githubusercontent.com/45001009/197494746-42763ce3-0e8c-4acd-9c9b-0902ea5607df.png)

Hier lopen we meteen tegen een probleem aan, de focus gaat goed tot we bij het meer kopje komen. Het moment dat je hier op focust verdwijnt de outline en deze is voor de volgende 20~ tabs niet terug te vinden. Wat hier gebeurt is dat de focus door de verschillende verstopte kopjes in het meer menu gaat. Het probleem hiermee is dat de meer knop initieel niet correct gefocust wordt waardoor iemand met een beperking geen idee heeft dat er hier een menu bestaat.

![image](https://user-images.githubusercontent.com/45001009/197495540-664ad25e-5b2c-4f75-ba46-71ef950b0da6.png)

Het volgende probleem is te zien nadat je uit het verstopte menu bent gekomen, de headings worden gefocust als je hierover heen tabt. Omdat H1-6 elementen automatisch worden voorgelezen op een screenreader, is het onnodig om hier een focus op te leggen. Het enige dat dit bereikt is navigatie minder efficient maken voor mensen met een beperking die het scherm wel kunnen zien.

![image](https://user-images.githubusercontent.com/45001009/197496601-46b37d8b-6c69-4a6f-9e31-c3bb866f1f8d.png)

De focus gaat bij de rest van de pagina correct door de verschillende elementen heen maar hier ontstaat weer een probleem. De focus gaat namelijk rechtstreeks naar beneden door de pagina heen waarna het terugspringt naar de bovenkant van de pagina om de informatie aan de zijkant te weergeven. Alle nieuwe informatie staat ook in deze zijkant beschreven terwijl dit eigenlijk het laatste deel van de pagina is waar focus wordt gelegd.

Focus start:
![image](https://user-images.githubusercontent.com/45001009/197497803-6aa7d523-526c-45be-b580-4ba6a7b9f20d.png)

Focus vervolg:
![image](https://user-images.githubusercontent.com/45001009/197497702-d640b9f0-b462-48a4-9a3e-1999d3ce947d.png)

Na deze focus verspringt de pagina weer naar beneden, namelijk naar de footer. Dit is het einde van de navigatie van de pagina en na deze te doorlopen begin je weer bovenaan.

## Screenreader test:

De Screenreader test verliep redelijk goed buiten de al genoemde punten van de keyboard test. Hier was het grootste probleem vooral het verstopte menu maar dit werd best slim opgelost door de screen reader. Ook al is de focus niet te weergeven in het menu, las de screenreader dit voor als: list with x children, list item x en list item intern x. Dit zorgde ervoor dat met alleen geluid de opzet van het menu duidelijk werd en navigatie mogelijk was. Het was vooral duidelijk dat bepaalde images geen goede alt tag hadden aangezien deze werden voorgelezen als een volledige link in plaats van een duidelijke titel. Verder was het wel goed hoe alle content op de pagina te weergeven was met de screen reader in een duidelijke volgorde buiten de bovengenoemde problemen.

## Interactive elements test:

Omdat Nu.nl een voorpagina van een nieuws site is, is de meeste content op deze pagina een link. Dit wordt duidelijk weergeven op desktop met een underline voor de tekst als je hier overheen hovert. Dit wordt bij foto's aangepakt door de cursor te veranderen om aan te geven dat het een klikbaar element is. Hier bestaan wel wat uitzonderingen voor, vooral de footer waar er wel gebruik gemaakt wordt van tekst links maar deze krijgen geen outline als je hier overheen hovert. Dit neemt ook plaats bij de inloggen knop waar wederom gebruik wordt gemaakt van een tekst link maar er geen outline is bij een hover. Helaas is er op bijv. mobiel geen duidelijke manier om links te onderscheiden. Dit is over het algemeen geen probleem omdat er een bepaalde verwachting bestaat als je een nieuws site bezoekt. 

## Headings en landmarks test:

De headings op de pagina zijn goed gebruikt in een logische volgorde. Er is hier 1 uitzondering op en deze is hierboven beschreven bij de lighthouse test. De HTML is verder opgebouwt uit een rotzooi van divs in elkaar met geen duidelijke landmarks om door de pagina te springen. Er is schaars gebruik gemaakt van de aria-roles om functies een label te geven. Dit is bijvoorbeeld wel gebruikt bij de dark mode knop maar niet bij de zoek functie. Dit kan zijn omdat deze role in de js is beschreven of in 1 van de verschillende div's maar dit was niet duidelijk terug te vinden.

Goed voorbeeld:
![image](https://user-images.githubusercontent.com/45001009/197506481-b05ff286-7d5b-42fe-96ec-683f20c34769.png)

Slecht voorbeeld:
![image](https://user-images.githubusercontent.com/45001009/197506555-2334c17d-1708-44a0-bcbc-47f2e688a8f6.png)
