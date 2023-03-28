## Docker asennus linux mint 21

Docker on virtuaalisointialusta sovellusvirtualisointiin. Käytetään yleensä Linux-alustalla tai windows alijärjestelmän kautta.
Sitä voidaan ajaa myös HyperV: tai Virtualbox:n avulla. Tämä on asennettu palvelin ryhmän `www2.systemmaintenance.intran` alle.

Asennus ohjeet:
https://computingforgeeks.com/install-docker-docker-compose-on-linux-mint/?utm_content=cmp-true

```
sudo apt update
sudo apt -y install apt-transport-https ca-certificates curl software-properties-common
sudo apt -y remove docker docker-engine docker.io containerd runc

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu jammy stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

cat /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin
 # luodaan käyttäjä ja ryhmä
sudo usermod -aG docker $USER
newgrp docker
 # tarkistetaan docker versio
docker version
 # Testataan dockkerin kontit
docker run --rm -it  --name test alpine:latest /bin/sh
cat /etc/os-release
exit


```
## Docker komennot

Docker-virtualisointi tehdään **docker-image**:N avulla. Sen voi luoda itse ohjelmointiympäristössä tai ladata valmiin sovelluksen sopivasta repositoriosta. Yleiseen käyttöön tarkoitettujen image-tiedostoja voi ladata **dockerhub:sta** Dockeria varten on tehty joukko graaffisia käyttöliittymiä, mutta yleensä lataus ja docker-kontin luominen tehdään komentoriviltä.

Tärkeimmät komennot löytyvät seuraavasta kuvasta:
![](https://raw.githubusercontent.com/sangam14/dockercheatsheets/master/dockercheatsheet8.png)

## Trilium notes
Trillium Notes - palvelinta käytetään  docker-kontin kautta.
Trillium käyttää oletuksena porttia `8080`, joka on jo Tomcat-palvelimen käytössä. Portti uudelleen ohjataan käyttämään porttia `9000`.

### Asennus
Trilium Notes -palvelimen image asennetaan komennolla `sudo docker pull zadam/trilium`
Siitä luodaan uusi kontti ja konffataan mihin porttiin komennolla `docker run -p 9000:8080 zadam/trilium`

### Käynnistys ja sammutus
Tarkista dockerin paketin tiedot `docker ps -a`
Käynnistä `docker start **ID-NRO**`
Sammutus `docker stop docker **ID-NRO**`