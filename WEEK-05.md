_**Datum: 18-03-2024 tot 23-03-2024**_

[@Projectboard taken week 5](https://github.com/users/mcphendriks/projects/17/views/4?filterQuery=week+6)

# 🔎 Analyseren 

***

## Inlezen installatie Wordpress
📅 18-03-2024


Vandaag heb ik met Cyd gesproken over mijn overweging om WordPress headless te gebruiken in combinatie met WooCommerce voor e-commerce integratie. Cyd gaf aan dat dit veel backend API-verzoeken vereist en aanzienlijke expertise vergt. Ze stelde voor om PHP te leren, maar ik neig naar SvelteKit als een snellere oplossing vanwege de prestatievoordelen. Bovendien werk ik graag met SvelteKit en vind ik JavaScript leesbaarder. Na deze dit gesprek heb ik besloten om een compleet nieuw CMS te zoeken wat dezelfde oplossingen kan bieden. Er is ook niet veel documentatie beschikbaar voor de intergratie van een Headless Wordpress intergratie. 

####  Materiaal:

* [what-is-managed-wordpress-hosting](https://wordpress.com/go/website-building/what-is-managed-wordpress-hosting/)
* [sveltekit_and_headless_wordpress reddit](https://www.reddit.com/r/sveltejs/comments/17msy18/sveltekit_and_headless_wordpress/)

## Heronzoek Nieuw CMS
📅 19-03-2024



## Intergratie CMS 
📅 20-03-2024

[Taken voor integratie Headless CMS](https://github.com/mcphendriks/WOGO-webapp/issues/50)

De code hieronder wordt ingezet om data te verzamelen via GraphQL van Contentful. In eerste instantie wordt er een contentfulFetch functie aangeroepen die asynchroon werkt en een GraphQL-query als argument accepteert. Daarna bouw ik een URL op met behulp van CONTENTFUL_SPACE_ID.


```
import { CONTENTFUL_SPACE_ID, CONTENTFUL_ACCESS_TOKEN } from '$env/static/private';

interface GraphQLQuery {
  query: string;
}

const contentfulFetch = async (query: GraphQLQuery): Promise<Response> => {
  const url = `https://graphql.contentful.com/content/v1/spaces/${CONTENTFUL_SPACE_ID}`;

  const response = await fetch(url, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${CONTENTFUL_ACCESS_TOKEN}`,
    },
    body: JSON.stringify(query),
  });

  return response;
};

export default contentfulFetch;

```

## GraphQL inrichten Navigatie
<img width="500" alt="Screenshot 2024-03-25 at 09 29 45" src="https://github.com/mcphendriks/wogo/assets/106346778/9e20a6e6-2e93-485a-9f18-ebcf853ac7b2">


Ik heb het veldtype 'References, many' gebruikt omdat dit mij in staat stelt om meerdere verwijzingen naar verschillende entiteiten, zoals pagina's, artikelen of producten, op te zetten. Dit biedt de flexibiliteit om dezelfde linkstructuren op meerdere plekken binnen de website te gebruiken, zonder dat ik ze telkens opnieuw moet aanmaken. Zo kan ik eenvoudig dezelfde links implementeren in bijvoorbeeld zowel het navigatiemenu als de footer. 


#### Materiaal
* [contentful/sveltekit-starter](https://github.com/contentful/sveltekit-starter)
* [content graphql developer](https://www.contentful.com/developers/docs/references/graphql/)
* [Voorbeeld sveltekit contentful project](https://github.com/Fedeorlandau/contentful-svelte-tailwind)


## Remote user test script
📅 20-03-2024

[Link naar gebruikerstest ](https://docs.google.com/forms/d/1oh2GTtoy5JkPwaYxrrDyjNrD0XqPWGVJDHPTJlvGOWc/prefill)

##

## Sprint review Team
📅 21-03-2024

Vandaag heb ik een presentatie gehouden voor de teamleden van FNDN-agency. Ik heb voornamelijk toegelicht waar ik aan gewerkt heb en de keuzes die ik tijdens mijn onderzoek heb gemaakt. Na deze presentatie heb ik de volgende feedback ontvangen van mijn medestudenten:

### Ontvangen feedback 
* [Feedback Badr.](https://github.com/mcphendriks/wogo/issues/4)
* [Feedback Moktar](https://github.com/mcphendriks/wogo/issues/3)
* [Feedback Zenit](https://github.com/mcphendriks/wogo/issues/2)
* [Feedback  Rayan](https://github.com/mcphendriks/wogo/issues/1)


## Sprint review opdrachtgever
📅 18-03-2024

Vandaag de planning doorgelopen en alle taken van week 3 en 4 doorgenomen

* [Voorstel planning ](https://github.com/mcphendriks/wogo/wiki/WEEK-03#voorstel-opdrachtgever-planning-wijziging)
* [Opdrachtgever op de hoogte gehouden door week 3 en 4 te bespreken](https://github.com/mcphendriks/wogo/wiki/WEEK-04)

