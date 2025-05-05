# Sovelluksen rakenne

Sovellus on **Pyhton 3.12** -versiolla kirjoitettu **PySide6**-sovellus. Se on muutettu ajettavaksi tiedostoksi **PyInstaller**-ohjelmalla ja siitä on tehty **NSIS**-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositoriioon. Mukana ovat myös PyInstallerin ja NSIS:n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

| Tiedosto tai hakemisto | Käyttötarkoitus |
|---|---|
`administrative.py` | Varsinainen ohjelma
`administrative_ui.py` | Sovelluksen käyttöliittymä Python-muodossa
`administrative.ui` | Sovelluksen käyttöliittymä QtDesigner-muodossa
`aboutDialog_ui.py` | Tietoja ohjelmasta -dialogin käyttöliittymä Python-muodossa
`aboutDialog.ui` | Tietoja ohjelmasta -dialogin käyttöliittymä QtDesigner-muodossa
`settingsDialog_ui.py` | Asetusdialogin käyttöliittymä Python-muodossa
`settingsDialog.ui` | Asetusdialogin käyttöliittymä QtDesigner-muodossa
`settings.json` | Tietokantayhteyden asetukset
`lendingModules` | Hakemistossa on sovelluksen käyttämät Python-moduulit


## Moduulit
Sovellusta varten on luotu moduulit, joita käytetään sekä asiakas- että hallintasovelluksessa. Moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus |
|---|---|
`dbOperations.py` | Tietokantaoperaatiot: haku, lisäys, päivitys ja poisto
`cipher.py` | Tietokantayhteyden salasanan salaus ja purkaminen

## Tarvittavat kirjastot
Sovellus käyttää PySide6:n kirjastoja käyttöliittymän tuottamiseen. Tietokantaoperaatioissa käytetään Psycopg2-kirjastoa ja salauksessa cryptography-kirjastoa. Tarkemmat tiedot ilmenevät `requirements.txt` tiedostosta.

## Toimenpiteet repositorion kloonaamisen jälkeen
Kun repositorio on kloonattu tai siitä on luotu fork, tehdään ohjelmointiympäristön vaatimat asetukset. Sovellus on kirjoitettu `Python 3.12.3`-versiolla. Sitä varten luodaan virtuaaliympäristö komennolla `python -m venv venv`. Jos koneessa on asennettuna oikea python versio, riittää, että virtuaaliympäristö aktivoidaan komennolla `./Activate.ps1` hakemistosssa `venv\scipts`. Jos koneessa on useampia Python-versioita virtuaaliympäristö luodaan komennolla `py -3.12 -m venv venv`. Virtuaali ympäristön aktivoinnin jälkeen on syytä varmistaa tilariviltä, että Visual Studio Code on ottanut tämän tulkin käyttöön. Jos aktivointi ei onnistu puuttuvien oikeuksien takia, suorita pääkäyttäjänä **Powershell**-komento `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`, joka mahdollistaa paikallisesti tallennettujen PowerShell-skriptien suorittamisen. 

Kun virtuaaliympäristö on luotu ja otettu käyttöön, asennetaan tarvittavat kirjastot komennolla `pip install -r requirements.txt`. Sovelluksen toiminta testataan suorittamalla `administrative.py`.

# Sovelluksen muuttaminen ajettavaksi tiedostoksi
Sovellusta voidaan käyttää suoraan lähdekoodista Python-tulkin avulla. Jakelua varten se kannattaa kuitenkin muuttaa ajettavaksi tiedostoksi. Muunnos tehdään **PyInstaller**-ohjelmalla. Ohjelma asennetaan komennolla `pip install -U pyinstaller`. Qt-sovelluksen pääohjelma esikäännetään, jolloin luodaan tarvittavat hakemistot ja konfiguraatiotiedosto tulevia käännöksiä varten. `administrative.py` käännetään komennolla `pyinstaller administrative.py`.

Esikäännös luo kansiot `dist` ja `build`, johon sovellus käännetään. Myöhempiä käännöksiä varten luodaan `.spec`-tiedosto. Seuraavassa esimerkissä on `administrative.spec`-tiedoston sisältö:

```spec
# -*- mode: python ; coding: utf-8 -*-


a = Analysis(
    ['administrative.py'],
    pathex=[],
    binaries=[],
    datas=[],
    hiddenimports=[],
    hookspath=[],
    hooksconfig={},
    runtime_hooks=[],
    excludes=[],
    noarchive=False,
    optimize=0,
)
pyz = PYZ(a.pure)

exe = EXE(
    pyz,
    a.scripts,
    [],
    exclude_binaries=True,
    name='administrative',
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=True,
    console=True,
    disable_windowed_traceback=False,
    argv_emulation=False,
    target_arch=None,
    codesign_identity=None,
    entitlements_file=None,
)
coll = COLLECT(
    exe,
    a.binaries,
    a.datas,
    strip=False,
    upx=True,
    upx_exclude=[],
    name='administrative',
)
```
Konfiguraatiotiedostossa olevaan `datas`-listaan lisätään tarvittavat lisätiedostot, kuten asetustiedostot jne. Tiedostota saadaan myös poistettua Python-konsoli lopullisesta versiosta.

### Tiedostojen lisääminen asennuspakettiin

Seuraavassa kuvassa näkyy pyinstallerin luoma `dist`-hakemisto resurssien hallinasta katsottuna. Sovelluksen vaatimat kirjasto ja moduulit on pakattu `_internal`-kansioon `.pyd`-muodossa. Sovelluksen koodi on käännetty `.exe`-tiedostoksi `administrative.exe`. Asetustiedosto `settings.json` on luotu sovelluksesta käsin. Se olisi voitu myös kopoidan käännöksen yhteydessä lisäämällä `datas=[]`-listaan tiedoston nimi ja suhteellinen polku suhteessa `.exe`-tiedostoon. Nimi ja polku määritellään monikkona (tuple), esim. `datas=[('settings.json', '.')],`.

PyInstaller-ohjelman dokumentaation mukaan resurssit, kuten kuva- ja äänitiedostot kannattaa tallentaa saman nimiseen kansioon, kuin mitä lähdekoodissa on käytetty. Esim. `noPicture.png`, joka sijaitsee repositorion `uiPictures`-kansiossa voidaan kopioida sovelukseen seuraavalla monikolla `('uiPictures\noPicture.png', 'uipictures')`. Jokerimerkkien avulla voidaan kopioida kaikki tietyn tyyppiset tiedostot, esim. png-kuvatiedostot, `('uiPictures\*.png', 'uipictures')`. PyInstallerissa voidaan käyttää hakemistoerottimena sekä Windowsin `\`-merkkiä että muissa käyttöjärjestelmissä `/`-merkkiä. Huomaa, että nykyisin `\` on myös erikoismerkkien tunniste (escape character), joloin kenoviiva on `\\`. Tämä saattaa aiheutta ongelmia käännöksen suorittamisessa, joten kannataa käyttää kauttaviivaa `/`.

Sovellus ei kuitenkaan aina osaa hakea tiedostoja `_internal`-kansiosta. Autolainaussovelluksen kuva- ja äänikansiot kopioidaan ennen lopullista jakelupaketin tekoa sovelluksen kansioon, joka on hallintasovelluksessa `dist\administrative`. Myös `settings.json`-tiedoston voi kopioida, jolloin sovelluksella on oletusarvot sisältävä asetustiedosto valmiina.

# Asennusohjelman rakentaminen
Sovelluksen asentaminen tapahtuu **NSIS**-ohjelman avulla. Repostioriossa on `template.nsi`-skripti, joka sisältää tarvittavat tiedot varsinaisen asennukskriptin rakentamiseen. Varsinainen asennusskripti on `administrative.nsi`. Asiakasohjelman repositoriossa (https://github.com/TiViOpetus/Autolainaus_Asiakas) on vastaavat asennusskriptit.

Asennuskripti käännetään asennusohjelmaksi joko NSIS-ohjelmassa valitsemalla **Compile NSI scripts**. Sovellukselle voi myös tehdä yksinkertaisen asennuspaketin kopioimalla repositoroion `dist\administrative`-hakemiston sisällön ja tekemällä siitä **zip**-pakatun tiedoston ja käyttämällä NSIS-ohjelman tomintoa `Installer based on .ZIP file`.

## Asennuksen jälkeen suoritettavat käyttöoikeusmuutokset
Jos sovellus asennetaan `Program Files`-hakemistoon käyttäjällä ei ole oikeutta muokata tiedostoja. Hän tarvitsee kuitenkin oikeuden asetusten muuttamiseen `settings.json`-tiedostoon ja ajoneuvon kuvan päivittämiseen `currentCar.png`-tiedostoon. Oikeudet voidaan antaa joko käsin tai seuraavan komentojonon avulla:

```bat
icacls "C:\Program Files\AutolainausHallinta\settings.json" /grant "STARASOFT\Domain Users":(m,wdac)
icacls "C:\Program Files\AutolainausHallinta\currentCar.png" /grant "STARASOFT\Domain Users":(m,wdac)
```
Komentojonoa voi kutsua myös asennusohjelman päätteeksi lisäämällä nsi-skriptiin

```NSIS
!include PostExec.nsh
 ...
${PostExec1} giveUserRights.bat
```