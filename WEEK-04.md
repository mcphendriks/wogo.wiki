_**Datum: 11-03-2024 tot 16-03-2024**_

[@Projectboard taken week 4](https://github.com/users/mcphendriks/projects/17/views/4?filterQuery=week+4)

# 🎨 1.0 Ontwerpen 

## Feedback sitemap 
📅 13-03-2024
***
<img width="1166" alt="Screenshot 2024-03-18 at 20 17 10" src="https://github.com/mcphendriks/wogo/assets/106346778/f82dba40-9287-4a78-a7ec-9606a70b6cec">


**De feedback van Justus was dat het menu overbodig is voor de site-map. **
**De feedback van Nazneen: Een mooi en overzichtelijk Site-map. Wat alleen voor mij verwarring is de calendly pagina, het lijkt of deze pagina bij how it works en bij are you a bar hoort, maar ook weer niet omdat er geen pijl ernaar wijst. **

[Oude Site-map](https://github.com/mcphendriks/wogo/wiki/WEEK-02#213--site-map)

<img width="1116" alt="Screenshot 2024-03-24 at 20 51 14" src="https://github.com/mcphendriks/wogo/assets/106346778/d38b256c-263b-4855-9653-d42ebf15c2a0">


**Aanpassing op basis van feedback:**

* Overwogen om "Are you a bar" als sub menu te gebruiken van "Work with us", zodat het voldoende onderscheidend is. Want beide zijn een soort contact formulier voor samenwerkingen.


* De knop "book a walk" leek direct naar een betaalpagina te leiden. Ik heb een detail pagina toegevoegd , zodat gebruikers alle informatie kunnen vinden die ze nodig hebben.

*  Meertaligheid aangepast. Het leek een mix te zijn van Engelse en Nederlandse termen ('HOME PEGE' zou waarschijnlijk 'HOME PAGE' moeten zijn, en 'DETAIL PAGE' heeft misschien een Nederlandse variant nodig). Zorg voor consistentie in taalgebruik.

TODO: 
* Bruikbaarheid: Test of de gebruikersintakeformulieren intuïtief en gebruiksvriendelijk zijn. Zorg ook dat het verschil tussen 'BOOK A WALK' en 'BOOK A WALK At a time' duidelijk is voor de gebruiker.

# 🎨 2.0 Bouwen 


## 2.0 Inrichten ontwikkel omgeving
📅 13-03-2024

<img width="200" alt="Screenshot 2024-03-24 at 21 25 43" src="https://github.com/mcphendriks/wogo/assets/106346778/2aa5ccbe-b5f2-400f-a654-bbe74db26e59">

Ik kies voor de atomic design architectuur in mijn SvelteKit-project omdat het me helpt om mijn interface consistent en modulair te houden. Door componenten op te delen in atomen, moleculen, en organismen, kan ik kleine, herbruikbare stukjes code creëren die makkelijk aan te passen zijn. Dit maakt het niet alleen efficiënter voor mij als ontwikkelaar, maar ook mijn codebase wordt er georganiseerder en onderhoudbaarder van. Als ik bijvoorbeeld een knopstijl wil veranderen, hoef ik dat alleen te doen in de 'atoms' map en het heeft overal in mijn app effect waar die knop wordt gebruikt. Het past perfect bij SvelteKit’s reactiviteit en component-based structuur, waardoor ik snel en effectief rijke, interactieve webapplicaties kan ontwikkelen.


## 3.0 Navigatie bouwen 
📅 14-03-2024 tot 15-03-2024

Hier is een uitleg van de belangrijkste onderdelen en keuzes in de code:

Deze code zorgt ervoor dat het navigatiemenu responsief en toegankelijk isvoor een webapplicatie. Met de isActive en subMenuActive Booleaanse(false) variabelen controleert het script de zichtbaarheid van het hoofdmenu en submenu, die toggelen via de toggleMenu() en toggleSubMenu() functies.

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

In deze code maakt ik gebruik van de :target CSS pseudo-klasse, die helpt bij het beheren van het submenu zonder extra JavaScript te schrijven. De :target pseudo-klasse selecteert een element dat overeenkomt met de identificatie (ID) in de URL. Wanneer een gebruiker bijvoorbeeld op een link klikt die verwijst naar #menu2, wordt het element met id="menu2" het doel (target) element.

```
<a href="#menu2" title="more" on:click={toggleSubMenu}>Meer</a>
<ul id="menu2" class={subMenuActive ? 'active' : 'sub-menu'}>
  <!-- Submenu items -->
</ul>


.sub-menu:target {
  display: block;
}

```

