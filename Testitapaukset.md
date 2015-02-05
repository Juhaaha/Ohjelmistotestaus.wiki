 testi123@gmail.com
passu: 12345678

1.samoilla tunnuksilla kirjautuminen usealla koneella
- kirjaudu usealla koneella palveluun contriboard.n4sjamk.org

2.Ticketin yhtäaikainen muokkaus
- luo board
- luo boardiin ticketti
- Muokkaa tickettiä usealla koneella samaan aikaan
- Pos: "Uusimman" muokkauksen sisältö pitäisi jäädä tickettiin
- Neg: Contriboard jää jumiin

3.Boardin yhtäaikainen muokkaaminen & poistaminen
- valitse board
- avaa muokkaus-valikko
- poista toisella selaimella ko. board.
- tallenna boardiin tehdyt muutokset
- Pos:Käyttäjä viedään takaisin boards-sivulle, mikäli selailee poistettua boardia
- Neg: Poistetun boardin tietoja pystyy muokkaamaan, jos edit ikkuna oli auki samaan aikaan kun board poistettiin toisella selaimella



4.Saman nimisen boardin luominen
- Luo uusi boardi, jolla on sama nimi kuin edellä luodulla
- Pos: Samanniminen boardi luodaan
- Neg: Luotu boardi "overrideäisi" vanhan



5.ticketin muokkaus samalla kun boardi poistetaan
- luo board
- luo boardiin ticketti
- avaa ticketin muokkaus-ikkuna
- poista board toisell selaimella
- tallenna tickettiin tehdyt muutokset
- Neg: Tickettiä pystyy muokkaamaan, vaikka boardi poistetaan
- Pos: Ticketti poistetaan samalla kun boardi poistetaan


6. Viestin lähettäminen tekniseen tukeen
- mene pääsivulle
- kirjaudu sisään
- klikkaa kysymysmerkkiä
- kirjoita viesti kenttään ja lisää screenshot tarvittaessa
- paina Next-painiketta

7. Scrollauksen toimiminen, kun boardeja on paljon
- mene pääsivulle
-kirjaudu sisään
- paina Create board-painiketta
- toista, kunnes kaikki luodut boardit eivät mahdu  näytölle
- Pos: sivun reunaan ilmestyy scrollbar
- Neg: Scrollaus ei toimi

8.  Rekisteröinnin syntaxin tarkistus
- Tee uusi käyttäjä tunnus
- laita email kohtaan sattumanvarainen merkkijono
- laita Confirm Password- kenttään eri salasana
- Pos : Regex toimii, ja rekisteröinti ei onnistu, salasanojen tulee olla samat
- Pos: Rekisteröinti onnistuu

9. Useamman boardin poistaminen Shift:n avulla
- mene pääsivulle
- kirjaudu sisään
- luo 2-3 boardia
- kokeile, voiko shift- nappia käyttää useamman boardin valinnassa
- Pos: Shift toimii, ja useamman boardin voi poistaa shift:a hyödyntäen
- Neg: Tapahtuu virhe, ja sivu pitää refreshata.