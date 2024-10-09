**Funkcionális specifikáció**

**Általános (bármikor megtehető)**

- Új játék indítása
- Játék mentése
- Játék betöltése
- Játék megállítása
- Súgó (User Guide) elérése
- Kilépés a játékból

**Játék közben**

**A játékos:**

- Lépés:
  - Előre, hátra, le, föl
  - Szabad mezőre
- Bomba letevése szabad mezőre
  - Játékosonként egy(Bónusz nélkül)
  - Letevés után 5mp-vel felrobban.

**Robbanás**

- Robbantható fal eltűnik
- Nem robbantható fal nem változik
- Doboz:
  - Bónuszt ad
- Játékos meghal

**Szörnyek:**

Közös jellemzőjük: A játékpályán szörnyek is bolyonganak, amelyek bármely játékos karakterével azonos mezőre lépve, a játékos karaktere meghal. Az alapfeladatban a szörnyek egyszerű heurisztikával rendelkezzenek: akadályba ütközéskor véletlenszerűen váltsanak irányt. Néha meglepetészszerűen is változtassanak a haladási irányukon, hogy mozgásuk kevésbé legyen kiszámítható.

Intelligens szörnyek:

- Az alapfeladatban szereplőhöz hasonló szörny, amely a falakon és dobozokon át tud menni. (De a bombákon nem.) Amennyiben akadályhoz, azaz falhoz vagy dobozhoz érkezik és egyenes tovább haladással van még nem akadály mező a pályán, akkor 30% eséllyel nem irányt vált, hanem folytatja a haladási irányát. Ilyenkor, ha több akadály mező is van egymás után, akkor azokon már irányváltás nélkül halad végig. Lassabban mozog az alap szörnyhöz képest.
- Az alapfeladatban szereplőhöz hasonló szörny, azonban akadályba ütközéskor bekövetkező irányváltáskor olyan irányt válasszt, hogy a legrövidebb út alapján a hozzá legközelebb eső játékos felé indul. (Ha egyik játékost sem tudja elérni a pályán lévő akadályok miatt, akkor véletlenszerűen bolyong.) Gyorsabban mozog mint az alap szörny.
- Az előzőhez hasonló szörny, azonban útelágazásnál irányt vált. 30% eséllyel hoz hibás döntést és vált rossz utat. Az alapszörnnyel egyező sebességgel mozog.

**Bónuszok**

Doboz felrobbanása után kapja meg a bombát lehelyezhető játékos

- Alap bónuszok:
  - Bombák száma: a játékos által lehelyezhető bombák száma 1-gyel növekszik.
  - Robbanás hatótává: a játékos bombáinak hatótávja mind a 4 irányba 1-1 mezővel növekszik.
- Haladó bónuszok:
  - Detonátor: a játékos által lehelyezett bomba / bombák nem időzítő hatására robbannak fel, hanem az utolsó bomba lehelyezése után, a bomba lehelyezés funkciót még egyszer használva, az összes bomba felrobban a játékosnak.
  - Görkorcsolya: a játékos karakterének sebessége növekszik. Nem halmozható, az esetleges második és további görkorcsolyák felvételének nincs hatása.
  - Sérthetetlenség: 5mp-ig a játékos karaktere sérthetetlen. 
  - Szellem: 10mp-ig a játékos karaktere képes a falakon, a dobozokon és a bombákon is áthaladni. Ha a játékos a képesség végekor egy doboz vagy egy fal mezőn tartózkodik, akkor meghal. (Bombáról leléphet.)
  - Akadály: a játékos lehelyezhet akadályokat, amelyek úgy viselkednek, mint a dobozok, azonban ezekből bónusz (power-up) sosem kerül elő. Maximálisan 3 akadály lehelyezhető le egy játékos által. (Ha felrobbantásra kerülnek, lehelyezhető új.) Ez a képesség halmozható.
- Hátráltató bónuszok:
  - A játékos karakterének sebessége 5mp-ig lecsökkenn.
  -A játékos által lehelyezett bombák hatótávja mindössze 1 mező egy 10mp-ig.
  -A játékos nem tud bombákat lehelyezni egy 10mp-ig.
  -A játékos karaktere azonnal lehelyezi a bombákat, amint tudja (szabad mezőn áll és tud leehelyezni bombát). Ez a hátráltatás is csak 5mp-ig fejti ki hatását.

**A játék vége**

Amennyiben valamelyik játékos felrobban vagy egy szörny elkapja, a játék még 5mp-ig folytatódig. Ha ezen idő alatt a másik játékos életben tud maradni, akkor megnyerte a játszmát. Ha a másik játékos is meghal ezen idő alatt, akkor a játék döntetlen eredménnyel végződik. A játék 3 pontig (győzelem után kap a játékos pontot) megy a játék.