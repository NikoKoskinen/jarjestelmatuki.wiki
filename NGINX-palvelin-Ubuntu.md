# NGINX-palvelin
Web-palveluita ja niiden kuormituksen tasausta verkon järjestelmään listättiin NGINX-palvelin.
Se toimii sekä web-palvelimena että välityspalvelimena (reverse proxy) kahteen muuhun www-palvelimeen.

![nginx](https://user-images.githubusercontent.com/111054049/219314429-4e7dfdb0-7d38-4e94-8c36-70a8887716a3.png)

Organisaation ulkopuolelle näkyväksi web-palvelimeksi määritellään NGINX-palvelin. Palomuurisäännöt mahdollistavat liikenteen koneen
**http** ja **https** portteihin. Palvelimelle voidann sijoittaa yksinkertaisia staattisia www-sivuja. Dynaamiset, esim: tietokantaa käyttävät www-sivut on sijoitettu kahdelle identtiselle palvelimelle. NGINX-palvelin jakaa liikenteen tasan näiden kahden palvelimen välillä, jolloin kumpikaan dynaamisista www-palveluista ei tukehdu internetistä tuleviin sivupyyntöihin. suoraa liikennettä internistä näihin kahteen palvelimeen ei sallita.
