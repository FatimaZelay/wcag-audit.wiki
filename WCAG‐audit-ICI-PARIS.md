website: https://www.iciparisxl.nl/

# Lighthouse test

## Buttons do not have an accessible name

button.searchbox__icon-mobile

### Wat gebeurt er hier?

Wanneer een knop geen toegankelijke naam heeft, kondigen schermlezers deze aan als "knop", waardoor deze onbruikbaar wordt voor gebruikers die afhankelijk zijn van schermlezers.

### Hoe zou ik dit kunnen oplossen?

Ik zorg ervoor dat elk `button`-element en elementen met `role="button"` een van de volgende kenmerken heeft:

- Inhoudelijke tekst die waarneembaar is voor schermlezer-gebruikers.
- Een niet-lege `aria-label`-attribuut.
- Een `aria-labelledby`-attribuut dat wijst naar een element met tekst die waarneembaar is voor schermlezer-gebruikers.
- `role="presentation"` of `role="none"` (ARIA 1.1) en niet opgenomen is in de tabvolgorde (`tabindex="-1"`).


## Links do not have a discernible name

cx-page-slot.TitleSlot > e2-category-title > h1.title > a.category-title__nav-back
<a class="category-title__nav-back" href="/">

### Wat gebeurt er hier? 

De linkstijl is aangepast. Het aanpassen van de linkstijlen verwijdert de mogelijkheid voor ziende toetsenbord gebruikers om te weten waar ze zich op de pagina bevinden. Zorg er daarnaast voor dat je echte links maakt door het `a`-element met het `href`-attribuut te gebruiken. 

### Hoe zou ik dit kunnen oplossen?

Ik zou deze link naam veranderen en beter toegankelijk maken op deze manier:

Om ervoor te zorgen dat alle links beter toegankelijk zijn en goed functioneren moet je de elementen apparaat-specifieke JavaScript-evenementen zoals `onmouseover()`, `mouseover()`, `hover()`, `onmouseout()`, `mouseout()` vermijden. Vervang deze door apparaat-onafhankelijke evenementen zoals `onfocus()`, `focus()`, `onblur()` of `blur()`.

De linktekst (en alternatieve tekst voor afbeeldingen, wanneer deze als links worden gebruikt) die waarneembaar, uniek en focusbaar is, verbetert de navigatie-ervaring voor schermlezer-gebruikers.

<img width="1470" alt="Screenshot 2024-10-15 at 22 19 22" src="https://github.com/user-attachments/assets/8ec08794-5801-4e3d-92a8-ad9eae7bd6ff">


# Handmatige test



## Navigatie test:

De tabindex wordt zichtbaar na het 3x tabben, als layout heeft het een vierkante rozige kleur, het scrollt zelf naar beneden wanneer ik erop tab. Dit gebeurt allemaal in de homepage, daarna wordt het onzichtbaar en blijf je heel lang doorklikken tot je de tabindex weer zicht verschijnen. Als je op enter klikt na het tabben dan word je ergens naar de link verwezen en krijg je het product waar je op hebt geklikt te zien. Maar het is heel slecht toegankelijk.

## Screen reader test:

Ik heb mijn instellingen geopend, en de VoiceOver optie gebruikt bij het klikken op Open VoiceOver Training. Voor navigatie heb ik cntrl + option + right arrow gebruikt. Headings: ctrl + command +  H. Om te klikken gebruik ik ctrl + option + space. Stop voiceover = control. Volume is control +  option +  command arrow up / down


## Interactive elements:


Deze elementen werken niet goed in de website.

Kaarsen
<h3>

WINKELZOEKER
<h5 class="search-bar__title">

Wat gebeurd hier? 

Deze code heeft geen logische structuur waardoor het niet functioneert.


 



## Headings and landmarks:

Axe Porgramma gebruiken voor color & contrast.
De kleuren sluiten goed uit met de website en er is een mooie contrast van vel roze en zwart/donker grijs kleur.





