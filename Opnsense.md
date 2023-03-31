## Opnsense palomuurin asennus
asennuspaketin lataus opnsense.org
freeBSD 12
2 verkko korttia vmware -> toinen kortti NAT tilassa
muistia 2gb
käyttajätunnus:
`installer`
salasana:
`opnsense`
näppis asettelu
asemmus loppuun pääkäyttäjän määritys: **root** ja **passu**

## Konfiguraatio:
Kirjaudutaan pääkäyttäjän tunnuksilla ja määritetään verkkokorttien käyttötapa.
valitaan wan verkon mac /interface
annetaan lan verkon mac /interface

![](https://github.com/NikoKoskinen/jarjestelmatuki/blob/main/opns%20konf%20menu.png)

##  Viimeistely:
Opnsensen asetuksien muutoksen jälkeen avataan käyttis joka määritetty samaan verkkoon ja avataan web pohjainen hallintatyökalu ja määritellään asetukset sieltä käsin loppuun.
### Gatewayn määritys:
![](https://github.com/NikoKoskinen/jarjestelmatuki/blob/main/gateway.png)
### Interface konfiguraatio:
![](https://github.com/NikoKoskinen/jarjestelmatuki/blob/main/intrface%20wan.png)
### Palomuurin säätö:
![](https://github.com/NikoKoskinen/jarjestelmatuki/blob/main/fw%20out.png)
### Portforward säädöt:
![](https://github.com/NikoKoskinen/jarjestelmatuki/blob/main/opn%20fw.png)
### virtual ip:
![](https://github.com/NikoKoskinen/jarjestelmatuki/blob/main/virtual%20ip.png)
### DHCP määritykset
![](https://github.com/NikoKoskinen/jarjestelmatuki/blob/main/dhcp%20servis%20lan.png)
![](https://github.com/NikoKoskinen/jarjestelmatuki/blob/main/dhcp%20servis%20wan.png)
