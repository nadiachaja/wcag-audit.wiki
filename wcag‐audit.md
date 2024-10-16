# WCAG audit

Voor deze sprint gaan we bezig met toegankelijkheid. We kijken of een website toegankelijk is voor alle mensen. Ik heb gekozen voor de Prinsenstichting waar mijn moeder werkt.

https://www.prinsenstichting.nl/#   

<img width="540" alt="Schermafbeelding 2024-10-14 om 17 56 23" src="https://github.com/user-attachments/assets/5b441d14-c66d-43e5-9db0-e3b48bca3903">

<img width="446" alt="Schermafbeelding 2024-10-14 om 18 07 44" src="https://github.com/user-attachments/assets/3e1b7628-850b-4da7-80cc-340d68b2650a">


## Lighthouse


### Goede uitkomsten
***[aria-*]-kenmerken komen overeen met hun rol**

Aria kenmerken staan goed ze komen overeen met wat ze moeten doen 

* **[aria-hidden="true"] is niet aanwezig in het document `<body>`**

Aria-hidden="true" staat niet in de body. Dit is goed, omdat als die wel in de body stond alles wat in de body staat niet meer toegankelijk is voor de screen readers. 

* **[role]s hebben alle vereiste [aria-*]-attributen**

De roles hebben verschillende aria-attributen die voor de screen readers dan weer beter te begrijpen is.

* **[aria-*]-kenmerken hebben geldige waarden**

Aria-kenmerken die zijn gebruikt hebben geldige waarden 

* **[aria-*]-kenmerken zijn geldig en niet verkeerd gespeld**

Aria-kenmerken die zijn gebruikt zijn goedgekeurd en zijn goed geschreven

* **Buttons hebben een toegankelijke naam**

De buttons die gebruikt zijn hebben een goede naam die begrijpelijk is voor iedereen 

* **Afbeeldingselementen hebben [alt]-attributen** 

De afbeeldingen die erin staat hebben een naam die gelezen wordt door de screen reader

* **[user-scalable="no"] wordt niet gebruikt in het `<meta name="viewport">`element en het [maximum-scale] attribuut is niet kleiner dan 5**

Dat de user-scalable="no" niet in de `<meta name="viewport">` staat is zo kunnen mensen wel nog inzoomen en dat ze tot 5x kunnen inzoomen

* **[accesskey]-waarden zijn uniek**

Dit is belangrijk dat de waarde uniek zijn zo horen mensen die een screen reader gebruiken niet dezelfde waarde en wordt het sneller uit elkaar gehaald. Do komt er minder verwarring

* **ARIA-attributen worden gebruikt zoals gespecificeerd voor de rol van het element**

Dat de attributen een goede naam hebben die verwijst naar wat het attribuut doet. Dit zorgt ervoor dat mensen die een screenreader gebruiken beter begrijpen wat het attribuut doet

* **aria-hidden="true"] elementen bevatten geen focusbare afstammelingen**

Dat de elementen geen zichtbare afstammelingen hebben in de code

* **Elementen gebruiken alleen toegestane ARIA-attributen**

De gebruikte elementen hebben toegestane aria-attributen 

* **[rol]-waarden zijn geldig**

De rol-waarde zijn goedgekeurd 

* **Achtergrond- en voorgrondkleuren hebben een voldoende contrastverhouding**

De kleuren die worden gebruikt zijn wisselend genoeg om duidelijk alles goed te kunnen zien

* **Document heeft een `<title>`-element**

Het document heeft een titel

* **`<html>`-element heeft een [lang]-attribuut**

De html heeft een taal die bedoeld is voor screen readers

* **`<html>`-element heeft een geldige waarde voor zijn [lang]-attribuut**

De taal die erin staat is goed

* **Formulier elementen hebben bijbehorende labels**

Het geeft een naam aan de formulieren die in het document staan. 

* **Links zijn te onderscheiden zonder afhankelijk te zijn van kleur**

De links die erin staan zijn te onderscheiden zonder dat de linkjes afhankelijk zijn van een kleur. De linkjes zijn op een andere manier te onderscheiden 

* **Lijsten bevatten alleen `<li>`-elementen en scriptondersteunende elementen `<script>` en `<template>`**

De lijsten die er zijn hebben alleen `<li>`, `<script>` en `<template>` elementen

* **Lijstitems (`<li>`) bevinden zich in de bovenliggende elementen `<ul>`, `<ol>` of `<menu>`**

De `<li>` zit in de `<ul>`, `<ol>` of `<menu>`. Dit zorgt voor een goede structuur en maakt het makkelijk om te navigeren

* **Geselecteerde elementen hebben bijbehorende labelelementen**

De verschillende elementen hebben ieder een eigen label (naam). Zo is het overzichtelijker en is het duidelijke voor mensen met een screen reader 

* **Gebruikt ARIA-rollen alleen op compatibele elementen**

De ARIA-rollen moeten alleen worden gebruikt voor compatibele elementen 

* **Verouderde ARIA-rollen zijn niet gebruikt**

De van verouderde ARIA-rollen zijn gebruikt 

* **Afbeeldingselementen hebben geen [alt]-attributen die redundante tekst zijn**

de alt-attribuut voor afbeeldingen worden niet gebruikt om tekst te herhalen die al ergens anders erop staan 


### Problemen
* **Links do not have a discernible name**

<img width="396" alt="Schermafbeelding 2024-10-15 om 08 57 11" src="https://github.com/user-attachments/assets/92a77741-5ac2-411a-9be8-51bb8bc892cc">

Het probleem is dat de links geen herkenbare naam hebben. 

Om dit probleem op te lossen moeten de linkjes een goede en duidelijke naam krijgen. Het beste is dan nog om een naam te geven waar het linkje naar verwijst.



* **Touch targets do not have sufficient size or spacing**

<img width="391" alt="Schermafbeelding 2024-10-15 om 08 57 38" src="https://github.com/user-attachments/assets/9e5def27-cfd4-4151-ac91-592bab87b38d">

Het probleem is dat de touch targets niet genoeg ruimte krijgen of de afstand klopt niet 

Om dit probleem op te lossen moet de afstand tussen de buttons groter worden zodat ze meer ruimte krijgen.



* **Heading elements are not in a sequentially-descending order**

<img width="347" alt="Schermafbeelding 2024-10-15 om 08 57 53" src="https://github.com/user-attachments/assets/664fc88a-e9e2-4986-99d6-4a927a11b541">

Het probleem is dat er niet de goede volgorde voor de elementen is gebruikt 

Om dit probleem op te lossen moeten de elementen die niet goed staan op de goede volgorde zetten.

 
## Handmatig

### Keyboard



### Screenreader 
 


### Heading, Landmarks & Interactive elementen

**Heading**

Ik zie voor de `<h2>`dat er classes staan die heten h1, h3. de h4 staat wel los. 

<img width="271" alt="Schermafbeelding 2024-10-15 om 22 16 36" src="https://github.com/user-attachments/assets/85344042-b0fe-46d7-983c-4ffceca008ff">

Er is een h1 en die lijkt los te staan in de main

<img width="348" alt="Schermafbeelding 2024-10-15 om 22 20 27" src="https://github.com/user-attachments/assets/47075679-9577-4b00-be0a-6e5d4d71199c">


**Landmarks**

De website heeft een `<head>`, `<body>` en `<footer>`. 
Ik zie vooral divs met daarin een class. Daarbij is elke element behalve de `<p>` zit een class bij. 

<img width="460" alt="Schermafbeelding 2024-10-15 om 22 25 02" src="https://github.com/user-attachments/assets/55a90c1c-c0bf-41b4-a8e1-edbb58423721">


**Interactief**
Ik zie dat sommige elementen een titel hebben gekregen, maar ik zie ook dat niet alles is beschreven. 
Als je de muis gebruikt zie je de linkjes duidelijk door een hover of dat er een streep eronder komt.


<img width="469" alt="Schermafbeelding 2024-10-15 om 22 49 22" src="https://github.com/user-attachments/assets/29b2ef8a-c85d-421d-b318-bbc793d7b12d">


<img width="387" alt="Schermafbeelding 2024-10-15 om 22 50 46" src="https://github.com/user-attachments/assets/3217de97-c680-4f2b-abd2-9600a3ae201c">


