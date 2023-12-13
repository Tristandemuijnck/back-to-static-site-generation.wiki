# Analyseren

## CSR Client Side Rendering

De browser laadt een leeg HTML bestand. Met JS en CSS wordt connectie gemaakt een backend, en de pagina wordt ingeladen.
Het voordeel hiervan zou voor ons zijn; dat de pagina snel ingeladen is en eigenlijk niet hoeft te herladen.

Het nadeel hiervan voor dit project is: De seo(search engine optimization) van deze render techniek is niet voordelig voor ons project, aangezien zoekmachines moeite hebben met het lezen van de ingeladen javascript content.

## SSR Server Side Rendering

Het voordeel hiervan zou voor ons zijn dat de laadtijd snel is omdat de pagina op de server al wordt geladen, voordat deze naar de client wordt gestuurd. Deze methode is SEO vriendelijk doordat de zoekmachines beter de content kan lezen. 

Het nadeel hiervan voor dit project is dat de server zwaarder wordt belast doordat de server elke aanvraag moet afhandelen. Hierdoor kan de pagina tussen pagina's in traag worden.

## SSG Static Site Generation

Het voordeel hiervan zou voor ons zijn dat de pagina makkelijk (en goedkoop) gehost kan worden. Aangezien de pagina's vooraf worden gegenereerd en als statische bestanden worden opgeslagen, is de laadtijd over het algemeen snel.

Het nadeel hiervan voor dit project is wanneer nieuwe content wordt toegevoegd, moet de site opnieuw worden gegenereerd voordat de wijzigingen zichtbaar zijn. Dit is voor een gebruiker die een werkvorm wilt uploaden niet handig.

## ISR Incremental Static Generation

Het voordeel hiervan zou voor ons zijn dat net als SSG deze methode snel pagina's inlaadt door ze statisch te genereren.

Het nadeel hiervan voor dit project is dat het vrij snel ingewikkeld wordt en veel planning vereist.

## Huidige performance (SSR)

![image](https://github.com/Tristandemuijnck/back-to-static-site-generation/assets/112861166/7eb61477-1f3d-44b6-a134-67bb7a123fc5)

## SSG performance

![image](https://github.com/Tristandemuijnck/back-to-static-site-generation/assets/112861166/5c79fa22-6904-4353-b99e-2a4346edc00a)

## Conclusie

We hebben niet voor CSR gekozen omdat het een langere laadtijd kan hebben, en de SEO minder goed is. ISR lijkt een goede methode, alleen wordt dit erg snel complex.

Na een bespreking en de bovenstaande overwegingen we erop uitgekomen dat ook Static site generation niet de ideale optie zou zijn voor ons project. Dit komt omdat de gebruiker een werkvorm moet kunnen uploaden, en daarna moet kunnen bekijken. De laadtijd van een statisch gegenereerde site zou daarom niet voordelig zijn voor dit project. 

We willen het natuurlijk wel implementeren in onze site om te kijken wat voor voordelen het wel heeft. Maar de ideale oplossing voor dit project blijft SSR.

# Switch naar Directus
Tijdens het maken van het uploadformulier ben ik problemen tegengekomen bij het uploaden van assets. Bij het verzenden van het formulier kreeg ik te maken met een File instance (Blob) die ik niet kun uitlezen. Deze informatie had ik nodig om de assets te kunnen koppelen aan de nieuw aangemaakte werkvorm. Toen dacht ik eraan om eerst de file te uploaden naar de assets map van Hygraph om vervolgens met de teruggekregen ID, de assets te koppelen aan de werkvorm. Hier kreeg ik het uploaden van een file naar de assets map al niet voor elkaar en dus moest ik op zoek naar een oplossing.

Ik kreeg van mijn docenten de tip om gebruik te maken van Directus. Ik heb twee sprints geleden al gewerkt met Directus in combinatie met Astro. Echter was dit geen optie voor dit project, omdat ik Directus toen lokaal moest runnen met een docker container. Het hosten en dus live zetten van het project zou daardoor lastig worden. De reden voor de switch naar Directus is dat we nu beschikking hebben over de cloud versie van Directus. Dit betekent dat we geen docker container meer nodig hebben en dat we onze site dus gewoon live kunnen zetten.

## Testen met Directus
Als eerste test met Directus ben ik begonnen met het testen van file uploads naar de assets map. Als dit mogelijk is, kan ik verder met het uploadformulier. Ik heb de [documentatie van Directus](https://docs.directus.io/reference/files.html#upload-a-file) gelezen wat betreft het uploaden van files. Ik heb hier 2 mogelijke oplossingen gevonden. Zo kan ik gebruik maken van REST api om files te uploaden, maar ik kan ook de SDK gebruiken van Directus. Deze bevat handige functions, zoals de uploadFiles function. De file upload had ik met behulp van deze functions binnen no time voor elkaar.

Naast het uploaden van files is het ook van belang om te weten hoe ik een nieuwe werkvorm aan kan maken. Ook dit kan met behulp van functions binnen de SDK. De [documentatie hiervan](https://docs.directus.io/reference/items.html#create-an-item) heb ik doorgelezen en ook hier heb ik een test voor gedaan.

## Conclusie onderzoek Directus
Na het testen van deze twee functies hebben wij besloten dat we verder gaan met Directus om er zeker van te zijn dat wij een project kunnen opleveren waar het hoofddoel mogelijk is (het uploaden van een werkvorm). 

De volgende stap is het maken van een datamodel. Het bestaande datamodel in Hygraph is outdated voor ons huidige project en er staan een aantal schema's in die niet nodig zijn. Met een nieuw datamodel zou de data omgeving dus overzichtelijker moeten zijn.