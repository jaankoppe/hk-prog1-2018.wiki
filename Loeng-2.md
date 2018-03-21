## Teemad
1. [Javascripti andmetüübid](#javascripti-andmetüübid)
2. [Graafikakontekst, Canvas element](#javascripti-graafikakontekst)
3. [Hiire asukoht](#hiire-asukoht)

## Javascripti andmetüübid
Javascriptil on järgmised andmetüübid:  
* [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - tekstiline väärtus, koodis jutumärkide vahel - "See on String", "10.80"
* [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - arvväärtus - 1, 3.14
* [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - true või false
* [Null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Null) - null väljendab seda, et muutuja ei viita ühelegi objektile.
* [Undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Undefined) - Kui muutuja on deklareeritud, kuid väärtust ei ole antud, siis selle muutuja väärtuseks on undefined
* [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Tavaline javascripti objekt koosneb võtme ja väärtuse paaridest, kus võti on String tüüpi ning väärtus võib olla mis iganes tüüpi.
* [Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) - on tavaline objekt, mida on võimalik "käivitada" või "välja kutsuda" (_callable)_  

### Tüübi kontrollimine
Andmetüübi kontrollimiseks on [typeof](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof) operaator.

```javascript
var types = ["tekst", 10, true, null, undefined, {}, [], Function];
for(var i = 0; i < types.length; i++) {
  console.log(types[i], "is type of " + typeof types[i]);
}
```

## Javascripti graafikakontekst
Graafika joonistamise eesmärk sellel kursusel on visuaalne tagasiside ning see aitab paremini aru saada sellest mida kood teeb.  
Samuti saab graafiliste näidete abil näidata kuidas siduda erinevaid valdkondi programmeerimisega (näiteks matemaatika, füüsika või graafiline disain)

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
### Kaare joonistamine
Kaare joonistamiseks on meetod `arc(x,y,r,sAngle,eAngle, cc)`.  
x - keskkoht x teljel  
y - keskkoht y teljel  
r - raadius  
sAngle - kaare alguse nurk radiaanides, kus väärtus 0 on "kella kolme suunas".  
eAngle - kaare lõpu nurk radiaanides.  
cc - ( counterclockwise - valikuline parameeter, vaikimisi false. kaare joonistamise suund )  

```javascript
// Ringi joonistamine kaare meetodil:

ctx.beginPath();
ctx.arc(100, 100, 50, 0, 2*Math.PI);
ctx.stroke();
```

eAngle väärtuse määramisel kasutan matemaatiliste arvutuste tegemiseks mõeldud objekti `Math`.  
Matemaatikast teame, et täisring on 360 kraadi. 360 kraadi = 6.28319 radiaani ehk 2 piid.  
Kui algus nurk sAngle on 0, siis ringi saamiseks peab lõpu nurk olema `2 * Math.PI`  

![](https://www.w3schools.com/tags/img_arc.gif)  
_[w3schools - HTML canvas arc() Method](https://www.w3schools.com/tags/canvas_arc.asp)_

### Teksti joonistamine
[Mozilla Developer Network - Drawing Text](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Drawing_text)

### Pildid
[Mozilla Developer Network - Using Images](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Using_images)

### Värvid
Kujundite värvimiseks on omadused `strokeStyle` ja `fillStyle`, millele saab omistada värvi väärtusi HEX, RGB või RGBA formaadis.  
Vaikimisi väärtus on must (#000000) Neid tuleks kasutada peale `beginPath()` -i.  
  
[Mozilla Developer Network - Applying styles and colors](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Applying_styles_and_colors)

```javascript
ctx.beginPath();
ctx.strokeStyle = "rgb(255,0,0)"; // punane ringjoon
ctx.fillStyle = "#00ff00"; // roheline täitevärv
ctx.arc(100, 100, 50, 0, 2*Math.PI);
ctx.stroke(); // joonistame ringjoone
ctx.fill(); // joonistame ringi koos värviga
```

## Hiire asukoht

Veebilehel kursori koordinaatide tuvastamiseks on hiirega seotud sündmuste ( [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent)) omadusteks `clientX` ja `clientY`, mis on relatiivne dokumendi ülevast vasakust servast.  
Kui tahame canvase suhtes hiire koordinaate, siis peame arvestama ka canvase asukohaga, mida saab teha kasutades meetodit `canvas.getBoundingClientRect()` mis tagastab objekti omadustega `x, y, width, height`.  

```javascript
// canvase asukoht
var canvasLocation = canvas.getBoundingClientRect();
// kui hiir liigub canvase peal, siis logitakse hiire x ja y koordinaat canvase suhtes.
canvas.addEventListener("mousemove", function(e) {
  hx = e.clientX - canvasPosition.x;
  hy = e.clientY - canvasPosition.y;
  console.log(hx, hy);
});
```