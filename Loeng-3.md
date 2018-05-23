## Teemad

1. Animatsioonid
2. Mänguloogika

### Animatsioonid

Veebis canvase peal animatsioonide loomiseks peab graafikakontekstis olevat pilti vahetama. Nagu videote puhul, koosneb see kaadritest, ehk siis piltidest, mille kiirel vajetumisel tekib animatsioon.
Javascriptil on olemas selline funktsioon nagu `requestAnimationFrame`, mis võtab vastu üghe atribuudi mille väärtuseks on funktsioon, mida veebilehitseja proovib 60 korda sekundis käivitada.

```javascript
var ruut = {x: 10,y: 10,w: 20,h: 20} // ruudu defineerimine andmetena (asukoht, laius, kõrgus)
function arvuta() {
  ruut.x += 10; // suurendame ruudu x koordinaati
}

function joonista() {
  arvuta(); // enne joonistamist arvutame uue ruudu asukoha ( ruut.x += 10 ) 
  ctx.clearRect(0, 0, canvas.width, canvas.height); // canvase tühjendamine enne uue "kaadri" joonistamist
  ctx.fillRect(ruut.x, ruut.y, ruut.w, ruut.h); // joonistame ruudu vastavalt tema andmetele
  requestAnimationFrame(joonista); // kutsub välja uuesti joonista() funktsiooni.
}

joonista(); // esmakordne joonista funktsiooni väljakutsumine
```

### Mänguloogika