# Databáza
https://pycon-630b8.firebaseio.com/
- dáta sú zgrupené podľa miestností
- dáta sú radené podľa dátumu začiatku talku zaradom 

# Informácie k aplikácii
- V rámci dizajnu sú zobrazené navrchu v taboch miestnosti v poradí d105, d0206, d0207, a112, a113
- Prednáška, ktorá už skončila sa nezobrazuje, vždy je zobrazená prvá prednáška, ktorá je v danom čase
- keď v daný deň už skončili všetky prednášky zobrazí sa informácia - "Všetky prednášky skončili" (text ešte vymyslím lepší)
- po kliknutí na twitter sa otvorí klasický twitter popup (defautný, ak je aj na adroide) , kde bude na úvodnej stránke predvyplnený mention pyconu @pyconcz a bude možné napísať tweet
- po kliknutí na twitter v z detailu talku bude doplnení ešte mention na twitter speakera (dostupný z databázy)
- v sekcii social feed by mal byť twitter timeline, ktorý zrupuje všetky mentions @pyconcz a mentions twitter účtu speakera
- ak by sme mali čas, rada by som dáta cachovala aby boli dostupné aj offline, síce tam wifi bude, ale keď sa na ňu všetci pripoja, nie je to bohviečo
- zobraziť prednášky po načítaní , dovtedy loading
- písmo je základné Roboto Regular, Roboto Bold