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

## Conclusie

We hebben niet voor CSR gekozen omdat het een langere laadtijd kan hebben, en de SEO minder goed is. ISR lijkt een goede methode, alleen wordt dit erg snel complex.

Na een bespreking en de bovenstaande overwegingen we erop uitgekomen dat ook Static site generation niet de ideale optie zou zijn voor ons project. Dit komt omdat de gebruiker een werkvorm moet kunnen uploaden, en daarna moet kunnen bekijken. De laadtijd van een statisch gegenereerde site zou daarom niet voordelig zijn voor dit project. 

We willen het natuurlijk wel implementeren in onze site om te kijken wat voor voordelen het wel heeft. Maar de ideale oplossing voor dit project blijft SSR.

## Huidige performance

![image](https://github.com/Tristandemuijnck/back-to-static-site-generation/assets/112861166/7eb61477-1f3d-44b6-a134-67bb7a123fc5)

## SSG performance
