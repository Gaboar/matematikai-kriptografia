# Kiterjesztett euklideszi algoritmus polinomokra
A kiterjesztett euklideszi algoritmus polinomváltozata adott *a*(*x*), *b*(*x*) ∈ F<sub>q</sub>\[*x*\] esetén meghatározza gcd(*a*, *b*)-t és az *s*(*x*), *t*(*x*) Bézout-együtthatókat, amelyekre *s* * *a* + *t* * *b* = gcd(*a*, *b*). Ez kulcsfontosságú a Reed–Solomon kódok dekódolásánál és a polinomiális aritmetikában.


*Feladat:* Készítsenek egyetlen HTML-fájlból álló, offline működő interaktív weboldalt, amely:


1. Bekéri a test karakterisztikáját (*p* prím), és a két polinomot együtthatólistával vagy szöveges formában (pl. `x^4 + 2x + 1`). Implementálja a teljes F<sub>p</sub>-aritmetikát (összeadás, szorzás, inverz modulo *p*), és ezekre építve a polinom-osztást maradékkal. (2 pont)

2. Lépésenként végrehajtja az algoritmust, és minden lépésben egy táblázatsorban megjelenít: az aktuális *r<sub>i</sub>*(*x*), *s<sub>i</sub>*(*x*), *t<sub>i</sub>*(*x*) polinomokat, a hányadost *q<sub>i</sub>*(*x*)-et, és a polinom-osztás részletes menetét (mint „hosszú osztás"). (3 pont)

3. Az eredmény ellenőrzéseként kiszámítja *s*(*x*) * *a*(*x*) + *t*(*x*) * *b*(*x*)-et, és összeveti gcd(*a*, *b*)-vel. (2 pont)

4. Tartalmaz egy "alkalmazás: inverz modulo *m*(*x*)" módot, amely adott *f*(*x*) és irreducibilis *m*(*x*) esetén kiszámítja *f*(*x*) inverzét az F<sub>p</sub>\[*x*\]/(*m*(*x*)) testben, vagy jelzi, ha az inverz nem létezik (mert gcd(*f*, *m*) ̸= 1). Demonstrálják ezt egy AES-hez kapcsolódó példán: F<sub>2<sup>8</sup></sub> = F<sub>2</sub>\[*x*\]/(*x*<sup>8</sup> + *x*<sup>4</sup> + *x*<sup>3</sup> + *x* + 1). (3 pont)

*Technikai követelmények:* A polinomokat együttható-tömbökként ábrázolják. Az F<sub>p</sub>-aritmetikát a standard `Number` típussal számolhatják (mivel *p* kicsi), de a felület legyen használható legalább *p* ≤ 997-ig. Az oldal ne használjon semmilyen külső függőséget.

*Tesztelés:* Ellenőrizzék F<sub>2</sub>\[x\]-ben, hogy gcd(*x*<sup>4</sup> + *x* + 1, *x*<sup>2</sup> + *x* + 1) = 1, és hogy a Bézout-egyenlőség teljesül. Ellenőrizzék, hogy F<sub>2<sup>8</sup></sub>-ban az `0x53` bájt inverze `0xCA` (az
AES S-box szerint).