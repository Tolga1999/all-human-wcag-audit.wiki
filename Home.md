# WCAG-Audit

## 1. Lighthouse audit
De toegankelijkheids test is gedaan op de Nederlandse website [nos.nl](https://nos.nl/).

### 1.1 Score
Nos.nl heeft een score van 98% gekregen wat heel goed is, er was alleen 1 probleem dat ging over contrast en er moeten nog een aantal handmatige tests gedaan worden.

<img src="https://user-images.githubusercontent.com/112855878/197507174-d687f1b8-91ac-4382-b5be-d43be1d8ee67.png" width="60%">
<img src="https://user-images.githubusercontent.com/112855878/198249761-8090ecad-71e2-4404-921b-54f9160a31a2.png" width="60%">


### 1.2 Lighthouse rapport
Volgens Lighthouse is [nos.nl](https://nos.nl/) geslaagd voor de volgende audits:

<img src="https://user-images.githubusercontent.com/112855878/197511193-8b25607d-687b-459a-8e98-1a6001ab9151.png" width="80%">
<img src="https://user-images.githubusercontent.com/112855878/197511251-2f1daacf-04cc-4bad-ae3e-ea35c420f563.png" width="80%">

Hieronder verdere uitleg van een aantal audits:
* Benaming van knoppen zijn duidelijk, dit wilt zeggen class namen.
* Foto's hebben een `alt = "beschrijving foto"` attribuut wat belangrijk is voor screen readers en als back up wanneer de foto niet bereikbaar is voor de website
* Pagina heeft een `<titel>` element, dit is semantisch gecodeerd (goed voor screenreaders).
* Links hebben toegankelijke namen, namen zijn leesbaar voor screenreaders en links kunnen programmatische focus krijgen.

### 1.3 Problemen
Er was volgens Lighthouse alleen 1 probleem gevonden:
"Achtergrond- en voorgrondkleuren hebben geen voldoende contrastverhouding."

je zou dit probleem kunnen oplossen door een fellere kleur te gebruiken voor de font, ipv `color: rgb(136, 136, 136);` kan je `color: rgb(230, 30, 20);` gebruiken (rood).

<img src="https://user-images.githubusercontent.com/112855878/197510932-642499d0-3c42-40b4-8b07-b43c79d5d39f.png" width="60%">
<img src="https://user-images.githubusercontent.com/112855878/197505160-1cf4d441-bd85-47f6-adb5-dd82fdbfe30a.png" width="60%">

## 2. Handmatige test
### 2.1 Checks die je zelf zou kunnen doen
Uit de "handmatige tests" heb ik een aantal zelf uitgevoerd zoals:

* "The page has a logical order"
* "Interactive controls and keyboard focusable"
* "User focus is not accidentally trapped in a region"
* "The page has a logical order"

<img src="https://user-images.githubusercontent.com/112855878/197985782-020b06d8-f150-4910-9fbe-85ae7388c17d.png" width="100%">

### 2.2 Keyboard test
Voor alle links en buttons heeft nos.nl een focus indicator `outline: kleur solid px`.

<img src="https://user-images.githubusercontent.com/112855878/198234052-466627b7-017f-4b18-8131-de8d81bf316b.png" width="50%">

_Nos.nl heeft heel leuk extra buttons om bijvoorbeeld direct te gaan naar het menu, inhoud of om carrousels te skippen._

<img src="https://user-images.githubusercontent.com/112855878/198234320-1e82a8b6-a187-4a8f-8a7d-193289bee289.png" width="30%">
<img src="https://user-images.githubusercontent.com/112855878/198234411-870362a5-69c9-4116-8457-87c42431cb38.png" width="31%">
<img src="https://user-images.githubusercontent.com/112855878/198234542-40c43898-2f58-46bc-ae2b-1280cbd9e78e.png" width="30%">

Samenvatting:
Je kan op een juiste manier door nos.nl tabben, je loopt nergens vast en je hebt shortcuts zoals hiervoor aangegeven. Verder zijn er geen offscreen content aanwezig dat de flow zou kunnen verbreken.

Problemen:
_Je kan klikken door de carrousel heen maar niet specifiek een filmpje selecteren met tab (dit probleem is alleen te vinden bij "Kijken"_

<img src="https://user-images.githubusercontent.com/112855878/197990758-d0c9ea23-172b-48d1-99b6-77fdbd00ab2e.png" width="75%">

### 2.3 Screenreader en interactive elements test
Nos.nl heeft custom controls en elementen interactief gemaakt voor screen readers (zoals buttons en links), verder kan je op een juiste manier door de pagina navigeren.

Problemen:
Images hebben geen alt tekst (dit kan komen omdat de foto's misschien als presentatie worden getoond maar dan zou je op zijn minst een lege alt moeten toevoegen `alt=""`), items zoals tijd van videos worden niet op een juiste manier gesproken en voor mijn gevoel duurt het lang voordat je door de hele pagina kan navigeren.

### 2.4 Headings and landmarks test
Nos.nl heeft op een juiste manier gebruik gemaakt van H1-H6, je hoort de screenreaders niet zeggen op welke heading je zit (wat ikzelf wel handig vindt). Tot slot maakt nos.nl goed gebruik van `<header>`, `<main>`, `<footer>`, `<section>` en zelfs `<figure>` (foto met tekst). Nos.nl maakt goed gebruik van semantisch HTML.

## 3. Conclusie
Nos.nl heeft een hoge score gekregen van Lighthouse maar dat wilt niet zeggen dat de website perfect is, er zijn een aantal handmatige tests die tonen dat de website zelfs nog meer accessible gemaakt kan worden. Verder heeft nos.nl goed gebruik gemaakt van semantisch HTML, dit is te zien in de source code maar ook wanneer je het test met een screenreader. Je kan Nos.nl gemakkelijk navigeren met alleen de "tab" toets, je loopt nergens vast en je kan zelfs shortcuts nemen.
