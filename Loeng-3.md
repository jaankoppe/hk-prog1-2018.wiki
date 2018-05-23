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

Mängudes kehtib selline üldine loogika koodi struktureerimisel, kus luuakse vähemalt 3 põhifunktsiooni:
1. setup()
2. update()
3. draw()

#### setup()

Luuakse mängu algfaas, siinkohal võib näites laadida kõik graafika, helid jms. Seadistada muutujate algväärtused. Vajadusel näidata kasutajale menüüd.

#### update()

Siin tuleks teha ära kõik vajalikud arvutused, mille abil saaks joonistada mängule pilti. Näiteks kui mängul on aeg, siis siin arvutada järele jäänud aega vms. Kui mängus on AI, siis tema loogika võiks käia läbi selle funktsiooni.

#### draw()

Selles funktsioonis peaks olema kõik joonistamisega seotud tegevused, ehk canvasele graafika joonistamisega. See funktsioon võib ka töötada läbi requestAnimationFrame-i.

#### OOP

Kui järgida OOP põhimõtteid, siis saab näiteks tekitada klassi, millel on arvutamiseks ja joonistamiseks mõeldud meetodid endal küljes ning hiljem nendes peamistes funktsioonides need omakorda välja kutsuda.

OOP puhul tulekski kõik asjad klassidesse, näiteks mängu puhul võib mäng ise olla klass:

```javascript
class Game {
  constructor() {
    this.gameObjects = [];
    this.draw = this.draw.bind(this);
    this.setup();
  }

  setup() {
    this.draw();
  }

  update() {
  
  }

  draw() {
    this.update();
    // Pseudokood - lisada kõik mänguobjektid massiivi ning need joonistada.
    for(var i = 0; i < this.gameObjects.length; i++) {
      this.gameObjects[i].draw();
    }
    requestAnimationFrame(this.draw);
  }
}

var game = new Game(); // või kui mänguobjekti omadustele pole vaja ligi pääseda, siis võib ka lihtsalt: new Game();
```

Siinkohal ei toonud näidet sellekohta, missugune võiks olla see gameObjects massiivi sees peituv objekt, kuid oleme teinud näited ( vaata OOP loengu koodinäiteid).