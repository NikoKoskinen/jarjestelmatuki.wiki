# Käyttäjien lisäys scriptillä
Luodaan tekstitiedosto joka tallenetaan .bat muotoon.
```
dsadd ou ou=tunnus,dc=firma,dc=intra

for /f "tokens=1,2,3,4,5,6 delims=;" %%a in (kayttajat.txt) do dsadd user cn="%%b %%a",ou=tunnus,dc=firma,dc=intra -samid %%e -upn %%a.%%b@firma.intra -fn %%a -ln %%b -display "%%a %%b" -loscr %%d -pwd %%c -mustchpwd yes -disabled no
```
Jotta scripti toimii pitää olla .txt tiedosto jossa käyttäjät on määritelty esim:
`Pekka;Routalempi;Q2werty;logon.bat;RouPek;ryhma1`
`Pekka;Santanen;Q2werty;logon.bat;SanPek;ryhma2`

## Kotihakemistot automaatiolla
Käyttäjien lisäyksen yhteydessä voidaan myös määritellä käyttäjille kotihakemistot samassa scriptissä josta kutsutaan toista scriptiä.
Esim: 
luodaan .bat tiedosto nimellä kotihak.bat jonka sisältö on:
```
md c:\koti\%1

net share %1$=c:\koti\%1 /Grant:everyone,full /cache:manual

icacls c:\koti\%1 /T /grant "Domain Admins":F
icacls c:\koti\%1 /T /grant %1:M
```
Lisätään käyttäjät scriptiin rivi:
`for /f "tokens=1,2,3,4,5,6 delims=;" %%a in (kayttajat.txt) do call kotihak.bat %%e`

## Powershell käyttäjien automaatio vienti
Luodaan powershell scripti tallentamalla tiedosto .ps1 muotoon jonka sisältö on:
```
# Account creation to AD from list from .csv file
# ===============================================

# Määritellään ensimmäinen salasana
$Password = ConvertTo-SecureString -string "Q2werty" -AsPlainText -Force

# Muodostetaan lista lisättävistä käyttäjistä
$userlist = import-csv -Path C:\Users\RikuLehtonenADM\Documents\NewUsers.csv -delimiter ";" -Encoding Default

# Lisätään käyttäjät
$userlist | New-ADUser -AccountPassword $Password -ChangePasswordAtLogon 1 -Enabled 1
```
Sekä luodaan exel-taulukko. esimerkki taulukko alla:

![esim kuva](https://user-images.githubusercontent.com/111054049/223760648-c7c6e825-ce0a-46fd-ba18-24441fcb30fa.png)
