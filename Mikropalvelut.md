Itse applikaation ympärillä on monia palveluita ja nämä palvelut on jaettu kokonaisuuksiksi,
joita Kontenan tapauksessa kutsutaan Stackeiksi.

Mikropalvelualustana on Kontena. Kontenan käyttämät nodet sijaitsevat 
AWS EC2 pilvipalvelussa. Nodet käyttävät EBS (Elastic Block Storage) tallennustilaa yksinkertaisuuden vuoksi
ja S3 (Simple Storage Service) tallennuspalvelua, kuvien ja Docker konttien tallentamiseen.
Lisäksi tietokannat ja applikaatio persistoidaan S3 -tallennuspalveluun.

## Applikaatio Stack

![App-stack](app-stack.png)

Itse sovellusstack koostuu useista palveluista. 
Sovellus on rakennettu käyttäen [ruby:2.4-slim](https://hub.docker.com/_/ruby/) konttia pohjakuvana.

Tietokannan pohjakuvana on [postgres:alpine](https://hub.docker.com/_/postgres/). 
Tämä erittäin pienikokoinen kontti on hyvä pohja kevyille Docker ratkaisuille. 
Kontin koko on vain 37.7Mb ja se perustuu Alpine linuxiin. Pienempi kuva on nopeampi 
siirtää palvelimille ja Docker rekisteristöön sekä, kun otetaan huomioon 
tarpeettomien ohjelmien ja turhien käyttöjärjestelmän osien puute, parantunut tietoturva 
hyökkäyspinta-alan ollessa pienempi.
Pohjakuvan päälle asennetaan pg_similarity -laajennus, 
joka mahdollistaa hammingin ja levenhsteinin etäisyyksien laskemisen tietokantamoottorilla.

Tietokannan rinnalla on Redis -tietokanta, jota käytetään cachena ja viestien välitykseen.
Pohjakuvana käytetään [redis:alpine](https://hub.docker.com/_/redis/) konttia.

Nginx toimii sovelluksen Reverse-Proxyna ja jakaa sovelluksen staattisia resursseja kuten kuvia.
Tämän auttaa jakamaan sovelluksen kuormaa, koska Nginx soveltuu hyvin staattisen sisällön toimittamiseen.
Kontin pohjakuva: [jwilder/nginx-proxy](https://github.com/jwilder/nginx-proxy)

Sidekiq pohjautuu applikaatiokuvaan ja käynnistää sidekiq palvelun ylikirjoittamalla CMD komennon.

Sovelluksesta avautuu portti vain alustan yhteiselle Loadbalancerille, 
joka puolestaan on avoin internetille ja mahdollistaa sovelluksen käyttämisen ulkoverkosta käsin.

## Drone CI/CD Stack

![Drone-stack](drone-stack.png)

Sovellus käyttää Drone CI/CD palvelua. (Travis alkuvaiheessa).
Tämä stack koostuu muutamasta eri komponentista.

Palvelin on keskeisessä roolissa ja jakaa rakennus tehtävät agenteille.
Pohjakuvana käytetään [drone:0.5](https://hub.docker.com/r/drone/drone/)

Agentit tekevät varsinaisen rakennuksen ja niitä on varattu yhteensä 3 instanssia tähän tarkoitukseen.
Pohjakuvana on sama [drone:0.5](https://hub.docker.com/r/drone/drone/) kun palvelimellakin.

Lisäksi stackiin kuuluu [Drone-Wall](https://github.com/drone/drone-wall) komponentti.

Rakennettava ja testattava koodi työnnetään järjestelmään [Kontena Git builder](https://github.com/kontena/kontena-git-builder)in avulla.
Builder on saavutettavissa vain VPN yhteyden kautta.
Builder on yhteydessä alustan Registry stackiin, johon se työntää rakennetut Docker kontit.


## Infrastruktuuri Stackit

![Infrastructure-stacks](infra-stacks.png)

Sovelluksen ja CI/CD:n taustalla toimii muutama tärkeä palvelu.

Rekisteristö säilöö rakennetut Docker kontit Amazonin S3 volumelle, 
josta alusta voi korvata vanhat kontit uusilla.
Pohjakuvana [Kontena Registry](https://github.com/kontena/registry)

VPN mahdollistaa yhteyden kehittäjän koneelta suoraan konteille.
Esimerkiksi Git builder ja rekisteristö ovat saavutettavissa vain VPN yhteydellä.
Lisätietoja [Kontena VPN](http://www.kontena.io/docs/using-kontena/vpn-access.html)

Kuormantasaukseen käytetään [Kontena Loadbalancer](https://github.com/kontena/kontena-loadbalancer)
pohjakuvaa. 