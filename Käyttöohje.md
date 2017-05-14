# Sisäänkirjautuminen

1. Aloita navigoimalla selaimellasi applikaation demo sivulle [arkisto.herokuapp.com](http://arkisto.herokuapp.com).
2. Siirry kirjautumissivulle sivun oikeassa yläkulmassa olevalla 'Sign in' painikkeella.
3. Täytä lomakkeen kentät sähköpostia `admin@example.com` ja salasanaa `password` käyttäen.
4. Klikkaa 'Log in' painiketta kirjautuaksesi sisään.

# Moderaattoriympäristö

1. Kirjaudu sisään käyttäen edellisen kappaleen ohjeita.
2. Klikkaa 'admin@example.com' -linkkiä sivun oikeassa yläkulmassa.
3. Valitse avautuvasta pudotusvalikosta 'Moderator' -linkki ja klikkaa sitä.
4. Selaimeesi avautuu moderaattori -tila, jolla voit hallita sovellusta.

Moderaattori ympäristö koostuu viidestä välilehdestä:

* *Dashboard* - Etusivu, viimeisimmät kuvat ja käyttäjät.
* *Pictures* - Kuvat, täältä voit listata, lisätä ja poistaa kuvia.
* *Users* - Käyttäjien listaaminen ja hallinta.
* *Similarity* - Samankaltaisuudet. (Toistaiseksi ei demossa, koska Heroku.)*
* *Comments* - Moderaattorien kommentit.

Voit liikkua välilehtien välillä klikkaamalla välilehden nimeä.

<sup>* Similarity ei käytössä koska herokun tietokantaan ei saa asennettua pg_similarity laajennusta.</sup>