# Vmwaren automaatio asennuksen valmistelu
luodaan teksti tiedosto jonka sisältö on:
```
Install VMware-workstation-full-17.0.0-20800274.exe /s /v/qn EULAS_AGREED=1 SERIALNUMBER=MM627-JC0DK-M8TQ2-0C00H-CHM50 AUTOSOFTWAREUPDATE=0 DATACOLLECTION=0 ADDLOCAL=ALL REBOOT=ReallySuppress
```
Tallennetaan tiedosto .bat muotoon

## Asentaminen
Avataan komentokehoite tai powershell
navikoidaan kansioon jossa asennus media ja yllä mainittu tehty scripti ja käynistetään scripti.

## Asennuksen poistaminen kehoitteella / automaatio scriptillä
`Uninstall VMware-workstation-full-17.0.0-20800274.exe s /v"/qn REMOVE=ALL REBOOT=ReallySuppress`

## Vmwaren verkkokortti konffi
Tehdään yllä mainitun ohjelman verkkolaitteista tiedosto **export**
Tallennettu tiedosto voidaan näin ollen siirtää muihin saman verkkoympäristön laitteisiin **importtina**.

## Office paketin automaatio asennus
Luodaan scripti joka avataan komentokehoitteella samassa kansiossa jossa asennusmedia.
```
start cmd
setup /download Config.xml
setup.exe /configure Config.xml
```

## Libre officen, ja kahden selaimen automaatio asennus komentokehoitteella / powershellissä
```
msiexec /i LibreOffice_7.4.3_Win_x64.msi /qn+
"Firefox Setup 102.6.0esr.exe" /S
"ChromeSetup.exe" /silent /install
```

