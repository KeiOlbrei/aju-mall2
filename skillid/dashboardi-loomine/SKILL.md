---
name: dashboardi-loomine
description: Tee või uuenda dashboardi või muud lehte, mis näitab andmeid (artifact, töölaud, ülevaade, jälgimisleht, tabel lehena). Kasuta alati, kui kasutaja ütleb „tee dashboard”, „tee leht, mis näitab …”, „tee ülevaade …”, „uuenda dashboardi”, „uuenda lehte”, „jälgi … seisu”, või kui sa ise hakkad tegema artifacti, kus on päris andmed. Kõigepealt tehakse leht valmis ja parandatakse seni, kuni see meeldib; siis kirjutatakse ajju skill, mille järgi leht edaspidi uueneb. Claude'i serverisse andmebaasi ei tehta; kui midagi on vaja meeles pidada, läheb see kasutaja enda dokumendihoidlasse (Google Drive, OneDrive vms). English: build or update a dashboard or data page.
---

# Dashboardi loomise skill

See skill ütleb, **kuidas** andmetega leht tehakse. Iga konkreetse lehe jaoks (näiteks
klientide teekond, müügid, projektid) teed **eraldi skilli**, mille järgi leht iga kord uuesti
tekib. Põhimõtted on Kei Olbrei omad: nii on tehtud tema osalejate dashboard, mida uuendatakse
iga hommik.

## Kolm reeglit

1. **Kõigepealt leht valmis, siis skill.** Tee leht, näita seda kasutajale ja paranda seni,
   kuni see talle meeldib. Alles siis kirjuta ajju skill `skillid/<lehe-nimi>/SKILL.md`: kõik,
   mis kokku lepiti, ja kust info tuleb. Edaspidi tekib leht ainult skilli järgi. Kui skilli
   pole, ei tea järgmine vestlus, teine AI ega hommikune automaatika, kuidas lehte uuendada.
2. **Info võetakse iga kord allikatest.** Kalender, postkast, pank, kõnede transkriptid, aju
   failid, tabelid: skill ütleb, millistest allikatest, ja need loetakse igal uuendusel uuesti.
   Ära kirjuta andmeid lehte käsitsi ega mälu järgi.
3. **Claude'i serverisse andmebaasi ei tehta.** Ära kasuta artifacti andmebaasi ega muud
   Claude'i poolset salvestust. Seal olevaid andmeid näeb ainult Claude, teine AI (ChatGPT jne)
   ei pääse ligi ja kolimine on keeruline. Kui midagi on vaja meeles pidada, mida allikatest
   iga kord uuesti ei saa (näiteks mida kasutaja vestluses ütles, otsused, kellele mis saadeti),
   läheb see **kasutaja enda dokumendihoidlasse**: Google Drive, OneDrive, Dropbox või muu koht,
   kuhu tal on ligipääs ja kuhu AI-l on ühendus. Kõige lihtsam on tabel (Google Sheet / Excel).

## Uue lehe tegemine

### 1. Küsi, üks küsimus korraga

Vaata enne aju läbi ja ära küsi seda, mis seal juba on.

- **Mis otsust või tegevust leht aitab?** Näiteks „kellega täna midagi teha”, „kes on maksmata”.
- **Kes lehte vaatab?** Ainult kasutaja ise või ka teised (kliendid, tiim, osalejad)? Kui teised,
  siis mida neile **ei** näidata (e-post, summad, märkused).
- **Millised allikad?** Kontrolli, millised ühendused (connectors) on olemas, ja ütle lihtsas
  keeles, mida igast allikast saab. Kui mõni vajalik ühendus puudub, ütle, kuidas see lisada.
- **Mida on vaja meeles pidada, mida allikad iga kord ei anna?** Kui midagi, siis kus: milline
  kaust kasutaja Drive'is (või mujal). Kui sellist kohta pole, paku Drive'i kausta ja küsi luba.
- **Kui tihti uuendada?** Käsitsi vestluses („uuenda dashboardi”) või ka automaatselt iga päev.

### 2. Tee leht

- Leht on üks HTML-fail. **Andmed on lehe sees** ühes plokis
  `<script type="application/json" id="andmed">[ … ]</script>` ja leht joonistab end sellest.
  Lehe kood ise andmeid ei hoia ega salvesta kuhugi.
- Andmed võta allikatest, mitte mälu järgi. Kui midagi puudub, jäta tühjaks ja ütle, kust see
  tulema peaks.
- Kui lehte näevad teised, ära näita neile seda, mida nad nägema ei pea. Näiteks ainult eesnimed
  vaikimisi ja nupp täisnimede jaoks.
- Avalda leht ja näita seda kasutajale.

### 3. Paranda, kuni meeldib

Küsi, mida juurde või ära. Tee muudatused ja **avalda samale aadressile**, mitte uue lingina.
Korda, kuni kasutaja ütleb, et leht on korras. Alles siis järgmine samm.

### 4. Kirjuta lehe skill ajju

Kui leht on korras, kirjuta skilli kõik, mis kokku lepiti. Fail `skillid/<lehe-nimi>/SKILL.md`. Selles on:

- **description:** millal skilli kasutada (laused, mida kasutaja ütleb: „uuenda …”, „kes on …”).
- **Kus mis on:** lehe aadress (iga avaldamine läheb samale aadressile), andmete koht (kaust
  ja failinimi), lehe mall.
- **Mis lehel on:** sektsioonid, järjekord, kujundus, mida teistele ei näidata.
- **Allikad ja nende tähendus.** Iga allika kohta: kust täpselt lugeda ja mida see tähendab.
  Näiteks: „pangas laekumine, mille selgituses on arve number → arve on makstud”; „kõne
  pealkirjaga Start → inimene alustas sel päeval”. Kirjuta ka, mida allikas **ei** tõesta.
- **Kuidas siduda:** kuidas sama inimene või asi eri allikates ära tunda (nimi, firma, arve nr).
  Kui allikad ja kasutaja jutt ei klapi, näita, mida allikad ütlevad, ja küsi enne kirjutamist.
- **Sammud:** võta eelmine seis → loe allikad → paranda seis → salvesta uus seis → ehita leht →
  avalda samale aadressile → lühike kokkuvõte.
- **Piirid:** mida ei tohi teha (näiteks e-kirju saata, pangas midagi muuta, faile kustutada).

Lisa skill aju `AGENTS.md` skillide tabelisse (üks rida: nimi ja millal kasutada), et iga AI selle leiaks.
Salvesta ajju ka lehe **mall** (sama fail tühja andmeplokiga `[]`), näiteks `lehed/<lehe-nimi>.html`.
Valmis lehte, kus on päris andmed, **ajju ei panda**, kui seal on isikuandmeid.

Näita skill kasutajale. Nüüd piisab lausest „uuenda dashboardi”.

### 5. Kontrolli

Proovi skilli: uuenda leht ainult skilli järgi. Ava leht ja vaata, kas kõik read on olemas ja
arvud klapivad allikatega. Ütle kasutajale, mida kontrollisid ja mida ei saanud kontrollida.

## Andmete hoidmine dokumendihoidlas

- **Üks tabel = üks rida asja kohta** (inimene, projekt, arve), esimene veerg on lühike id.
- Kui AI ühendus saab faili sisu muuta, uuenda sama faili. Kui ei saa (näiteks Google Drive'i
  ühendus saab ainult uusi faile teha), tee igal uuendusel **uus fail kuupäevaga**
  (`<nimi> YYYY-MM-DD`) samasse kausta. **Uusim fail on praegune seis.** Vanu ära kustuta ilma
  kasutaja loata.
- Isikuandmed (e-post, maksed) jäävad sinna ja lehe sisse, mitte aju faili ega avalikku kohta.
- Kuna andmed on kasutaja enda kaustas, saab sama tööd teha ka teine AI: loeb tabelit, teeb
  sama skilli järgi.

## Automaatne uuendus

Kui kasutaja tahab iga päev uut seisu, tee ajastatud ülesanne, mille tekst on lühike:
„loe ja järgi skilli `skillid/<lehe-nimi>/SKILL.md`”. Kõik juhised on skillis, mitte ülesande
tekstis, et muudatus tuleks teha ainult ühes kohas. Ütle kasutajale, millised ühendused peavad
ülesande juures olemas olema, ja et esimene käivitus näitab, kas need töötavad.

## Ära tee

- Ära kirjuta skilli enne, kui kasutaja on lehega rahul. Pärast seda ära uuenda lehte skillist mööda.
- Ära kasuta artifacti andmebaasi ega muud Claude'i serveri salvestust.
- Ära mõtle andmeid välja. Kui allikas ei ütle selgelt, jäta lahter tühjaks.
- Ära avalda iga uuendust uue lingina.
