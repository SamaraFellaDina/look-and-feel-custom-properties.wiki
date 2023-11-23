Inmiddels heb ik al gekeken hoe ik een aantal eenheden een custom property geef. Door middel van een ontwerp maken, kan ik uiteindelijk door middel van bouwen ook zien of er meer elementen zijn die een custom propertie kunnen gebruiken. Ik wil een schets maken die wordt gebasseerd op mijn huidige opdracht voor look-and-feel-coorparate-identity.

# Ontwerpen
Ik wil kijken hoe ik het precies wil gaan vormgeven. Ik wil het best simpel maken. Ik wil eigenlijk een aantal dingen proberen. 
* Ik wil `h1`,`h2` etc. gaan gebruiken
* Ik wil kijken naar het `<p>` element.
* Ik wil kijken hoe ik knoppen kan vormgeven. 
* En ik wil kijken hoe ik dingen als `<p>` & `<button>` wil gaan positioneren. 

Ik heb al aardig gekeken hoe de custom properties er per onderdeel er gaan uitzien, maar door het uiteindelijk te gaan bouwen kan ik meer dingen inzien. 

## Breakdowmschets
* Ik wil een pagina met:
  * verschillende headings
  * Platte tekst (het `<p>` element)
  * Een tekst met een kader
  * Het weergeven van de custom properties
Dit wil ik graag in mijn schets bouwen, om daarna goed te kijken door welke onderdelen het is ingedeeld. 

### De schets

![breakdownschets](https://i.imgur.com/9rTiUSZ.jpg)

#### Welke onderdelen kom je tegen in deze schets? 
* `<h1>` & `<h2>`
* `<p>`
* `<button>`
* `<div>`


# Bouwen
Uiteindelijk ben ik een website gaan bouwen en gaan testen op een eigen pagina. [De site over custom-properties kan je hier vinden](https://samarafelladina.github.io/look-and-feel-custom-properties/).

## Welke codes had ik eerder al geanalyseerd?
Ik had al bedacht hoe sommige code eruit zou zien. Ik had gekeken naar kleur en heb gekeken naar andere elementen die eventueel een custom propertie kunnen zijn. 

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





## HTML
Bij de html heb ik simpelweg alle code geimplenmenteerd. Ik heb het een beetje gemaakt zoals ik het in GitHub zou maken namelijk: headings gebruiken om vragen te beantwoorden. Daarom gebruik ik een variatie van `<h1>`,`<h2>`,`<h3>`. Ik heb uiteindelijk alles gemakkelijk onder elkaar weten te zetten, soms heb ik een `id` moeten gebruiken om specifieker te zijn. 

### de code
```html
<!DOCTYPE html>
<html lang="NL">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Custom properties</title>
    <link rel="stylesheet" href="styles.css">
</head>

<body>
    
    <h1>Hi! Welkom bij mijn custom properties!</h1>
    <h2>Wat is het doel van deze opdracht?</h2>
    <p> Met deze opdracht kijk ik welke custom properties er wellicht allemaal zijn om ze zo allemaal in te voegen voor mijn eigen huisstijl.</p>
    <button>Wow! ik ben een knop</button>
    <button id="alternative-button">Wauwie! nog een knop!</button>
    <h3>Waarvoor kan je custom properties gebruiken?</h3>
    <li>Voor fonts</li>
    <li>Voor kleuren</li>
    <li>Voor borders</li>
    <li>Voor breedtes en/of hoogtes</li>
    
    <div>
        <h3>Welke custom properties heb je verwerkt op deze site?</h3>
        <p>Ik heb tijdens dit onderzoek gekeken naar wat allemaal belangrijk is om te implenmenteren. Daarnaast was het ook een kwestie van basis elementen te maken en custom properties daarop in te voegen. Hieronder kan je zien welke code ik heb gebruikt voor de custom properties. Deze heb ik in de html parent gedaan.</p>
    
        <div id="custom-properties">
            <p>
                html {<br>
                --primairy-color-orange: #F7A100;<br>
                --primairy-color-white: #FFFFFF;<br>
                --primairy-color-blue: #0071B3;<br>
                --primairy-color-black: #333333;<br>
            
                --secundairy-color-brown:#53241B;<br>
                --secundairy-color-blue:#478BB3;<br>
                --secundairy-color-yellow:#F8C463;<br>
                --secundairy-color-brown:#66BA96;<br>
            
                --grayscale-color-lightest-gray:#EDEDED;<br>
                --grayscale-color-light-gray:#CCCCCC;<br>
                --grayscale-color-gray:#666666;<br>
                --grayscale-color-darkest-gray:#333333;<br>
            
                --content-radius: 3px;<br>
                --regular-text: 16px;<br>
                --fonts:"ProximaNova", sans-serif<br> 
            }
            </p>
    </div>
</body>
</html>
```

## CSS
Ik had bij de analysefase al een aantal custom properties kunnen maken, echter tijdens het maken van deze code merkte ik dat er meer eenheden bestaan waarbij dit van toepassing is. Wat kwam ik nog meer tegen?
* `border-radius`
  * Het viel me als allereerst op dat alle knoppen van Funda bijna geen `border-radius` hebben, alleen geldt dat niet alleen voor knoppen. Dit kan nameljik ook gelden voor foto's, forms, en divs. Dus je kon deze eenheid eerder beschouwen als een `--content-radius`, zelf vind ik dit een goede naamgeving aangezien het voor algemene content is. Daarom heb ik deze content property in de `html` parent geplaatst. Ik vernoemde eerder al dat deze content een strakke `border-radius` heeft, echter heeft het geen waarde van 0. Ik heb deze waarde op `3px` gezet, omdat het zo nog steeds strak lijkt maar een kleine radius heeft.

```css
html {
  --content-radius:3px;
}
```
* fonts
  * Logisch eigenlijk, je wilt dat het font + de fallback op een juiste manier wordt meimplenmenteerd. Daarom dacht ik tijdens het maken van de tekst van, waarom is dit eigenlijk geen custom property. Ik merkte namelijk tijdens het bouwen dat de `<button>` niet het juiste font kreeg, ondanks dat de `font-family` in de body zat. Daarom dacht ik dat het toch handig was om voor de `font-family` een custom property te maken voor dit soort gevallen. 

```css
html {
    --fonts:"ProximaNova", sans-serif;    
}
```
* font-size
  * Ook dacht ik dat het handig was om de grootte van de `<p>` waarde een custom property te geven, aangezien deze niet meteen werd opgenomen door het `<button>` element. Daarom leek het me handig om een element te maken voor "regular-text". Zo kan je ook gemakkelijk de grootte aanpassen van de algemene leesteskt van een website.
```css
html {
   --regular-text: 16px;
}
```
### De code
Hieronder kan je zien welke custom properties ik heb en hoe ik deze heb gebruikt in de rest van de tekst. 
```css
@font-face {
    font-family: "ProximaNova";
    src: url("../fonts/ProximaNova-Regular.otf");
  }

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

    --content-radius: 3px;
    --regular-text: 16px;
    --fonts:"ProximaNova", sans-serif;    
}



body {
    font-family: var(--fonts);
    margin: auto;
    margin-top: 5em;
    margin-left: 5em;
    margin-right: 5em;
    display: flex;
    flex-direction: column;
    justify-content: center;
}


h1, h2, h3, h4, h5, h6, p {
    color: var(--primairy-color-black);
    margin-block-start: 0.5em;
    margin-block-end: 0.8em;
}

h1 {
    border-bottom: var(--primairy-color-orange);
    border-bottom-style: solid;
    border-width: .3em;
    max-width: 500px;
}

p {
    max-width: 500px;
}

button {
    border-radius: var(--content-radius);
    background-color: var(--primairy-color-blue);
    text-align: center;
    border: none;
    padding: 1rem 1rem;
    font-family: var(--fonts);
    color: var(--primairy-color-white);
    max-width: 200px;
    margin-bottom: .5em;
}

#alternative-button {
    background-color: var(--primairy-color-orange);
}

div {
    background-color: var(--secundairy-color-yellow);
    padding: 2em;
    margin-block-start: 1em;
    max-width: 600px;
}

#custom-properties {
    background-color: var(--secundairy-color-blue);
}

#custom-properties p {
    color: var(--primairy-color-white);
    font-size: 18px;
}
```

## Vindt je dat je de code goed hebt onderbouwd?
Zelf vindt ik dat ik de code een goede naamgeving heb gegeven en dat ik het op een duidelijke manier heb georganiseerd. Ook heb ik gebruik gemaakt van shorthand code, om zo gemakkelijk een duidelijke structuur te houden. Echter heb ik me nog niet erg verdiept in een andere methode. 

### Wat is de DRY methode?
DRY (ookwel Don't Repeat Yourself). Wij hebben hier les in gehad, maar ik ga hier nog een keer een korte samenvatting plaatsen wat deze methode nou eigenlijk inhoud. En of ik deze methode goed heb toegepast in mijn eigen werk. 
* Maak gebruik van selector grouping. Dat geld als je voor meerdere elementen dezelfde properties gebruikt. 

```css
h1{
color: #008000;
font-family arial helvetica sans-serif;
}
h2{
color: #008000;
font-family arial helvetica sans-serif;
}
h3{
color: #008000;
font-family arial helvetica sans-serif;
}
h4{
color: #008000;
font-family arial helvetica sans-serif;
}
```
> Iewl dit wil je *niet*.

```css
h1, h2, h3, h4{
color: #008000;
font-family arial helvetica sans-serif;
}
```
> phew, veel beter en compacter.

* Verder maak je dan ook gebruik van shorthand. Hierbij zorg je dat dingen als een `padding` en een `margin` in een keer worden behandeld in een zin in plaats dat je steeds een nieuwe regel maakt. 
```css
div{
margin-top: 0px;
margin-right: 10px;
margin-bottom: 0px;
margin-left: 10px;
} 
```
>iewl dit wil je niet. 4 regels voor eigenlijk één property
```css
div{
margin:0px 10px 0px 10px;
}
```
>phew, dat scheelt al veel regels en moeite


#### Wat valt je op aan deze methode
* Ik heb deze methode al aardig onder de knie, alleen heb ik de termen selector grouping en shorthand door elkaar gehaald. Ik had namelijk nog misschien kunnen kijken of ik gebruik kon maken van shorthand in mijn code.

```css
body {
    font-family: var(--fonts);
    margin: auto;
    margin-top: 5em;
    margin-left: 5em;
    margin-right: 5em;
    display: flex;
    flex-direction: column;
    justify-content: center;
}
```

Dit is namelijk nu hoe ik de body had geschreven, ik had hier eigenlijk gebruik van shorthand kunnen maken. Ik heb dit uiteindelijk toch veranderd en versimpeld

```css
body {
    font-family: var(--fonts);
    margin: 5em 5em 5em 5em;
    display: flex;
    flex-direction: column;
    justify-content: center;
}
```

* Wel heb ik selector grouping goed onder de knie.
```css
h1, h2, h3, h4, h5, h6, p {
    color: var(--primairy-color-black);
    margin-block-start: 0.5em;
    margin-block-end: 0.8em;
}
```
## Naamgeving
### Vindt je dat je een goede naamgeving hebt gegeven aan elementen en custom properties?
* Ik denk dat ik goed heb nagedacht over de namen van de custom properties, er wordt juist gespecificeerd en wanneer je iets opzoekt krijg je een gemakkelijke selectie te zien in kleur bijvoorbeeld. En ik denk dat de naamgeving goed aanduidt waaroor de eenheid staat. 
* Ook hebben de `id`'s een goede naamgeving
  * In het Engels 
  * Zonder hoofdletters (Dat was in het begin nog lastig om eruit te laten😶)
  * Er worden geen spaties gebruikt, maar streepjes.

# Bronnen
* [Medium.com](https://medium.com/circuits-technical-talks/dry-css-9cbe3215af3d)

