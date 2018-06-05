


# PA165 - System pro evidenci sportovnich aktivit a vypocet spalenych kalorii
System bude evidovat seznam uzivatelu a sportovnich aktivit, ktere uzivatel muze provozovat. Kazda sportovni aktivita vyzaduje ruzne energeticke vydaje. Ty zalezi na vice udajich, zejmena na vaze jedince, veku i pohlavi. Tabulky energetickych vydaju lze nalezt na internetu (napr. http://www.nutristrategy.com/activitylist.htm). System bude zaznamenavat kazdou aktivitu, cas kdy byla provozovana, dobu trvani, spalene kalorie a delku trasy (v pripade ze se jedna o aktivitu, kde se delka trasy da merit - beh, jizda na kole...) V systemu budou 4 entity:

## Vypocet kalori

Spalene kalorie = (BMR / 24) x MET x T 

Muzi: BMR = (13.75 x WKG) + (5 x HC) - (6.76 x age) + 66

Zeny: BMR = (9.56 x WKG) + (1.85 x HC) - (4.68 x age) + 655 

* __BMR__ - Bazalny metablozms (pocas 24 hodin)
* __MET__ - Metabolicky ekvivalent pre aktivitu (hodnota za hodinu aktivity pre hmotnost 1 kg)
* __T__ - Dlzka trvania aktivity (v hodinach)
* __HC__ - Vyska(v centrimetroch)
* __WKG__ - Vaha  (v kilogramoch) 

V pripade ak neexistuje zaznam caloricTableEntry pre danu sportovu aktivitu s hmotnostnym intervalom, pouzijeme hodnotu 0.

## Obmedzenie uzivatelskej role
Pokial nie je uzivatel prihlaseny pod rolou administratora, nemoze vytvarat upravovat ani mazat zaznamy kalorickej tabulky. Tuto operaciu moze vykonavat iba administrator.

__Defaultni zivatelia__

* __admin:heslo__
* __user:heslo__

## Entity

* __uzivatel__ - (vek, vaha, jmeno, pohlavi...)
* __sportovni aktivita__ - (nazev...)
* __spalene kalorie behem aktivit__ - (viz napr. http://www.nutristrategy.com/activitylist.htm)
* __zaznam sportovni aktivity__ - (cas, vzdalenost, doba trvani...)

## Use Case diagram

[[/images/use_case_diagram.png]]

## Class diagram

[[/images/class_diagram.png]]