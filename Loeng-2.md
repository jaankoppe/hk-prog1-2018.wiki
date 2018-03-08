## Teemad
1. [Javascripti andmetüübid](#javascripti-andmetüübid)
2. Graafikakontekst, Canvas element

## Javascripti andmetüübid
Javascriptil on järgmised andmetüübid:  
* [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - tekstiline väärtus, koodis jutumärkide vahel - "See on String", "10.80"
* [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - arvväärtus - 1, 3.14
* [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - true või false
* [Null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Null) - null väljendab seda, et muutuja ei viita ühelegi objektile.
* [Undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Undefined) - Kui muutuja on deklareeritud, kuid väärtust ei ole antud, siis selle muutuja väärtuseks on undefined
* [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Tavaline javascripti objekt koosneb võtme ja väärtuse paaridest, kus võti on String tüüpi ning väärtus võib olla mis iganes tüüpi.
* [Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) - on tavaline objekt, mida on võimalik "käivitada" või "välja kutsuda" (_callable)_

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

### Koordinaatsüsteem

Arvestades, et x-telg on horisontaalne ja y-telg vertikaalne, siis üldiselt arvutigraafikas ning ka canvasel on kahemõõtmelise koordinaatsüsteemi lähtekoht ülemine vasak punkt,  
kus x ja y väärtus on 0 ning ühik on 1 piksel, kusjuures **y väärtus kasvab alla poole**.  

![](https://mdn.mozillademos.org/files/224/Canvas_default_grid.png)  
_[Mozilla Developer Network - Drawing shapes with canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Drawing_shapes)_
  
### Ristküliku joonistamise näide

Järgmise sammuna, et saaksime graafikat canvasele joonistada, on meil vaja muutujana graafikakonteksti.  
Selle järel saame hakata kasutama **kontekstile kuuluvaid meetodeid**, et canvasele joonistada.
```javascript
var ctx = canvas.getContext("2d"); // 2D graafika, võimalus kasutada ka väärtust "webgl", mis joonistab kasutades graafikakaarti
ctx.fillRect(10,10,20,20); // joonistab ristküliku asukohta x:10, y:10, mille suurus on 20x20px.
```

### Joone joonistamine

Sirgete joonte joonistamiseks on meetodid `moveTo()` ja `lineTo()`.  
moveTo(x,y) paigutab mõtteliselt "pliiatsi" asukohta (x,y) ning lineTo(x,y) "tõmbab joone" alatest viimasest moveTo(x,y) asukohtast kuni lineTo(x,y) meetodis määratud asukohta (x,y).

```javascript
// Joonistab musta värvi ühe piksli paksuse joone diagonaalis vasakult ülevalt paremale alla nurka  
// (juhul kui canvase suurus on 500x300)
ctx.beginPath();
ctx.moveTo(0,0);
ctx.lineTo(500,300);
ctx.stroke();
```

### Põhilised joonistamise meetodid

moveTo(x,y) - 
lineTo(x,y) - 
fillRect(x,y,width,height) - 
arc(x,y,r,sAngle,eAngle) - Kaare joonistamiseks, x ja y on asukoht, r on raadius, ning sAngle ja eAngle on nurga

Joonistamine toimub järjestikku, see tähendab, et iga järgnev joonistamise käsklus joonistab eelmisele peale,  
mitte ei kustuta eelmist eest ära.  
Canvase kustutamiseks on eraldi meetod `ctx.clearRect(x,y,width,height)`