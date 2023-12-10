# Setup - Tristan
De bouwfase is begonnen met het overzetten van de codebase van de vorige sprint naar deze codebase. Ik zorg ervoor dat alles goed werkt en we verder kunnen gaan waar we waren gebleven. Ook pas ik de config van Prettier aan, zodat deze overeenkomt met de conventies die wij afgesproken hebben tijdens het maken van het projectplan. 

# Werkvorm Card Rebuild - Tristan
Ik maak de rebuild van de werkvorm card aan de hand van de [gemaakte ontwerpen](https://github.com/Tristandemuijnck/back-to-static-site-generation/wiki/Ontwerpen-%E2%9C%8F%EF%B8%8F#werkvorm-card---tristan).

Ik ben begonnen met het maken van de html code op basis van data die wordt meegegeven met het component. In deze data staan alle werkvormen afkomstig uit (voor nu) Hygraph.

```html
<section class="werkvormen">
    {#each data.werkvormen as werkvorm}
        <WerkvormCard {werkvorm}/>
    {/each}
</section>
```

Voor elke aparte werkvorm kan ik nu data weergeven in het WerkvormCard component. Tijdens het schrijven van de html heb ik nagedacht over het gebruiken van semantische html elementen waar mogelijk. Ook heb ik geen gebruik gemaakt van classes, omdat deze niet nodig zijn binnen een component van deze omvang. Svelte scoped de css automatisch naar het component door een class te genereren voor elk component en hier de styling op toe te passen. Dit zorgt er dus voor dat ik gebruik kan maken van CSS selectors zoals article, zonder dat ik de article styling van een ander component beinvloed.

```html
<article>
	<ul>
	    {#each werkvorm.tags as tag}
		<li style="border-color: {tag.kleur.hex};">{tag.titel}</li>
	    {/each}
	</ul>
	<img src={werkvorm.thumbnail.url} alt="" />
	<div>
            <div>
                <h2>{werkvorm.title}</h2>
                <p>{werkvorm.korteBeschrijving}</p>
            </div>
            <a href={werkvorm.link}><img src="images/icons/arrow-right.svg" alt="" />Bekijk werkvorm</a>
	</div>
</article>
```

Na het toevoegen van de css komt het component er zo uit te zien:

<img width="1056" alt="image" src="https://github.com/Tristandemuijnck/back-to-static-site-generation/assets/43402897/eb6115fa-babd-4a11-b718-2f8ddb82f524">

Om ervoor te zorgen dat het component interactief wordt, maak ik een hover state waar de tags tevoorschijn komen boven de thumbnail en zorg ik ervoor dat de bekijk werkvorm link iets naar rechts beweegt. Dit is om aandacht te trekken naar de link, zodat hier op geklikt wordt.

<img width="348" alt="image" src="https://github.com/Tristandemuijnck/back-to-static-site-generation/assets/43402897/60d2b776-e59f-4a87-91b3-4d62dd357754">

De code van het component en de hover state zijn hieronder te vinden:

[Werkvorm card](https://github.com/Tristandemuijnck/back-to-static-site-generation/commit/e11462981d2d01de1ddf1d80b7d14b2841844dc1) <br>
[Hover state](https://github.com/Tristandemuijnck/back-to-static-site-generation/commit/7f60a78bd08e7d19928e9266c41d32bd1a6e7d1b)

## Directus setup - Tristan
Aan de hand van het nieuwe datamodel richt ik de Directus omgeving in. Ik maak de verschillende collections aan en zet de content vanuit Hygraph over naar de nieuwe omgeving. 
