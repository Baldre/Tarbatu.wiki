Jõudlustesti aruanne

![](https://imgur.com/W05o1TX)

Tulemusest on näha, et kuigi Response-Time-is esines kohati võnkeid, siis üldjoontes jäi response time üpriski stabiilseks. Esimene võnge response-time’is tekkis meie esimese kasutaja loomisel. Kuigi keskmiselt püsis response-time kuskil 60-70 ms kandis, siis esimese kasutaja loomisel kerkis see kuni 160ms-ni, pärast mida see stabiliseerus jällegi. 5.-nda kasutaja loomisel tõusis see äkiliselt jällegi, tõustes kuni 256 ms-ni. Edaspidi sujus kõik response-time’i suhtes väga stabiilselt. Response time püsis kuni 25-nda kasutaja loomiseni madalalana, kõige rohkem 70 millisekundilisena.
Kuigi kasutajate request rate võnkus üpriski tihti alates 0-st requestist sekundis ja lõpetades 3 requestiga sekundis, siis sellegipoolest jäi response time sellest täiesti sõltumatuks. Tundub, et antud näites, sellise jõudlusega, ei leidunud mingit korrelatsiooni response time’i ja request rate’i vahel. Tõenäoliselt see aga muutub suurema request rate’i puhul. Kuigi antud näites ei saanud luua testi, milles oli üle 25 kasutaja, siis suurema kasutajate arvu puhul response time tõenäoliselt ikkagi kasvab.

