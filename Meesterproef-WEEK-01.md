🕛 **15-04-2024 t/m 19-04-2024**

# Analysefase 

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
