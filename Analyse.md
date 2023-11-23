# Wat is de opdracht? 

Tijdens deze opdracht wordt er meer verdiept in custom properties. Bij de vorige opdracht hebben we al gekeken naar de [The living styleguide](https://samarafelladina.github.io/look-and-feel-living-styleguide/), deze wordt verder bekeken tijdens deze opdracht. Ik ga de elementen analyseren en bekijken hoe ik deze onderdelen maak tot custom properties
* Denk aan elementen als:
  * Font sizes
  * Kleuren
  * Borders
  * Breedtes en/of hoogtes van elementen.
* Er wordt gekeken welke waardes nu vaak voorkomen in de code om hiervoor een custom propertie te creeeren. 

## Wat zijn custom properties?

* Dit is een manier van coderen die ervoor zorgt dat je dingen als kleur, fonts en andere specificaties niet hoeft te herhalen in je code. Dit heet ookwel DRY (Don't Repeat Yourself)

* Het is onder andere handig om je huisstijl kleuren te kunnen plaatsen. Er zijn veel grote bedrijven die een veel code bevatten en natuurlijk een huisstijl. Het is daarom handig dat deze code gemakkelijk al is gecreeerd. 

### Hoe pas je custom properties toe?
* Custom properties moeten in een `selector` staan. Dit zou je bijvoorbeeld in een body kunnen plaatsen, maar het kan ook lokaler zoals bij een button. 

## Wat is een var() element? 
`var()` is een element die definieert naar de custom properties. Je gaat dus als allereerst custom properties geven aan een body. Hieronder zie je een voorbeeld waarbij er in de `body` kleuren zijn gegeven die defineren naar de primaire en secundaire kleuren.

```css
body {
  --Primairy-color: #a24e34;
  --Secundairy-color: #01f3e6;
}
```
Wanneer je bijvoorbeeld de `--Primairy-color` wilt gebruiken, maak je gebruik van het `var()` element om duidelijk te maken dat er gerefereerd moet worden naar de gegeven kleuren die bij de `body` zijn genoemd. Je wil bijvoorbeeld een `button` de `--Primairy-color` geven. Dat gaat als volgt:

```css
button {
  color: var(--Primairy-color);
  border-radius: 2px;
}
```
Zoals je kan zien zorgt het `var()` element ervoor dat er terug wordt gerefereerd naar de gegeven kleur die behoort bij de `--Primairy-color`.

### Kort samengevat
Deze manier van uitwerking zorgt ervoor dat je de huisstijl (of living styleguide) elementen makkelijk kan implenmenteren in je eigen code en jezelf niet hoeft te herhalen. 



# Hoe werkt het?
Door bij een `parent` te gaan invullen welke onderdelen en elementen nodig zijn welke kleuren en fonts nodig zijn om de huisstijl gemakkelijker toepasbaar te maken. Denk bijvoorbeeld aan een `body` of een `HTML`

```css
body {
  --base-font-size: 16px;
  --modifier: 2;
  --font-size: var(--base-font-size) * var(--modifier);  
```

* Het hoeft verder niet in een globale parent, het kan ook specifieker. Wanneer je bijvoorbeeld in een `button` een bepaalde stijl wilt toepassen is dat ook mogelijk om hiervoor ook een stijl te maken. 

```css
button {
  --color: blue;
  --font-size: 18 px;
  --border-radius: 2px;
```

## Wat is belangrijk tijdens dit proces?
* Naamgeving! Zorg dat je eenheden een duidelijke naamgeving hebben. Wees specifiek en geef een logische en duidelijke naamgeving een een propertie. 
* heb dus speciefieke naamgeving. Hieronder zie je een goed voorbeeld van een juiste naamgeving.  
```css
body {
  --Primairy-color: white; 
  --Secundaire-color: black;
```

* En hier zie je een voorbeeld van een onduidelijke naamgeving.
```css
body {
  --white-color: white; 
  --black-color: black;
```
Je wilt de naamgeving van het element dus ook een naam geven die te maken heeft met de funtie die hij heeft in de huisstijl en voor de website. 

# Welke onderdelen van de living styleguide kunnen worden overgenomen?
er worden naar de volgende onderdelen gekeken: 
* Kleuren
* Typografie
* Buttons
* Buttons
* Iconen
* Logo's

## Kleuren
### Wat valt je op?
Er is een duidelijke selectie een kleuren gegeven in de living styleguide. Ik merkte voorheen dat het altijd erg onhandig is dat we elke keer moeten opzoeken over welke kleuren het gaan. Daarom vind ik deze opdracht over custom properties ook erg goed
### Wat zou je kunnen doen? 
Voor de kleuren kunnen we in de `html` parent de kleuren plaatsen, aangezien deze kleuren terug gaan komen in het gehele bestand. 

![Foto van de kleuren](https://i.imgur.com/HWGNfRr.png)

Hieronder zie je ook de huidige code die voor deze uiting wordt gebruikt

```css
<h3 class="colors-h3">Primaire kleuren</h3> 
      <div class="color-sample" style="background-color: #f7A100">
      <div class="color-sample" style="background-color: #FFFFFF;">
      <div class="color-sample" style="background-color: #0071B3;">
      <div class="color-sample" style="background-color: #333333;">

      <h3 class="colors-h3">Secundaire kleuren</h3>
      <div class="color-sample" style="background-color: #53241b">
      <div class="color-sample" style="background-color: #478bb3">
      <div class="color-sample" style="background-color: #f8c463">
      <div class="color-sample" style="background-color: #66ba96">

      <h3 class="colors-h3">Grijstinten</h3>
      <div class="color-sample" style="background-color: #EDEDED;">
      <div class="color-sample" style="background-color: #CCCCCC;">
      <div class="color-sample" style="background-color: #666666;">
      <div class="color-sample" style="background-color: #333333;">
```

#### Code
Wat zou dan een goede code zijn om van deze waardes custom properties te maken? 
* Allereerst heb ik op de naamgeving gelet. Aangezien elke sectie verschillende kleuren hebben kan je het een gemakkelijke naam geven. Dingen als `--primairy-color-orange`. Het ziet er als volgt uit:

```css
html {
    --primairy-color-orange: #F7A100;
    --primairy-color-white: #FFFFFF;
    --primairy-color-blue: #0071B3;
    --primairy-color-black: #333333;

    --secundairy-color-brown:#53241B;
    --secundairy-color-blue:#478BB3;
    --secundairy-color-yellow:#F8C463;
    --secundairy-color-brown:#66BA96;

    --grayscale-color-lightest-gray:#EDEDED;
    --grayscale-color-light-gray:#CCCCCC;
    --grayscale-color-gray:#666666;
    --grayscale-color-darkest-gray:#333333;

}
```
Wanneer je dan leuke extensions hebt, kan je ook gemakkelijk zien of het programma de kleuren juist genereerd. 

![Foto van de code](https://i.imgur.com/wmB3nGr.png)


## Typografie
Funda gebruikt als allereerst een font van Proxima Nova, maar dat is een `@font-face`.

### Wat valt je op?
* De headings en alle paragraven gebruiken eigenlijk standaard de kleur `#333333;`. Deze heb ik net behandeld toevallig. Het gaat namelijk over de primaire kleur. Dit geldt voor het `h1`, `h2`, `h3` en het `p` element. Hiervoor kan dus shorthand gebruikt worden. Wanneer ik de custom property wil implenmenteren, zie ik meteen een duidelijk overzicht van de kleuren.

![opties custom properties](https://i.imgur.com/rXvgNQd.png)

### Code
```css
body{
    font-family: "proxima-nova", Helvetica, sans-serif;
}

h1, h2, h3, h4, h5, h6, p {
    color: var(--primairy-color-black);
}
```
* Ik heb het gebruikte font van Funda ook ingevoegd in de body, aangezien die ook wordt gebruikt in het hele bestand. 

```css
@font-face {
    font-family: "proxima-nova";
    src: url("...\assets\fonts\ProximaNova-Regular.otf")format("opentype");
}

body {
    font-family: "proxima-nova", Helvetica, sans-serif;
}
```

## Buttons
### Wat valt je op? 
* Alle buttons hebben bijna geen `border-radius`
* Voor de rest verschilt het wel erg veel
  * Wel kan je gemakkelijk gebruik maken van primaire kleuren om er terug op te refereren via `var()`.
  * Je hoeft voor deze oplossing niet per se een custom propertie te maken, aangezien je gebruik kan maken van de parent van de buttons. 
* De elementen worden gecentreerd in de button.
```css
button {
    border-radius: 1px;
}
```
* Echter valt het op dat meerdere objecten gebruik maken van deze radius, dus je zou dan in de html een custom propertie maken hiervan en ook voor onderdelen als tables, foto's en tabs kunnen gebruiken. Dus hiervoor is een custom propertie gemaakt.

```css
html {
    --content-radius: 1px
}
```

Zo kan je de radius gemakkelijk gebruiken op anderen elementen, ook kan je bij twijfel de eenheid aanpassen bij de custom properties.

```css
button {
    border-radius: var(--content-radius);
}

img {
    border-radius: var(--content-radius);
}
```

* Wel kan ik binnen de `button` parent kijken hoe ik ervoor zorg dat de elementen gecentreerd zijn in het element, maar daarvoor moet ik het eerst bouwen.

# Bronnen
* [**mdn web docs** | css custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
* [**css-tricks | Complete guide to custom properties**](https://css-tricks.com/a-complete-guide-to-custom-properties/#h-why-care-about-css-custom-properties)