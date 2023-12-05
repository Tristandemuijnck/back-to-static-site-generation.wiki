Dit project is begonnen met het maken van een projectplan.

Hieronder omschrijven we wat we van plan zijn binnen iedere fase van de dev life-cycle. 

# Analyseren
Tijdens de analysefase beginnen we met het inventariseren van gegeven feedback gedurende de vorige sprint review met de opdrachtgever. Aan de hand van deze inventarisatie kunnen we nieuwe taken opzetten en verdelen.

Naast het verwerken van feedback kijken we ook al vooruit naar de bouwfase. Wat voor code conventies gaan we gebruiken? Wie maakt welk onderdeel?

## Standups
We gaan gebruik maken van dagelijkse en wekelijkse standups. Tijdens de dagelijkse standups bespreken we wat we hebben gedaan die dag, wat we gaan doen en welke obstakels we mogelijk tegenkomen. De wekelijkse standups vinden op maandag plaats. Hier bespreken wij wat we van plan zijn om te doen gedurende de week.

# Ontwerpen
Weinig tot geen ontwerpen, omdat we verder gaan waar we gebleven zijn.
Mocht er toch een verandering gemaakt moeten worden, maken wij dit in Figma.

# Bouwen
Wij maken gebruik van VS code om te coderen. Ook gebruiken wij Insomnia om de API responses te testen voordat we deze implementeren in de code.

## Inhoudsopgave
* Inleiding
* HTML
* CSS
* Javascript
* VS code
 
## Inleiding
Om het samenwerken makkelijker te maken, gebruiken we code conventies. Zo komt onze code goed overeen.
 
## Tech-stack
Voor dit project maken we gebruik van het framework SvelteKit en het headless CMS Hygraph. We kiezen hiervoor omdat onze opdrachtgever deze techstack wilt en omdat wij als studenten zijn begonnen met deze techstack.
 
## HTML
In HTML schrijven we in semantische html om zo de toegankelijkheid. Zo vermijden het gebruik van `<div>` en weten screenreaders wat ze moeten voorlezen.
 
```html
<article id="customView" class="grid-overview">
        {#if data && data.wishes && data.wishes.length > 0}
<ul>
                {#each data.wishes as wish}
<li>
<img src={wish.image.url} alt="Afbeelding van {wish.heading}" />
<a href="/contact">
<h3>{wish.heading}</h3>
</a>
</li>
                {/each}
</ul>
        {:else}
<p>Geen wensen gevonden.</p>
        {/if}
</article>
```
 
Voorbeelden van semantische html zijn: header, aside, main, footer, details, section etc.
 
### Prettier
Om het inspringen van HTML zo netjes mogelijk te maken, gebruiken we de extensie Prettier. Elk teamlid heeft deze extensie. Verder gebruiken we ook een plugin van Prettier die ervoor zorgt dat de CSS gesorteerd wordt.

[Plugin for CSS Ordering](https://github.com/Siilwyn/prettier-plugin-css-order)
 
## CSS
In CSS hanteren we de meeste conventies. Omdat SvelteKit de mogelijkheid biedt om in de componenten scoped css te stoppen, proberen we zoveel mogelijk de selector aan te spreken. Als het niet anders kan, schrijven we een duidelijke naam. Bijvoorbeeld:
 
```css
header nav ul li {
    ...
}
 
#customView {
    ...
}
 
.grid-overview {
    ...
}
```
 
### Custom properties
We maken gebruik van custom properties voor onder meer: Animatie, Kleur, Eenheden en eventueel schaduw. De custom properties schrijven we als volgt:
 
**--unit-default**: **waarde**;
 
## Javascript
 
In Javascript maken we gebruik van camelCasing. Zo schrijven we de naam aan elkaar en is het eerste woord met een kleine letter en het tweede woord met een hoofdletter. Omdat we de theorie van Progressive Enhancement willen aanhouden bouwen we zoveel mogelijk functionaliteit in HTML en CSS.
 
De volgorde in javascript die we hanteren is: 
* Het importeren en definiëren van objecten d.m.v. variabelen
* Het event aangeven (aanklikken, hoveren)
* Functies aangeven

## VS Code
We hanteren de volgende regels in het algemeen voor het coderen in VS Code:
 
- Tabbing spacing staat op 4 spaces
- Gebruik maken van semi-colons is optioneel, maar wel per bestand. Maak een keuze in gebruik semi-colons per bestand.
- Comments schrijven bij nieuwe stukjes code. Bij functies: beschrijf wat de functie doet in 1 line en schrijf regelmatig comments als er iets wordt toegevoegd aan de functie. Bij nieuwe section html: Beschrijf wat de section inhoud, kort en bondig.

# Integreren
De website wordt gehost met Netlify. Verder maken wij gebruik van commits om functies toe te voegen aan de codebase en mergen wij branches als er een nieuwe functie klaar is voor productie. 

Mergen wordt samen gedaan en wordt gereviewed door 2 personen.

# Testen
Om de website te testen maken wij gebruik van een usertest die wij op verschillende devices uitvoeren. (Lees: Desktop, Tablet & Mobile). Ook testen we op verschillende browsers. (Firefox, chrome, safari) Verder hebben wij tijdens een meeting met de opdrachtgever ook een testsessie waar de opdrachtgever de website kan testen en feedback kan geven.

***

# Collaborating conventions
 
## Inhoudsopgave
* Github
* Instructions
* Pushen van commits
* Branches
* Projectboard
* Issues
* Weekly stand-up
* Documentatie
* Readme
* Wiki
 
## Github
In Github werken, deployen en documenteren de teamleden aan het project. Zo kunnen de belanghebbenden goed monitoren en in kaart brengen wat de huidige stand van het project is.
 
### Instructions
Elk teamlid leest zelfstandig de instructies. Zo weet ieder teamlid wat er van hen verwacht word tijdens de leertaak.
 
### Pushen van commits
Om effectief te coderen en activiteit in kaart te brengen is het van belang dat ieder teamlid vaak commits schrijft en pusht naar Github. De commits hebben daarnaast ook een beschrijvende naam en/of beschrijving wat er is gemaakt of gedaan is in de commit. We maken ook gebruik van Gitmoji's om betekenis te geven aan commit messages.
 
### Branches
De teamleden werken in branches per feature. We maken per feature dus een aparte branche om conflicten te voorkomen.
 
### Projectboard
Iedereen heeft een taak bij de projectboard en die kan hij zelf verplaatsten naar bijvoorbeeld in progress of done. Probeer dit actief aan te passen zodat iedereen weet wie waar mee bezig is en wat nog gedaan moet worden.
 
### Issues
Issues schrijven we in de repository van de leertaak die in de sprint van toepassing is. Deze koppelt degene die de issue schrijft aan het projectbord en dan zal tot slot de issue worden gekoppeld aan een teamlid tijdens de standup.
 
### Mergen
Om het werk toe te kunnen voegen aan het project zal er gemerged moeten worden. Ieder teamlid geeft via teams aan dat hij of zij gaat mergen. Zo is iedereen ervan op de hoogte als de applicatie niet meer werkt.
 
Zodra het mergen succesvol is gelukt, zorgt iedereen ervoor dat ze via Github Desktop hun branche updaten van de main. Zo heeft iedereen de recentste versie in hun branche en minimaliseert de kans dat er een conflict ontstaat bij de volgende merge.
 
## Weekly stand-up
Wekelijks houden we een stand-up en bespreken we de tussentijdse stand. Zo updaten we het Github project bord en wanneer een teamlid een story gereed heeft, vertelt die welke die wilt oppakken. Dit doen we elke maandag om half 1 voor het college.
 
## Documentatie
Om het project zo begrijpbaar mogelijk maken voor externen en ontwikkelaars die met dit project aan de slag willen gaan, willen we een zo duidelijk mogelijke documentatie schrijven.
 
Zo schrijven we gezamenlijk aan de readme.
 
### Readme
De Readme is het eerste wat de gebruiker ziet zodra die de repository opent. 
Daarom schrijven we beknopt wat het project inhoud, waar er gebruik van is gemaakt en hoe een andere ontwikkelaar ermee aan de slag kan.
 
### Wiki
Iedereen schrijft zijn eigen wiki volgens de Dev-life cycle. Per activiteit wordt dezelfde opmaak gehanteerd:
 
```md
## Naam activiteit
> Datum dag maand jaar · naam teamlid / gezamenlijk
```
 
Ook worden de activiteiten ingepakt in een h1 die aangeeft welke cyclus van de DLC de activiteit is gemaakt.
 
Voorbeeld:
```md
# 1e cyclus 🔁
```