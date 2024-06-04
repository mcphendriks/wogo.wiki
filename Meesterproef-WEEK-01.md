🕛 **15-04-2024 t/m 19-04-2024**

## Taken per dag 

| Dag  | Taken |
| ------------- | ------------- |
| MAANDAG 15/04|  - Sprintplanning uitleg, Sanne & Trisjan uitleg gegeven over het project, gedeeld in teams, Figma en Projectboard doorgenomen, teamcanvas samen gesteld, Code Conventie afspraken vastgesteld en team afspraken gemaakt |
| DINSDAG 16/04  | Project planning met Trisjan, Gekeken wat er per taak nodig is.|
| WOENSDAG 17/04  |  Persoonlijk Project |
| DONDERDAG 18/04  |  Persoonlijk Project |
| VRIJDAG 19/04  |  Team overleg |

# Analysefase 

## Introductie project WOGO

Op de dag van Maandag 15 April hebben we een start gemaakt aan het project van de opdrachtgever Wogo. Michelle is hier al voorheen mee bezig geweest. Michelle heeft de nieuwkomers (Sanne & Trisjan) een kleine briefing gegeven over het bedrijf Wogo. Zij gaf ons een rondleiding in de repository en liet ons haar code zien die ze tot nu geschreven had. Michelle gaf ons daarna een rondleiding in het projectboard en liet alle taken zien. Sanne kwam al snel met een aanbeveling om 2 taken te combineren naar 1 taak omdat ze overeen komen en nog steeds klein genoeg zijn als ze samen 1 taak worden.

## Code Conventie Afspraken 
📅 15-04-2024 

**1. Project Structuur**

1.1. Bestandsindeling
Volg de principes van atomic design om componenten te structureren:

* Atoms: Kleinste herbruikbare componenten (bijv. Button, Icon).
* Molecules: Combinaties van atoms die samen een functie vervullen (bijv. SearchBar).
* Organisms: Combinaties van molecules die samen een sectie van een interface vormen (bijv. Header).
* Templates: Herbruikbare pagina layouts (bijv. MainLayout).
* Pages: Unieke pagina's die templates en organisms samenbrengen (bijv. Home).

```
src/
├── components/
│   ├── atoms/
│   ├── molecules/
│   ├── organisms/
│   ├── templates/
│   ├── pages/
├── graphql/
│   ├── queries/
│   ├── mutations/
├── lib/
├── routes/
├── styles/
```

**2. Naamgevingsconventies**

2.1. Algemeen
* Gebruik Engelse benamingen voor alle code elementen.
* Bestandsnamen voor CSS: Kebab-case (bijv. navigation-list).
* Bestandsnamen voor Svelte componenten: PascalCase (bijv. UserProfile.svelte).
* JavaScript/TypeScript variabelen en functies: camelCase (bijv. getUserData).


**3. TypeScript Conventies**

3.1. Typing
Gebruik altijd expliciete types voor variabelen, parameters en return types.
Definieer interfaces voor objecten en complexe datastructuren.

```
interface User {
  id: string;
  name: string;
  age: number;
}
```

3.2. Gebruik van any
Vermijd het gebruik van het any type. Gebruik unknown als het type niet van tevoren bekend is en voer type checks uit.

**4. CSS Conventies:**

* Gebruik voor CSS-code altijd een apart bestand en zet dus geen CSS in je HTML-code.
* Gebruik in je CSS-code geen !important.
* CSS-code wordt in lower case geschreven.
* Maak in je CSS-code zo weinig mogelijk gebruik van id selectors (#).
* Voorzie je CSS-code zoveel mogelijk van zinvol commentaar.
* Gebruik zinvolle naamgeving waaruit blijkt wat de CSS-code doet of waar het voor gebruikt wordt.
* Webpagina’s zijn responsive voor telefoon, tablet en desktop

4.1. CSS Order: 

1. 

<img width="500" alt="Screenshot 2023-12-06 at 11 27 23" src="https://github.com/r20222/back-to-static-site-generation/assets/106346778/f27b7af6-932f-4ddd-b3ec-071e86b1bab1">

2. 

<img width="500" alt="Screenshot 2023-12-06 at 11 29 07" src="https://github.com/r20222/back-to-static-site-generation/assets/106346778/c9a856f7-b52a-4b5d-8e7a-759187880c44">

3.

<img width="200" alt="Screenshot 2023-12-06 at 11 29 53" src="https://github.com/r20222/back-to-static-site-generation/assets/106346778/dc22ec64-c113-48f2-b218-5dd22a0d58d0">

4. 

<img width="500" alt="Screenshot 2023-12-06 at 11 30 19" src="https://github.com/r20222/back-to-static-site-generation/assets/106346778/1daac34a-320a-4896-8fb1-2e4c0aff8057">

5.

<img width="150" alt="Screenshot 2023-12-06 at 11 31 05" src="https://github.com/r20222/back-to-static-site-generation/assets/106346778/7634c1c3-8ae4-478f-9937-c534ffac3a08">






* [🔗 CSS-rule-order](https://9elements.com/css-rule-order/)

## Team Canvas 
📅 15-04-2024 

Als aller eerste stap in dit blok hebben we als team samen een teamcanvas gemaakt. Hierin hebben we de normen en waarden van het team besproken en hebben we onze zwaktes en sterktes bespreekbaar gemaakt. Ook hebben we een aantal belangrijke regels opgesteld als team waar we ons aan zullen houden om zo het respect naar elkaar toe te waarborgen. Het team canvas is hieronder te zien.

![image](https://github.com/mcphendriks/wogo/assets/74552944/4f1aff4d-940d-4ed6-9093-17865c9b6846)


## Team Afspraken 
* Werkdagen: Sanne & Trisjan: Maandag en Vrijdag. Michelle: Maandag, Dinsdag en Vrijdag
* Documentatie bijhouden in de Readme en Wiki.
* Voortdurende communicatie via Teams.
* Elk teamlid zorgt ervoor dat je de dagelijkse voortgang volgt, en indien nodig je planning bijwerkt in het projectboard.
* Branch-namingconventie: Feature/Naam van het teamlid/Issue nummer/Naam van de feature. (bijv. feature/Michelle/43/navigation)

1. * Prefix "feature/": Geeft aan dat de branch gericht is op nieuwe functionaliteiten.
1. * Naam van het teamlid: Specificeert de persoon die verantwoordelijk is voor deze branch.
1. * Issue nummer: Verbindt de branch met een specifiek issue of ticket in het trackingsysteem.
1. * Naam van de feature: Geeft een beknopte beschrijving van de functionaliteit die wordt ontwikkeld.

* Codebeoordeling: Elke teamlid bekijkt je PR en keurt en goed voordat de code wordt samengevoegd.[Voorbeeld PR-schrijven](https://athenian.com/blog/why-pull-request-size-matters)
* Issue-koppeling: Koppel PR's aan gerelateerde GitHub-issues om de traceerbaarheid en communicatie te verbeteren
* Merge-strategie: Merge pull request.
* Elke maandag een Stand-up
* Elke twee weken een Sprint review
* Elke 3 weken een Kampvuur-sessie.


## Planning 
📅 15-04-2024 

## Doelstellingen en Scope Definiëren

1. Opdrachtomschrijving:

 * 1. WOGO wil een oplossing implementeren om plaatsconflicten tussen het reserveringssysteem van de website en de agenda van de cocktailbars te voorkomen. 
 * 2. WOGO wil een oplossing voor het responsive problemen
 * 3. WOGO wil een oplossing voor het handmatig menselijke inbreng in een chatbox.
 * 4. WOGO wil een oplossing voor het reserveringssysteem voor losse tickets bij een specifieke bar, gericht op individuele aankopen van prepaid drankjes.
 * 5. WOGO wil een oplossing voor het ongemak dat gebruikers momenteel ervaren doordat ze beperkt zijn in hun mogelijkheid om zelf boekingen te wijzigen.
 * 6. WOGO wil een giftcard-systeem 
 * 7. WOGO wil een oplossing implementeren voor het eenvoudig plaatsen van reviews, 
 * 8. WOGO wil een oplossing voor een login-systeem

* 9. WOGO wil een volledig nieuwe dynamische, app-like gebruikersinterface (UI):
* 9.1. Homepagina
* 9.2. About pagina
* 9.3. Ticketpagina's
* 9.4. Work-with-us pagina met subpagina's voor "Are you a bar" en "Are you a brand"
* 9.5. Work-with-us pagina met subpagina's voor "Are you a bar" en "Are you a brand"
* 9.6. Groepsuitjes pagina
* 9.7. Blog Pagina



2. Doelstellingen van het project.

Het herontwerpen en optimaliseren van de WOGO website om te voldoen aan de groeiende behoeften van het platform, met als kernpunten het verbeteren van de laadtijden en responsiviteit, en het integreren van nieuwe functies. Deze functies omvatten het boeken van individuele bars met specifieke cocktails, een realtime synchronisatie met de reserveringssystemen van bar-eigenaren, en een verbeterde chatbox met AI-ondersteuning voor efficiënte klantinteracties. 

De website wordt voorzien met diverse pagina's, waaronder een Homepage,  Ticketpagina's, en een Work-with-us pagina met subpagina's voor "Are you a bar" en "Are you a brand". Daarnaast komt er een How-it-works pagina, een pagina voor Groepsuitjes met een contactformulier, en secties voor About, Blog, Giftcard, een Reserveringssysteem en een Betalingssysteem.


3. Bepaal de scope: wat wordt wel en niet meegenomen in het project?

| 🔴 Must-have | 🔵 Wont-have |
| ------------- | ------------- |
| [COCKTAIL ROUTES PAGE] Als potentiële klant van WOGO wil ik een duidelijk en gemakkelijk toegankelijk overzicht kunnen bekijken van verschillende cocktailwandeling-routes, zodat ik gemotiveerd raak om een boeking te plaatsen vanwege het gemak en de duidelijkheid die het biedt.  | [VERTALING]Als een internationale bezoeker van de WOGO website wil ik de inhoud van de website kunnen lezen in mijn voorkeurstaal, zodat ik de aangeboden informatie volledig kan begrijpen.  |
| [WORK WITH US PAGE] Als bar- of merkeigenaar wil ik meer informatie vinden over hoe ik kan samenwerken met WOGO en wat de voordelen zijn. | [GIFTCARD] Als klant van WOGO wil ik online eenvoudig een cadeaubon kunnen kopen en schenken. |[REVIEW] Als gebruiker wil ik na de cocktailwalk de mogelijkheid hebben om mijn ervaring te delen en een beoordeling achter te laten.
| [PREPAID DRINKS RESERVERINGSYSTEEM] Als klant wil ik losse tickets kunnen kopen voor specifieke bars en prepaid drankjes via de website, zodat ik gemakkelijk kan plannen en betalen voor mijn uitjes.
| [ABOUT PAGINA] Als nieuwe gebruiker wil ik meer te weten komen over WOGO en wat het platform te bieden heeft. | [CHATBOX] Als gebruiker van WOGO wil ik via de website toegang hebben tot een AI-gestuurde chatbox die mijn vragen direct beantwoordt en gepersonaliseerde ondersteuning biedt. 
|  |
|  [GROUP OUTINGS] Als klant van WOGO wil ik gemakkelijk een cocktailwalk voor mijn groep kunnen boeken door simpelweg een datum en locatie te kiezen, zodat we samen kunnen genieten van heerlijke cocktails en onvergetelijke momenten tijdens een gezellige activiteit.| [RESERVERING] Als gebruiker van WOGO wil ik eenvoudig een cocktailticket kunnen reserveren voor een specifieke bar of evenement.  |
| [BLOG PAGE] Als gebruiker wil ik toegang hebben tot artikelen en updates over cocktailtrends en evenementen.  | [BETALING SYSTEEM ]Als gebruiker wil ik een ticket van de cocktailwalk willen kopen, zodat ik de activiteit kan plannen wat past binnen ons budget.  |
|  | [LOYALITEITEN PUNTEN SYSTEEM] Als frequente klant van WOGO wil ik loyaliteitspunten kunnen verdienen en inwisselen bij elke aankoop of boeking die ik doe via de website  | [LOGIN]Als terugkerende gebruiker wil ik kunnen inloggen op de website, zodat ik toegang heb tot mijn persoonlijke instellingen en reserveringsgeschiedenis.|
|  |  | 
|  | | 
| | | 
| | | 
| | |
| | |  


## Hoe Werkt het Project board & Hoe heb ik het ingericht?

**Labels**

* Developmentfase: Bepaalt de fase van de ontwikkeling (bijv. Ontwerp, Ontwikkeling, Testen)
* MosCOW: Prioriteitsmodel (Must Have, Should Have, Could Have, Would Have)
* Sprints: Tijdsblokken waarin gewerkt wordt aan projectdoelen
* Weeks: Weken binnen een sprint
* Workday: Dagen binnen een week
* Scheduled hours: Geplande uren voor een taak
* Actual hours: Bestede uren aan een taak
* Pages: Paginaomschrijving

 **Groepering:**

* Board: Overview: Geeft een totaaloverzicht van alle projecttaken

[Link naar Board →](https://github.com/users/mcphendriks/projects/17/views/1)

[Link naar Overview →](https://github.com/users/mcphendriks/projects/17/views/21)

* Sprints: Taken gegroepeerd per sprint

[Link naar Sprints: Voorbeeld  →](https://github.com/users/mcphendriks/projects/17/views/9)


1. **Takenlijst:**

* Schrijf alle taken op die je moet doen, groot en klein per pages (In de overview zijn de taken gegroepeerd op pages)
* Grote taken in kleinere verdeeld.
* Development fase labels gekoppeld aan taken.

2. **Taken geprioriteerd**

* De MosCOW-methode (Must Have, Should Have, Could Have, Would Have) gebruikt.

3. **Schat de benodigde tijd in:**

* Bekeken met het team hoeveel tijd nodig voor een taak?

4. **Plan je taken in:**

Rekening gehouden met uren: 

🕛 UREN
- Michelle:  24u p/w 
- Sanne: 16 p/w
- Trisjan: 16 p/w

* 4.1. taken over de beschikbare tijd verdeeld in sprint
* 4.2. taken in de sprint verdeeld onder de weken
* 4.3. taken in de weken verdeeld in onder de dagen
* 4.4. na het afronden actual hours labels gekoppeld, zodat ik kan reflecteren op realistische plannen.

Een grove schatting van Mijlpalen vastgesteld: 

<img width="500" alt="Screenshot 2024-04-16 at 09 54 05" src="https://github.com/mcphendriks/wogo/assets/106346778/1eaef00c-cc5b-44ce-bbaf-598d0021458d">

Taken gekoppeld aan Mijlpalen:

<img width="500" alt="Screenshot 2024-04-16 at 09 54 05" src="https://github.com/mcphendriks/wogo/assets/106346778/1eaef00c-cc5b-44ce-bbaf-598d0021458d">

## Team afspraken 
📅 16-04-2024
We hebben nog 9 weken te gaan. Hierbij een aantal details:
- Elke week een stand-up op maandag met de opdrachtgever:
- Elke twee weken een sprint review met de opdrachtgever op maandag(totaal 4 sprints)
- Elke twee weken een Retrospect met het team op maandag
- Kampvuur-sessie: VRIJDAG 14/06
- Laatste week 10-06-2024 t/m 14-06-2024: Readme schrijven, Oplevering Project, laatste testfase?

🕛 UREN
- Michelle:  24u p/w 
- Sanne: 16 p/w
- Trisjan: 16 p/w


#### Taken Sprint 1: 

<img width="600" alt="Screenshot 2024-05-23 at 10 02 01" src="https://github.com/mcphendriks/wogo/assets/106346778/da4bfb79-db8b-4b18-b29a-00a40099b0c1">




