# Evmapy
* vytvorená organizácia Elektronabíječky Žďár nad Sázavou
  * (id: elekronabijecky-zdar-nad-sazavou)
* vytvorený dataset(package) 
## Obmedzenia scriptu
* Script nijakým spôsobom nekontroluje, či sa vkladané dáta už nachádzajú v súbore. To znamená, že pre dané časové obdobie môže byť script pustený len raz. Ak sa náhodou script spustí 2x, je potrebné zmazať dátovú sadu z CKANu, vymazať súbor a nahrať to tam ešte raz. V budúcnosti by bolo dobré spraviť nový prepínač, ktorý by dokázal importovať dáta zo zálohovaných súborov. Myšlienka je taká, že každý vytvorený súbor, by sa po importe do CKANu uložil a bol dostupný v nemennom stave aj naďalej.
  * Toto by bolo dobré doriešiť rollback funkcionalitou. Na začiatku scriptu by sa vytvorila záloha aktuálne spracovávaného dokumentu. Pokiaľ by počas behu scriptu nastala chyba, všetky zmeny by sa zahodili a dáta by sa nahradili zálohou. Užívateľ by bol informovaný o probléme a script by bolo treba manuálne spustiť znova po odstránení problému.