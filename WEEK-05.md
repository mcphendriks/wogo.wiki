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

#### Materiaal
* [contentful/sveltekit-starter](https://github.com/contentful/sveltekit-starter)
* [content graphql developer](https://www.contentful.com/developers/docs/references/graphql/)
* [Voorbeeld sveltekit contentful project](https://github.com/Fedeorlandau/contentful-svelte-tailwind)

Sla de Contentful Space ID en Access Token veilig op, bijvoorbeeld in een .env bestand, en maak ze toegankelijk in je project via import.meta.env.

 Contentful Client Initialiseren

 Maak een nieuw bestand (bijvoorbeeld contentfulClient.js) waar je de Contentful client initialiseert met de opgeslagen API sleutels.



## Remote user test script
📅 20-03-2024

## GrahQL Fetching
📅 21-03-2024

## Sprint review Team
📅 22-03-2024

## GraphQL inrichten
📅 21-03-2024

## Sprint review opdrachtgever