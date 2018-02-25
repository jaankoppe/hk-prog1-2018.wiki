## **Teemad:**
* [Javascript browseris](#javascript-browseris)
* [Javascripti süntaks](#javascripti-süntaks)
  * [muutuja](#muutuja)
  * [massiiv](#massiiv)
  * [for tsükkel](#tsükkel)
  * [funktsioon](#funktsioon)
* browseri console ning sinna logimine
* HTML elemendiga manipuleerimine
  * väärtuse (_value_) ja elemendi sisu(_innerHTML_) tagastamine ja muutmine
  * uue elemendi loomine
  * elemendi lisamine teise elemendi sisse

## Javascript browseris
Javascripti kasutamiseks tuleb lisada HTML faili <script> element. Üks võimalus on selle elemendi sisse otse skripti kirjutada, teine võimalus on kasutada eraldi javascripti faili mis on lisatud sama elemendi kaudu kuid millele on lisatud _src_ atribuut: `<script src="skript.js">`

Järgmises viites on kõik täpsemalt lahti seletatud:
[How To Add JavaScript to HTML](https://www.digitalocean.com/community/tutorials/how-to-add-javascript-to-html)

Javascripti tüüpiline keskkond (_environment_) on browser, kus on defineeritud `window` objekt, mille kaudu saab ligi kõikidele browseri omadustele ja meetoditele, mida saame javascripti abil kasutada, et luua interaktiivsust veebilehel.

## Javascripti süntaks
[ Understanding Syntax and Code Structure in JavaScript](https://www.digitalocean.com/community/tutorials/understanding-syntax-and-code-structure-in-javascript)

### Kommentaar
```javascript
// Üherealine kommentaar

/*
Kommentaari plokk
*/
```
### Muutuja
```javascript
var arv1 = 1; // funktsiooni skoobiga muutuja (function scope)
let arv2 = 2; // plokk skoobiga muutuja (block scope)
const PI = 3.14; // konstanti ei saa muuta peale selle defineerimist
```
### Massiiv
```javascript
var massiiv = [];
```
### Tsükkel

Kuvame `for` tsükli abil massiivi sisu

```javascript
for(var i = 0; i < massiiv.length; i++) {
    console.log(massiiv[i]);
}
```
### Funktsioon
```javascript

```