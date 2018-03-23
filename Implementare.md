Am creat o clasa pentru a retine caracteristicile DFA-ului, astfel: retin nr. de stari(nr_stari), dimensiunea alfabetului(dim_alfabet), nr. de tranzitii(nr_tranzitii), matricea de tranzitii (tranzitii[stare actuala][litera din alfabet]=starea urmatoare), vectorul de stari finale(finale) si alfabetul(alfabet).

Am implementat constructorul care ia ca parametrii nr. de stari si dimensiunea alfabetului, destructorul si apoi am supraincarcat operatorii >> si << pentru citirea/afisarea DFA-ului. Ultima functie din clasa (check_word()) verifica daca un cuvant dat apartine automatului.

check_word(): primesc un string c si verific daca fiecare litera, pe rand, incepand cu prima pana la strlen(c), apartine alfabetului si dupa, daca am o tranzitie din starea actuala cu acea litera intr-o alta stare, merg in acea stare pana cand termin literele din string. In final, verific daca starea in care am ajuns este stare finala, daca da, returnez true, daca nu, false.

In main citest datele DFA-ului dintr-un fisier (DFA.txt) dupa care citesc pe rand cuvintele din fisierul cuvant.txt si le verific cu functia check_word(cuvant); afisez daca apartine sau nu automatului dat.