## **Teemad:**
* Alustalade kordamine
* Javascripti süntaks
  * [muutuja](#muutuja)
  * [massiiv](#massiiv)
  * [for tsükkel](#tsükkel)
  * [funktsioon](#funktsioon)
* browseri console ning sinna logimine
* HTML elemendiga manipuleerimine
  * väärtuse (_value_) ja elemendi sisu(_innerHTML_) tagastamine ja muutmine
  * uue elemendi loomine
  * elemendi lisamine teise elemendi sisse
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