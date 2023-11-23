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

## HTML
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
  
    </div>
</body>
</html>
```
## CSS
```css
@font-face {
    font-family: "ProximaNova";
    src: url("../assets/Fonts/ProximaNova-Regular.otf");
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
    --fonts:"ProximaNova", sans-serif

    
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

h1{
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


