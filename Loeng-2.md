## Teemad
1. [Javascripti andmetüübid](#javascripti-andmetüübid)
2. Graafikakontekst, Canvas element

## Javascripti andmetüübid
Javascriptil on järgmised andmetüübid:  
* String - tekstiline väärtus, koodis jutumärkide vahel - "See on String", "10.80"
* Number - arvväärtus - 1, 3.14
* Boolean - true või false
* Null - null väljendab seda, et muutuja ei viita ühelegi objektile.
* Undefined - Kui muutuja on deklareeritud, kuid väärtust ei ole antud, siis selle muutuja väärtuseks on undefined
* Object - Tavaline javascripti objekt koosneb võtme ja väärtuse paaridest, kus võti on String tüüpi ning väärtus võib olla mis iganes tüüpi.
* Function - on tavaline objekt, mida on võimalik "käivitada" või "välja kutsuda" (_callable)_

## Javascripti graafikakontekst
Graafika joonistamiseks on selline HTML element nagu `<canvas>`.

```html
<style>
#canvas {
  border: 1px solid #000000; /* lisame piirjoone, et joonistusala oleks nähtav */
}
</style>
<canvas id="canvas" width="500" height="300"></canvas>
```
Atribuudid width ja height määravad canvase suuruse pikslites.  
Canvase suurust saab muuta ka javascripti abil:
```javascript
var canvas = document.getElementById("canvas");
canvas.width = 500;
canvas.height = 300;
```
Kui canvase suurust muuta CSS-i kaudu, siis muutub canvas ainult visuaalselt, kuid resolutsioon jääb samaks.  
  
Järgmise sammuna, et saaksime graafikat canvasele joonistada, on meil vaja muutujana graafikakonteksti.  
Selle järel saame hakata kasutama kontekstile kuuluvaid meetodeid, et canvasele joonistada.
```javascript
var ctx = canvas.getContext("2d");
ctx.fillRect(10,10,20,20); // joonistab ristküliku asukohta x:10, y:10, mille suurus on 20x20px.
```