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
