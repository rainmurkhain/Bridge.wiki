
1) Kirjas rakenduse optimeerimise eelsed näitajad (alla laetavate elementide arv, alla laetud elementide mahud, järjekord ja nende alla laadimiseks kulunud aeg). Nendele lisaks võiksid olla toodud ka mõned agregaatnäitajad (nt. PageSpeed indeks, lehe esitamiseks kulunud aeg).

Alla laetavate elementide arv, mahud, järjekord, laadimisaeg- 

/ (bridge-ee.herokuapp.com)

/stylesheets/style.css (bridge-ee.herokuapp.com) - 80.9ms, 5.66 KB

…css/font-awesome.min.css (cdnjs.cloudflare.com) - 132.4ms, 6.83 KB

/jquery/jquery1.js (bridge-ee.herokuapp.com) - 199.8ms, 85.22 KB

/scripts/translate.js (bridge-ee.herokuapp.com) - 81.8ms, 1.42 KB

/scripts/navBar.js (bridge-ee.herokuapp.com) - 87.1ms, 2.12 KB

/scripts/slideshow.js (bridge-ee.herokuapp.com) - 99.4ms, 0.65 KB

[Pagespeed score](https://ibb.co/G22yKMJ)

PageSpeed Insight näitas 100, inspekteerides oli see 91%

Lehe esitamiseks näitas PageSpeed Insights 0.6 sekundit, ent reaalselt kulus 4.2.

2) Lahendused, mida soovitati kasutada lehe optimeerimiseks või mille kasutamist kaaluti optimeerimise käigus.

-1. Soovitati piltide formaati muuta JPEG 2000, JPEG XR või WebP.

-2. Lazy-loading piltide laadimine.

-3. Document.write() eemaldamine.

3) Kas eeltoodud lahendused võeti kasutusele või mitte. Igal lahendusel, mida kasutusele ei võetud, on juures põhjendus, miks seda ei kasutatud. Igal lahendusel, mis võeti kasutusele, on juures põhjendus, miks see kasutusele võeti (st. kui palju see mõjutas esimeses punktis toodud näitajaid).

-1. Piltide formaadi muutmine võeti kasutusele, jpg failid asendati WebP failidega. See kiirendas protsessi kokku 1.8 sekundit!!!

-2. Lazy-loading ei võetud kasutusele, sest see ei oleks laadimist eriti kiirendanud (vahe oli 0.1 sek).

-3. Document.write() eemaldamine jäeti ka tegemata, sest see mõjutab ainult neid, kellel internetiühendus on väga aeglane. Kuna seda kasutatakse mitmel lehel aitab see vältida tühist copy-paste'i. 

4) Kirjas rakenduse optimeerimisele järgnenud seisu näitajad ja saadud võit võrreldes algseisuga.

Algseis- lehe interaktiivseks muutumine 4.222 sekundit.
Lõppseis- lehe interaktiivseks muutumine 2.410 sekundit.