## **Teemad:**
* [Mis on Javascript](#mis-on-javascript)
* [Javascript browseris](#javascript-browseris)
* [browseri konsool ning sinna logimine](#browseri-konsool)
* [Javascripti süntaks](#javascripti-süntaks)
  * [muutuja](#muutuja)
  * [massiiv](#massiiv)
  * [for tsükkel](#tsükkel)
  * [funktsioon](#funktsioon)
  * [objekt](#objekt)
* [HTML manipuleerimine](#html-manipuleerimine)
  * väärtuse (_value_) ja elemendi sisu(_innerHTML_) tagastamine ja muutmine
  * uue elemendi loomine
  * elemendi lisamine teise elemendi sisse
* [Versioonihaldus](#versioonihaldus)

## Mis on Javascript
Javascript on skriptikeel, mis algselt loodi veebilehtedele interaktiivsuse lisamiseks. Praeguseks on see täisfunktsionaalne programmeerimiskeel.
Kasutusalad:
* Eesrakendused (frontend)
* Tagarakendused (backend) - [Node.js](https://nodejs.org/en/)
* Andmebaasi süntaks - [MongoDB](https://www.mongodb.com/)
* Töölauarakendused - [Electron](https://electronjs.org/)
* Robootika - [JohnnyFive](http://johnny-five.io/)

Sellel kursusel keskendume pigem üldistele programmeerimise põhimõtetele ning seda läbi browseripõhiste eesrakenduste.

[Wikipedia](https://en.wikipedia.org/wiki/JavaScript)  
[Javascript Basics | MDN](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/JavaScript_basics)  
[Javascript Building Blocks](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks)  

## Javascript browseris
Javascripti kasutamiseks tuleb lisada HTML faili <script> element. Üks võimalus on selle elemendi sisse otse skripti kirjutada, teine võimalus on kasutada eraldi javascripti faili mis on lisatud sama elemendi kaudu kuid millele on lisatud _src_ atribuut: `<script src="skript.js">`

Järgmises viites on kõik täpsemalt lahti seletatud:
[How To Add JavaScript to HTML](https://www.digitalocean.com/community/tutorials/how-to-add-javascript-to-html)

Javascripti tüüpiline keskkond (_environment_) on browser, kus on defineeritud `window` objekt, mille kaudu saab ligi kõikidele browseri omadustele ja meetoditele, mida saame javascripti abil kasutada, et luua interaktiivsust veebilehel.

## Browseri konsool
Browseri Developer Tools on veebiarendajatele väga oluline tööriist, mis aitavad väga palju veebiarendusele kaasa. Seal on palju kasulikke omadusi, kuid selle aine raames on kõige olulisem "Console" aken.  
Selles aknas saame me kirjutada aktiivse HTML dokumendi sisse javascripti koodi ning vastupidi saame selles HTML failis oleva koodi kaudu logida sinna konsooli tagasi.

```javascript
console.log("tere"); // logib konsooli aknasse: tere
```
[How To Use the JavaScript Developer Console](https://www.digitalocean.com/community/tutorials/how-to-use-the-javascript-developer-console)

## Javascripti süntaks

[ Understanding Syntax and Code Structure in JavaScript](https://www.digitalocean.com/community/tutorials/understanding-syntax-and-code-structure-in-javascript)

### Kommentaar

Kommentaarid on koodiosad, mis on mõeldud inimestele, ning arvuti jätab need osad vahele. Kommentaarid on kasulikud koodi dokumenteerimiseks, et hiljem koodi juurde tagasitulles on lihtsam aru saada mida konkreetne koodiosa teeb.
```javascript
// Üherealine kommentaar

/*
Kommentaari plokk
*/
```
### Muutuja
Muutujate defineerimiseks kasutatakse kolme erinevat märksõna (_keyword_): `var`, `let` ja `const`  
`var` ja `let` kasutatakse selliste muutujate defineerimiseks mida saab muuta.  
`const` on tegelikult konstant, ning ei ole muutuv, seega tegelikult ei saa teda nimetada kui muutujat, kuid antud juhendis on see parim koht selle välja toomiseks. Konstandi väärtust **muuta ei saa**
```javascript
var arv1 = 1; // funktsiooni skoobiga muutuja (function scope)
let arv2 = 2; // plokk skoobiga muutuja (block scope)
const PI = 3.14; // konstanti ei saa muuta peale selle defineerimist. Konstant on samuti plokk skoobiga  

```
Järgnevas viites on hästi ära seletatud funktsiooni skoobi ja plokk skoobi erinevused:  
[function scope vs. block scope](https://edgecoders.com/function-scopes-and-block-scopes-in-javascript-25bbd7f293d7)

### Massiiv
Massiiv ehk Array on javascriptis loend, mis võib korraga sisaldada kõiki teisi tüüpi andmeid. Tüüpiliselt lisatakse loendisse sarnaseid või sama tüübiga andmeid, mida siis tsükliga läbi käiakse. Massiivi lisatud andmed on massiivi liikmed, ning nende väärtused saab tagastada kasutades **indeksit**, mis hakkavad pihta 0 -st,
```javascript
var massiiv = ["üks", "kaks", "kolm"];
console.log(massiiv[0]); // "üks"
```
### Tsükkel

Kuvame `for` tsükli abil massiivi sisu. Kuna massiivi loendamine hakkab nullist, siis et kogu massiivi sisu tagastada, peame tsüklit alustama 0-st ning ning tsükkel peab käima seni, kuni indeks on väiksem kui massiivi suurus (`i < massiiv.length`)  
Tsüklit saab kasutada ka _string_'ide puhul, sellisel juhul käsitletakse indeksit kui ühte tähemärki.

```javascript
var massiiv = ["üks", "kaks", "kolm"];
console.log(massiiv.length); // 3
for(var i = 0; i < massiiv.length; i++) {
    console.log(massiiv[i]);
}

üks  
kaks  
kolm 

// Tekstiga näide
var tekst = "123";
for(var i = 0; i < tekst.length; i++) {
    console.log(tekst[i]);
}

1
2
3
```

### Funktsioon
Funktsioon on jupp koodi, mis on üldiselt mõeldud korduvaks kasutamiseks, et vältida koodi kordumist. Funktsioonile saab kaasa anda parameetreid ning funktsioon saab ka tagastada väärtuse.
```javascript
var pindala = function(a,b) {
  return a*b;
}

var s = pindala(10,5);
console.log(c); //50
```
### Objekt
Esimeses loengus objektidest ei rääkinud palju, kuid seletan selle siin ära, sest ülejäänud osad on ka siin, siis on kõik ühes kohas.

Tavaline lihtne objekt defineeritakse loogeliste sulgude abil: `{}`. Objektide eripära on see, et talle saab anda omadusi, mis võivad olla ükskõik mis tüüpi andmed. Näiteks kui me tahame palli kuvada ekraanil, siis meil on vaja teada palli asukohta ehk x ja y väärtust, ning palli suurust, ehk siis selle raadius. See tähendab, et meil on vaja minimaalselt kolme väärtust.
```javascript
var pall = {};
pall.x = 10;
pall.y = 10;
pall.r = 20;

// teine viis on objekti loomisel kohe omaduste määramine:
var pall = {
  x: 10,
  y: 10,
  r: 20
};


```

## HTML manipuleerimine
HTML dokument sisaldab tervet veebilehte, mis kasutajale nähtaval on ning javascripti abiga saab seda kõike muuta.  
Selleks on selline globaalne muutuja nagu `document`, mille kaudu seda javascripti koodiga teha saame.

Esimene asjana proovime salvestada HTML elemendi muutujasse. Oletame, et meil on selline element:
```html
<h1 id="pealkiri"></h1>
```
Selleks on järgmine käsklus:
```javascript
var pealkiri = document.getElementById("pealkiri");
```
Nüüd on meil see HTML element muutujana olemas. Kui nüüd konsooli kirjutada see muutuja:  
`> pealkiri`
Siis konsool tagastab selle elemendi:  
`<   <h1 id="pealkiri"></h1>`

See ei anna meile eriti lisainfot selle elemendi kohta. Igal elemendil on vaikimisi väga palju omadusi. Üks nipp kuidas konsooli tagastada element sellisel kujul, et näha kõiki neid omadusi, on tagastada massiiv, mille üks liige on see sama element:  

`> [pealkiri]`

![](http://tigu.hk.tlu.ee/~jaan.koppe/img/html-element-konsool.png)  
_Noolte peale vajutades, avaneb selline pilt._  

Elemendi sisu omaduseks on `innerHTML` - elemendi avaneva ja lõppeva tag-i vahepeal ( `<h1>sisu</h1>` )
```javascript
console.log(pealkiri.innerHTML); // ""
pealkiri.innerHTML = "See on pealkiri";
console.log(pealkiri); // <h1 id="pealkiri">See on pealkiri</h1>
console.log(pealkiri.innerHTML); // "See on pealkiri"

/*
innerHTML nagu nimigi ütleb, on elemendi "sisemine HTML", ehk siis selles elemendis olev html kood,  
mis omakorda tähendab seda, et sellisel moel saab lisada otse ka HTML-i, mitte ainult tavalist teksti
*/

pealkiri.innerHMTL = '<a href="#">See on lingiga pealkiri</a>';
/*
Jälgige jutumärkide kasutust - välimised on ühekordsed ('') ning sisemised on kahekordsed ("")
*/
```
Viimane asi mis tegime, oli koodi abil uue elemendi loomine kasutades `document.createElement()` meetodit.  
```javascript
var link = document.createElement("a"); // Loome uue tühja lingi elemendi ning lisame selle muutujasse 'link'
link.innerHTML = "See on link"; // Anname lingile teksti, et see oleks visuaalselt nähtav
link.href = "#"; // anname elemendile aadressi, ilma href omaduseta, ei oleks a element link.

document.body.appendChild(link); // lisame selle lingi HTML dokumenti.
```

## Versioonihaldus

Loengus proovisime läbi kõige lihtsama variandi kuidas versioonihaldust teha ning natuke püüdsin ka rääkida, miks see parem on kui lihtsalt FTP kaudu faile edasi-tagasi liigutada.

Git ei ole lihtsalt alternatiiv FTP -le, sest FTP on File Transfer Protocol, ehk protokoll, mis on mõeldud nagu nimigi ütleb, failide edastamiseks. Git on aga versioonihaldus ning lisaks failide edastamise, salvestab kogu ajaloo ning võimaldab nendesse punktidesse tagasi minna. See annab võimaluse töötada meeskonnaga korraga ühe ja sama koodiga korraga nii, et ei tekiks suurt segadust.

Veebiagentuurid ja ka teised tarkvaraarendusega tegelevad ettevõtted kasutavad kõik oma töövoos mingisugust versioonihaldussüsteemi, sellepärast peab ka selle selgeks saama.

Lisan ühe viite, kus seletatakse lihtsalt ja samm-sammult analoogselt loengus tehtule:
[Getting Started with Git](https://www.taniarascia.com/getting-started-with-git/)

Ametlik GIT-i veebileht: [https://git-scm.com/](https://git-scm.com/)