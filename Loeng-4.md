## Teemad

1. [Objektorienteeritud programmeerimine Javascriptis](#objektiorienteeritud-programmeerimine-javascriptis)

## Objektorienteeritud programmeerimine Javascriptis

Sisuliselt on objektorienteeritus see, kuidas kirjeldatakse erinevad koodiosad ning kuidas tekitatakse nende vahel seosed ja struktuur. See aitab koodibaasi suurenemisel selles paremini navigeerida ja aru saada mis toimub.

### Klass

On defineeritud selline märksõna nagu `class`, millega kirjeldatakse ära objekti struktuur. Javascriptis on klass sisuliselt funktsioon, mille abil saab luua uusi objekte, milledel on klassis määratud omadused juba olemas.

```javascript
class Ruut {
  // konstruktori meetodi parameetrid on hiljem objekti loomisel klassi argumendid,
  // mille abil saab luua juba vastavate väärtustega objektid (all poole Objekti alapeatükis näide)
  constructor(x,y,side) {
    this.x = x;
    this.y = y;
    this.side = side;
    this.joonista(); // konstruktoris olev kood kutsutakse välja kohe objekti loomisel
  }
  joonista() {
    ctx.fillRect(this.x, this.y, this.side, this.side);
  }
}
```
### Objekt

Objekt on OOP kontekstis klassi abil loodud objekt, millel on vastavad omadused.

```javascript
var ruut = new Ruut(10, 20, 50); // ruut.x = 10, ruut.y = 20, ruut.side = 50;
```

### Põlvnemine

Kui rakendus läheb keerulisemaks, siis võib tekkida vajadus muuta objektide struktuuri, et vältida korduvat koodi, mis põhjustab selle, et millegi muutmiseks peab mitmest kohast sama koodi muutma.

Eelnevalt me tegime klassi Ruut, kuid saame minna veel üldisemaks, tehes näiteks klassi Kujund, millele anname kõik omadused, mis kehtivad kõikidele kujunditele (näiteks koordinaadid)

```javascript

class Kujund {
  constructor(x, y) {
    this.x = x;
    this.y = y;
  }
}

class Ruut extends Kujund {
  constructor(x,y,side) {
    super(x,y); // käivitatakse Kujundi konstruktor (this.x = x, this.y = y)
    this.side = side;
  }
  ...
}
```
