## Teemad
1. JSON
2. Serverist andmete pärimine
3. API integratsioon

### JSON

JSON e. JavaScript Object Notation on andmevahetuse formaat, mis järgib javascripti süntaksit ning seda on lihtne lugeda ja aru saada. Kasutada saab järgmiseid tüüpe:

* Objekt (Object)
* Massiiv (Array)
* Sõne (String)
* Number (Number)
* `true`, `false` ja `null`

### Serverist andmete pärimine

Veebirakendused kursuse raames tegite PHP-s ühe lihtsa API, mille poole pöördudes otsitakse andmebaasist tooted ning tagastatakse JSON kujul andmed. Puhtalt javascriptiga saab teha serveri päringut sellise klassi abil nagu [XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest).

```javascript
// alustuseks defineerima objekti, mis tegeleb kogu selle päringuga
// nagu koodist näha, kasutatakse igal pool objekti xhr meetodeid ja omadusi
var xhr = new XMLHttpRequest();

// onreadystatechange kuulab sündmust (eventlistener), kui xhr -i omadus readyState on muutunud.
// ning kui see muutub, siis käivitatakse see sama funktsioon, mis on omistatud onreadystatechange -ile.
xhr.onreadystatechange = function () {
    // kontrollime, et readyState oleks 4, mis tähendab edukat päringut ("done")
    // ning lisaks http staatusekoodi, et see oleks 200, mis tähendab "OK"
    // staatuskoodide spetsifikatsioon: https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html
    if (xhr.readyState == 4 && xhr.status == 200) {
        // kui kõik on korras, siis xhr objektil peaks olema omadus responseText, kus on serverilt saadud päringu sisu
        // see on teksti kujul, seepärast on allpool konsooli logitud esialgne server vastus
        console.log(xhr.responseText);
        // ning siis muudetud see javascripti objektiks
        var json = JSON.parse(xhr.responseText);
        console.log(json);
    }
}
// siin ütleme, mis meetodit kasutame, ning päringu sihtkoht.
xhr.open("GET", "http://tigu.hk.tlu.ee/~kairo.koik/loeng/26_04_2018/api.php", true);

// siin saadame päringu. Siin kohal peab arvestama, et see toimub asükroonselt,
// mis tähendab, et üleval olev funktsioon käivitub siis, kui serverilt on saadud vastus.
xhr.send();
```
Lisaks peab arvestama ka sellega, et olenevalt serveri seadistustest, võib vaja minna, et javascripti fail asuks sama domeeni peal, kuhu tehakse serveri päring. Näiteks localhost -ina kohalikus masinas tigule päringut teha ei õnnestunud.

[Staatuskoodide spetsifikatsioon](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)

### API integratsioon

Kõik suuremad teenusepakkujad ja ka paljud väiksemad võimaldavad info liikumist läbi liidese, mis tähendab, et teiste teenusepakkujate funktsionaalsust saab oma teenuse või veebilehel kasutada. Seda nii serveri poolel kui ka kliendi poolel. Kuna antud kursus tegeleb kliendipoolsete rakendustega, siis vaatame kuidas integreerida mõnda välist teenust enda veebilehele.

API on sisuliselt veebiserveris töötav serveripoolne rakendus, kuhu päringu esitamisel tehakse andmebaasi päring, ning kuvatakse mingil kujul vastusena tagasi.
Tüüpiliselt on API pakkujad tenusepakkujad, kuhu klient peab konto registreerima ning kui hästi, siis saab ka mingis mahus tasuta seda API -d kasutada. Sõltuvalt teenusepakkuja lahendusest genereeritakse konto loomisel ka liidese võti ( API key), mida peab päringu tegemisel kasutama, et vastust saada. Lisaks on ka API pakkjual huvi mõõta sinu kasutust ja raha küsida, kui tasuta piir saab ületatud.

Kasutame siin materjalis sellist API-d nagu [openweathermap](https://openweathermap.org/), millega saame pärida ilmateadet.

