# Felhasználói történetek

- [Menük](#menük)
- [A játék közben](#a-játék-közben)

A játékos szemszögéből:

## Menük

### Új játék indítása

| GIVEN | WHEN | THEN |
|--|--|--|
| a főmenüben vagyunk | rákattintunk a Start gombra | megjelenik a pályaválasztó menü |
| a pályaválasztó menüben vagyunk és kiválasztjuk a pályát, a játékosok számát, és azt, hogy hány megnyert játszmáig tartson a játék | rákattintunk a Start gombra | megjelenik a kiválasztott pálya, és új játék indul |
| a pályaválasztó menüben vagyunk és nem választjuk ki vagy a pályát, vagy a játékosok számát, vagy azt, hogy hány megnyert játszmáig tartson a játék | rákattintunk a Start gombra | megjelenik egy hibaüzenet, ami a paraméterek beállítására szólít fel |

### Az aktuális játékállás elmentése

| GIVEN | WHEN | THEN |
|--|--|--|
| a pause menüben vagyunk és nincs vége a játéknak | rákattintunk a Save gombra | megjelenik egy 'Mentés másként' dialógusablak |
| a 'Mentés másként' dialógusablakban vagyunk | beírjuk a fájl nevét, meghatározzuk a mentési útvonalat, és rákattintunk az Ok gombra | program a megadott néven a megadott helyre elmenti az aktuális játékállást |

### Egy korábban elmentett játékállás betöltése

| GIVEN | WHEN | THEN |
|--|--|--|
| a főmenüben vagyunk | rákattintunk a Load gombra | megjelenik egy 'Fájl megnyitása' dialógusablak |
| a 'Fájl megnyitása' dialógusablakban vagyunk, kiválasztjuk a betölteni kívánt fájlt és rákattintunk az Ok gombra | a fájl megfelelő kiterjesztésű és a benne lévő adatok megfelelő formátumúak | a program betölti a fájlban leírt játékállást |
| a 'Fájl megnyitása' dialógusablakban vagyunk, kiválasztjuk a betölteni kívánt fájlt és rákattintunk az Ok gombra | a fájl nem megfelelő kiterjesztésű vagy a fájlban lévő adatok nem megfelelő formátumúak | a program kiír egy "Sikertelen betöltés" hibaüzenetet |

### Kilépés az alkalmazásból

| GIVEN | WHEN | THEN |
|--|--|--|
| a főmenüben vagyunk | rákattintunk az Exit gombra | megjelenik egy 'Biztosan ki akar lépni?' dialógusablak |
| a 'Biztosan ki akar lépni?' dialógusablakban vagyunk | rákattintunk az Igen gombra | az alkalmazás bezáródik |
| a 'Biztosan ki akar lépni?' dialógusablakban vagyunk | rákattintunk a Nem gombra | visszakerülünk a főmenübe |

### Az aktuális játék megállítása

| GIVEN | WHEN | THEN |
|--|--|--|
| játék közben vagyunk | lenyomjuk az Esc billentyűt | a játék megáll és megjelenik a pause menü |

### Kilépés a főmenübe

| GIVEN | WHEN | THEN |
|--|--|--|
| a pályaválasztó menüben vagyunk | rákattintunk a Vissza gombra | visszakerülünk a főmenübe |
| játék közben vagyunk | lenyomjuk az Esc billentyűt | a játék megáll és megjelenik a pause menü |
| a pause menüben vagyunk | rákattintunk az Exit gombra | visszakerülünk a főmenübe |

## A játék közben

### Lépés egy másik mezőre

| GIVEN | WHEN | THEN |
|--|--|--|
| játék közben vagyunk és lenyomva tartjuk az egyik olyan billentyűt, amellyel fel, le, jobbra, vagy balra tudunk lépni | a cél mező fű vagy ledöntött fal típusú | a karakter lép a megadott irányba |
| játék közben vagyunk és lenyomva tartjuk az egyik olyan billentyűt, amellyel fel, le, jobbra, vagy balra tudunk lépni | a cél mező power-up típusú | a karakter lép a megadott irányba, és felveszi az ott lévő power-upot, aminek az ikonja megjelenik a játékos ikonja mellett |
| játék közben vagyunk és lenyomva tartjuk az egyik olyan billentyűt, amellyel fel, le, jobbra, vagy balra tudunk lépni | a cél mező doboz, kidönthetetlen fal vagy kidönthető fal típusú, vagy egy másik játékos karaktere van ott | a karakter nem lép |
| játék közben vagyunk és lenyomva tartjuk az egyik olyan billentyűt, amellyel fel, le, jobbra, vagy balra tudunk lépni | a cél mezőn egy bomba van | a karakter nem lép, de a bombát ellöki magától abba az irányba, amerre lépett volna |
| játék közben vagyunk és lenyomva tartjuk az egyik olyan billentyűt, amellyel fel, le, jobbra, vagy balra tudunk lépni | a cél mezőn szörny van | a karakter lép, a szörny megöli őt, és ezáltal a karakter eltűnik a pályáról |

### Bomba lehelyezése

| GIVEN | WHEN | THEN |
|--|--|--|
| játék közben vagyunk és van legalább 1 bombánk | lenyomjuk a bomba lerakásához szükséges billentyűt | a bomba lehelyeződik arra a mezőre, amelyiken állunk, és elindul a visszaszámlálás a detonálásáig |
| játék közben vagyunk és nincs bombánk | lenyomjuk a bomba lerakásához szükséges billentyűt | nem jelenik meg bomba |

### Bónusz felszedése

| GIVEN | WHEN | THEN |
|--|--|--|
| játék közben vagyunk és rálépünk egy bónuszt tartalmazó mezőre | a bombaszám-növelő bónuszra léptünk | bombáink száma 1-gyel nő |
| játék közben vagyunk és rálépünk egy bónuszt tartalmazó mezőre | a hatótáv-növelő bónuszra léptünk | bombáink hatótávja mind a 4 irányban 1-1 mezővel növekszik |
| játék közben vagyunk és rálépünk egy bónuszt tartalmazó mezőre | a detonátor nevű bónuszra léptünk | a lehelyezett és éppen aktív bombáink visszaszámlálói megállnak, és miután lehelyeztük az összes bombánkat, akkor a bomba lehelyezése gombra nyomva egyszerre robban fel az összes lehelyezett bombánk |
| játék közben vagyunk és rálépünk egy bónuszt tartalmazó mezőre | jelenleg nincs aktív görkorcsolyánk és a görkorcsolya nevű bónuszra léptünk | a karakterünk sebessége megnövekszik egy bizonyos mértékben |
| játék közben vagyunk és rálépünk egy görkorcsolya nevű bónuszt tartalmazó mezőre | korábban felvettük már a görkorcsolyát, ami jelenleg is aktív | a karakterünk sebessége változatlan marad |
| játék közben vagyunk és rálépünk egy bónuszt tartalmazó mezőre | a sérthetetlenség nevű bónuszra léptünk | a karakterünk sérthetetlen lesz; a szörnyek és a bombák sem ölhetik meg; ez az állapot külön jelezve van vizuálisan a karakteren |
| játék közben vagyunk és rálépünk egy bónuszt tartalmazó mezőre | a szellem nevű bónuszra léptünk | a karakterünk képes a falakon, a dobozokon és a bombákon is áthaladni; ez az állapot külön jelezve van vizuálisan a karakteren |
| játék közben vagyunk és aktív a szellem képesség | lejár a képesség ideje és doboz vagy fal mezőn álltunk | a karakterünk meghal |
| játék közben vagyunk és rálépünk egy bónuszt tartalmazó mezőre | az akadály nevű bónuszra léptünk | a karakterünk le tud helyezni hamis dobozokat, amik csak annyiban különböznek az alap dobozoktól, hogy nincsenek bennük felvehető bónusz |

### Hátráltató bónusz felszedése

| GIVEN | WHEN | THEN |
|--|--|--|
| játék közben vagyunk és rálépünk egy hátráltató bónuszt tartalmazó mezőre | a sebességcsökkentőre léptünk | a karakterünk sebessége csökken egy bizonyos mértékben |
| játék közben vagyunk és rálépünk egy hátráltató bónuszt tartalmazó mezőre | a hatótáv-csökkentő bónuszra léptünk | bombáink hatótávja mind a 4 irányban 1-1 mezővel csökken |
| játék közben vagyunk és rálépünk egy hátráltató bónuszt tartalmazó mezőre | a bombalerakás-blokkolóra léptünk | a karakterünk nem tud lehelyezni bombákat egy ideig |
| játék közben vagyunk és rálépünk egy hátráltató bónuszt tartalmazó mezőre | az azonnali bombalerakásra léptünk | a karakterünk azonnal lehelyezi a bombáit, amint tudja, egy ideig |

### Játszma megnyerése

| GIVEN | WHEN | THEN |
|--|--|--|
| játék közben vagyunk és rajtunk kívül legalább még 1 játékos is életben van | rajtunk kívül az összes többi játékos meghal | megnyerjük a játszmát, ami véget is ér, és kapunk 1 pontot |
| játék közben vagyunk és rajtunk kívül legalább még 1 játékos is életben van | meghalunk | elveszítjük a játszmát, és az életben maradt játékosok közül kerül majd ki a győztes |
| játék közben vagyunk és rajtunk kívül legalább még 1 játékos is életben van | minden élő játékos egyszerre hal meg | az eredmény döntetlen, senki se nyeri meg a játszmát |

### Több játszmából álló játék megnyerése

| GIVEN | WHEN | THEN |
|--|--|--|
| megnyertünk a játék előtt meghatározott mennyiségű játszmát | több megnyert játszmánk van, mint bármelyik másik játékosnak | megnyerjük a játékot |
| egy másik játékos megnyert a játék előtt meghatározott mennyiségű játszmát | több megnyert játszmája van az említett játékosnak, mint bármelyik másiknak | elveszítjük a játékot, amit az említett játékos nyer meg |
