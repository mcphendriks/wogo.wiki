_**Datum: 11-03-2024 tot 16-03-2024**_

[@Projectboard taken week 4](https://github.com/users/mcphendriks/projects/17/views/4?filterQuery=week+4)

# 🎨 1.0 Ontwerpen 

## Feedback sitemap 
📅 13-03-2024
***
<img width="1166" alt="Screenshot 2024-03-18 at 20 17 10" src="https://github.com/mcphendriks/wogo/assets/106346778/f82dba40-9287-4a78-a7ec-9606a70b6cec">
Bovenstaand staat de juiste site-map. De feedback van Justus was dat het menu overbodig is voor de site-map. De feedback van Nazneen: Een mooi en overzichtelijk Site-map. Wat alleen voor mij verwarring is de calendly pagina, het lijkt of deze pagina bij how it works en bij are you a bar hoort, maar ook weer niet omdat er geen pijl ernaar wijst. 

[Oude Site-map](https://github.com/mcphendriks/wogo/wiki/WEEK-02#213--site-map)

# 🎨 2.0 Bouwen 

## 2.0 Inrichten ontwikkel omgeving
📅 13-03-2024

<img width="200" alt="Screenshot 2024-03-24 at 21 25 43" src="https://github.com/mcphendriks/wogo/assets/106346778/1b309adb-0f84-48f0-8c86-733daec89a42">

Ik kies voor de atomic design architectuur in mijn SvelteKit-project omdat het me helpt om mijn interface consistent en modulair te houden. Door componenten op te delen in atomen, moleculen, en organismen, kan ik kleine, herbruikbare stukjes code creëren die makkelijk aan te passen zijn. Dit maakt het niet alleen efficiënter voor mij als ontwikkelaar, maar ook mijn codebase wordt er georganiseerder en onderhoudbaarder van. Als ik bijvoorbeeld een knopstijl wil veranderen, hoef ik dat alleen te doen in de 'atoms' map en het heeft overal in mijn app effect waar die knop wordt gebruikt. Het past perfect bij SvelteKit’s reactiviteit en component-based structuur, waardoor ik snel en effectief rijke, interactieve webapplicaties kan ontwikkelen.



## 3.0 Navigatie bouwen 
📅 14-03-2024 tot 15-03-2024

Onderstaand geef ik uitleg over de belangrijkste onderdelen en keuzes in code van de header navigatie component. 

**Script:**

Met de isActive en subMenuActive Booleaanse variabelen controleert het script de zichtbaarheid van het hoofdmenu en submenu, die toggelen via de toggleMenu() en toggleSubMenu() functies.

Door gebruik te maken van Sveltekit syntax wordt de UI automatische bijgewerkt. In tegenstelling tot plain Javascript. Daarnaast minder code, beteren leesbaarheid en onderhoudbaarheid. 

```
let isActive = false;
function toggleMenu() {
  isActive = !isActive;
}

```

In de HTML-structuur wordt een hamburgericoon gebruikt om het menu op mobiele apparaten te openen, en een kruisicoon voor het sluiten. Links binnen <nav> tonen menu-items en een submenu dat dynamisch verschijnt gebaseerd op de actieve staat.

```
<a class="hamburger-container" on:click={toggleMenu}>
  <div class="hamburger"><span></span></div>
</a>

```

CSS-stijlen verbergen of tonen de menu-items afhankelijk van de schermgrootte met mediaqueries, en zorgen voor een soepele overgang tussen de verschillende toestanden van het menu.

```
@media only screen and (max-width: 600px) {
  .hamburger, .cross { display: block; }
}
```

De :target pseudo-klasse in CSS wordt gebruikt om het submenu zichtbaar te maken wanneer de URL een specifiek fragment bevat, zoals #menu2. Dit vereenvoudigt de navigatie door het direct tonen of verbergen van elementen op basis van de URL, zonder extra JavaScript, waardoor de code efficiënt en toegankelijk blijft.

Het zorg voor het verminderen van JavaScript, zodra JavaScript uitstaat werkt de navigatie nog steeds

```
<a href="#menu2" title="more" on:click={toggleSubMenu}>Meer</a>
<ul id="menu2" class={subMenuActive ? 'active' : 'sub-menu'}>
  <!-- Submenu items -->
</ul>
```





















