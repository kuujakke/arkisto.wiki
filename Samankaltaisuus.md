Sovellus arvio kuvien samankaltaisuutta käyttäen [pHash](http://phash.org/) kirjastoa
sekä [Hammingin](https://en.wikipedia.org/wiki/Hamming_distance) 
ja [Levenhsteinin](https://en.wikipedia.org/wiki/Levenshtein_distance) etäisyysalgoritmeja.

# pHash

Kirjastoa käytetään [pHashion](https://github.com/westonplatter/phashion) -gemin kautta, 
jonka avulla kuvalle tuotetaan hajautusarvo myöhempää vertailua varten.
[Perceptual hash](https://en.wikipedia.org/wiki/Perceptual_hashing) algoritmi 
poikkeaa normaalista md5 tai sha1 hajautusfunktioista siinä että esimerkiksi [pHash](http://phash.org/) 
tuottaa samankaltaisen hajautusarvon samankaltaisille sisällöille.

# Hamming ja Levenhstein

Sovellus vertaa käsittelyssä olevan kuvan pHash hajautusarvoa kaikkien tietokannassa
olevien kuvien hajautusarvoon käyttäen Hammingin ja Levenhsteinin etäisyys algoritmeja.
Laskenta tapahtuu tietokannassa, joka soveltuu tähän tarkoitukseen hyvin nopeutensa takia.
Tietokantaan tarvitsee asentaa pg_similarity laajennus, joka tuo PostgreSQL tietokantaan 
mahdollisuuden käyttää Hamming ja Levenshtein -funktioita.