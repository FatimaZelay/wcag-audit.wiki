Website: https://fatimazelay.github.io/the-startup-responsive-interactive-website/

## Lighthouse test

Om een lighthouse test uit te voeren ben ik naar de tickets website gegaan, ik heb de devtools geopend en vervolgens op de lighthouse knop gedrukt. Ik heb vervolgens op de accessability checkbox geklikt.Ook heb ik op alleen Accessibility geklikt en ervoor gezorgd dat Clear storage aan staat en Throttling op default. 

Je kunt het in de volgende foto terug zien:

<img width="1455" alt="Screenshot 2025-01-25 at 23 19 47" src="https://github.com/user-attachments/assets/08d7c57b-214b-4bd4-98ca-1e864501b9cb" /> 

Er wordt goed gebruik gemaakt van de toetsenbordfocus waardoor de tab-toets naar behoren functioneert. De lighthouse test geeft aan dat er geen alt attribuut is gekoppeld aan de img van de ring, maar het is zo dat de ring geen image is maar een asset, het is een 3d viewer waardoor een alt attribuut niet van toepassing is. 


# Handmatige test
De website heeft een logische volgorde. de Landmark elements `(<main>, <nav>,` etc.) zijn gebruikt om de keyboard navigatie te verbeteren, voor betere toegankelijkheid.
 
## Navigatie test:

De tabindex wordt meteen zichtbaar, als layout heeft het een vierkante goude kleur. Je kan op elke button eromheen met de tab-toets.Alles werkt naar behoren. 

## Screen reader test:

Tijdens de screen reader gebruik ik ook de tab-index, bij het tabben hoor je de teksten in de nav-bar. De screenreader beschrijft de buttons op de nav-bar. Zodra ik aankom bij de buttons leest de screenreader wat voor button het is, ook zegt de screenreader hoe je op de button moet klikken en maakt een unieke geluid. De `aria-labels` zijn correct gebruikt.


## Interactive elements:

De interactieve elementen zijn de buttons waar try for free en read the docs staat. Ze maken een bounce effect bij het hoveren/klikken.


## Headings and landmarks:

Axe Porgramma gebruiken voor color & contrast.
De kleuren sluiten goed uit met de website en er is een mooie contrast van goud geel bij de lettertype en donker blauw. Alhoewel de de kleur van de test in de nav-bar donkerder had gekund voor betere contrast.

Ik heb de checklist doorgenomen voor deze test hierbij de link:

https://www.a11yproject.com/checklist/
