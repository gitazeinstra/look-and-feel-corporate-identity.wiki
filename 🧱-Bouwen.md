# Custom properties 
Als feedback kreeg ik dat de custom properties duidelijke namen moesten krijgen. Verschil met de vorige keer is dat ik deze nu ook heb onderverdeeld

![image](https://github.com/gitazeinstra/look-and-feel-corporate-identity/assets/40466580/3d17c8b7-b0b7-435c-9e44-7f2825461ae3)

# BEM
Ik heb geprobeerd om zo DRY mogelijk te coderen. Ik ben wel nieuw met op deze manier namen geven, dus helemaal perfect is het niet.

![image](https://github.com/gitazeinstra/look-and-feel-corporate-identity/assets/40466580/0a67d1d5-0753-4b99-b745-e851950cfbf0)


# Contrast toggle
Om deze te maken heb ik HTML/CSS en Javascript gebruikt.

![image](https://github.com/gitazeinstra/look-and-feel-corporate-identity/assets/40466580/156d68c8-3be6-44b1-b746-b76d58f00032)

Ik heb Javascript aan de classes gekoppeld. Wanneer er op de toggle button geklikt wordt, word een speciale class voor contrast toegevoegd of verwijderd. Ik kwam één probleem tegen, dat was dat je met `querySelector `dus alleen het eerste kind selecteerd. Maar ik wilde alle twee de buttons selecteren. Na uitgezocht te hebben hoe ik dit kon oplossen kwam ik uit op `querySelectorAll`. Maar dit werkte ook niet. Ik heb geleerd dat javaScript niet uit zichzelf door de DOM list kan. Ik moest hiervoor een `for` loop gebruiken. Dit werkte gelukkig wel.

# Geanimeerde SVG 
In een geanimeerde SVG zit ook JavaScript. Ik kwam er achter dat als je het toevoegt met een `<img>` de animatie niet werkt. De oplossing hiervoor was `<object>` gebruiken.

![image](https://github.com/gitazeinstra/look-and-feel-corporate-identity/assets/40466580/0cb62447-d553-42b2-97c5-198cc743d0a4)

Er zit alsnog een `<img>` in voor het geval de JavaScript niet werkt.
