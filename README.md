# Oracle SQL — ściąga

## 1. Model wykonania, CTE, specyfika Oracle

**Kolejność ewaluacji pojedynczego bloku:**
`FROM / JOIN` -> `WHERE` -> `GROUP BY` -> `HAVING` -> `SELECT` (tu liczą się też okna `OVER`) -> `DISTINCT` -> `ORDER BY` -> `FETCH`

- Alias z `SELECT` i wynik funkcji okna **nie istnieją** jeszcze w `WHERE`, `GROUP BY` ani `HAVING` tego samego bloku — widać je dopiero w `ORDER BY`.
- **CTE (`WITH`):** nazwana tabela pośrednia (lokalny widok ważny w obrębie jednej instrukcji). Zamyka jeden potok 1..7, dzięki czemu kolejny blok czyta policzone kolumny (okna, sumy, aliasy) już na etapie `FROM` i może po nich robić `WHERE` albo kolejne `GROUP BY`. Między kolejnymi CTE stawiasz przecinek, **nie** piszesz drugi raz `WITH`:
  ```sql
  WITH A AS (SELECT ...),
       B AS (SELECT ... FROM A)
  SELECT ... FROM B;
  ```

**Pułapki Oracle:**
- **Zakaz `AS` przy aliasach tabel:** `FROM rejs r` (OK), `FROM rejs AS r` (`ORA-00933`). Przy kolumnach `AS` działa normalnie (`wyrazenie AS alias`), a w `WITH` kierunek jest odwrotny (`WITH nazwa AS (...)`).
- **Przecinek w `FROM a, b` to `CROSS JOIN`:** operator iloczynu kartezjańskiego $A \times B$, nie "lista importowanych tabel". Nieużywana tabela w `FROM` pomnoży każdy wiersz wyniku przez swoją liczność (a pusta wyzeruje wynik).
- **`GROUP BY` jest czysto składniowy (`ORA-00979`):** Oracle nie wnioskuje zależności funkcyjnych z klucza głównego. Każda kolumna użyta w `SELECT`/`HAVING`/`ORDER BY` poza funkcją agregującą musi być literalnie wypisana w `GROUP BY`.
- **`ORDER BY ... DESC` stawia `NULL` na samej górze:** Oracle traktuje `NULL` jak $+\infty$, więc `ASC` daje `NULL` na końcu, a `DESC` na początku. Zawsze dopisuj `NULLS LAST`, jeśli sortowana kolumna może być `NULL`.
- **`NOT IN` z choć jednym `NULL` daje 0 wierszy:** `x NOT IN (1, NULL)` znaczy `(x != 1) AND (x != NULL)`. Człon `x != NULL` daje `UNKNOWN`, więc koniunkcja nigdy nie jest `TRUE` (`WHERE` wszystko wyrzuca). Zamiast `NOT IN` zawsze używaj `NOT EXISTS`.
- **Pusty napis `''` = `NULL`.**
- **Brak `LIMIT`:** używaj `FETCH FIRST n ROWS ONLY` albo `FETCH FIRST n ROWS WITH TIES` (po `ORDER BY`).
- **Brak typu `BOOLEAN` w zapytaniach:** koduj `1`/`0` przez `CASE`.

**`sqlplus` (w drugim oknie):**
```sql
DESC tabela;                  -- schemat: kolumny, typy i czy jest NOT NULL w DDL
SET LINESIZE 200 PAGESIZE 100 -- bez średnika; wyłącza łamanie wierszy i powtarzanie nagłówków
```

---

## 2. NULL, funkcje skalarne, COUNT, daty, zbiory

`NULL` działa jak `Option<T>`. Pięć jedynych źródeł `NULL`:
1. Brak `NOT NULL` w DDL (definicji tabeli w `CREATE TABLE` — sprawdzisz przez `DESC tabela;`).
2. Każda kolumna z prawej strony `LEFT JOIN` (nawet jeśli w tabeli bazowej ma `NOT NULL`).
3. `SUM`, `AVG`, `MIN`, `MAX` liczone po samych `NULL`-ach lub pustej tabeli (zwracają `NULL`, nie `0`).
4. Brzeg partycji w `LAG`/`LEAD` (pierwszy/ostatni wiersz bez podanej wartości domyślnej).
5. `CASE WHEN ... THEN ... END` bez gałęzi `ELSE`.

**Propagacja:**
- Arytmetyka (`+`, `-`, `*`, `/`) propaguje `NULL`.
- Porównania (`=`, `!=`, `<`, `<=`, `>`) z `NULL` zwracają `UNKNOWN`. `WHERE` i `HAVING` przepuszczają wyłącznie `TRUE`. W `CASE WHEN cond THEN a ELSE b END` wartość `UNKNOWN` spada do `ELSE`.
- W `GROUP BY` wszystkie `NULL`-e w kluczu trafiają do jednej wspólnej grupy.

**Funkcje rozpakowujące i ochronne:**
- `NVL(x, 0)` — dokładnie 2 argumenty; jeśli `x IS NULL`, zwraca `0` (`Option::unwrap_or`).
- `COALESCE(x, y, 0)` — dowolna liczba argumentów; zwraca pierwszy nie-`NULL` od lewej.
- `NULLIF(y, 0)` — zwraca `NULL` gdy `y = 0`, inaczej `y`. Ochrona przed dzieleniem przez zero (`ORA-01476`): `x / NULLIF(y, 0)` daje bezpiecznie `NULL`.
- `GREATEST(a, b)` / `LEAST(a, b)` — **zwracają `NULL`, jeśli dowolny argument to `NULL`** (owijaj argumenty w `NVL`).

**`COUNT` (nigdy nie zwraca `NULL`, dla pustej grupy daje `0`):**
- `COUNT(*)` — liczy wszystkie **wiersze** w grupie. Pułapka po `LEFT JOIN`: niedopasowany wiersz ma postać `(s.id, NULL)`, więc grupa ma 1 wiersz i `COUNT(*)` zwraca błędne `1`.
- `COUNT(prawa.kol)` — liczy tylko nie-`NULL`-owe wartości w kolumnie. Dla `(s.id, NULL)` zwraca poprawne `0`.
- `COUNT(DISTINCT kol)` — liczba unikalnych, nie-`NULL`-owych wartości.

**`CASE` (skalarny operator trójargumentowy `cond ? a : b`):**
Liczy się osobno dla każdego wiersza i zwraca jedną wartość skalarną w stałej kolumnie:
```sql
CASE WHEN warunek THEN wartosc_1 ELSE wartosc_2 END AS alias
```

**Daty (`DATE` przechowuje datę i czas co do sekundy):**
- Literał: `DATE '2014-09-01'` (niezależny od ustawień sesji).
- Różnica: `d2 - d1` to liczba **dni** jako ułamek (12h = `0.5`); `d + 7` dodaje 7 dni.
- Wyciąganie części: `EXTRACT(YEAR FROM d)`, `EXTRACT(MONTH FROM d)`, `EXTRACT(DAY FROM d)`.
- Lata/miesiące: `ADD_MONTHS(d, 36)` (uwzględnia lata przestępne; "ma >= 3 lata": `ADD_MONTHS(ur, 36) <= SYSDATE`), `MONTHS_BETWEEN(d2, d1)`, `SYSDATE` (teraz).
- Młodsza osoba ma **większą** datę urodzenia (`ur_mlodszy > ur_starszy`).

**Operatory zbiorowe (zgodna liczba i typy kolumn; nazwy kolumn zawsze z 1. gałęzi):**
- `UNION ALL` — suma wielozbiorów ($\uplus$), zachowuje duplikaty (domyślny wybór do zdarzeń/bilansów/rekurencji).
- `UNION` — suma zbiorów ($\cup$), usuwa duplikaty (sortuje/haszuje — psuje sumy, jeśli dwa różne zdarzenia mają ten sam wiersz).
- `INTERSECT` — część wspólna ($\cap$).
- `MINUS` — różnica zbiorów ($A \setminus B$; w Oracle `MINUS` zamiast `EXCEPT`).

---

## 3. Normalizacja wejścia i pełna dziedzina

### Bilans / przepływy `+` i `-` z zachowaniem zer
**Kiedy:** bilans portów, konsumpcja (`prod + imp - eks`), odpady (`kons - prod`).
**Jak działa:** każda gałąź `UNION ALL` emituje parę `(klucz, delta)`. Trzecia gałąź dokłada element neutralny `0` ze słownika — dzięki temu puste klucze nie znikają i nie trzeba `LEFT JOIN` ani `NVL`.
```sql
WITH Zdarzenia AS (
  SELECT dokad AS port,  ilosc AS d FROM rejs JOIN manifest ON numer = rejs -- przywóz (+)
  UNION ALL
  SELECT skad,          -ilosc      FROM rejs JOIN manifest ON numer = rejs -- wywóz (-)
  UNION ALL
  SELECT nazwa,          0          FROM port                               -- gwarancja 0 dla pustych
)
SELECT port, SUM(d) AS bilans
FROM Zdarzenia
GROUP BY port
ORDER BY bilans DESC;
```
*(Optymalizacja: żeby nie robić `rejs JOIN manifest` dwa razy, wrzuć to złączenie raz do 1. CTE z `GROUP BY skad, dokad` i `SUM(ilosc)`, a potem czytaj je dwukrotnie w `Zdarzenia`.)*

### Normalizacja symetrycznej tabeli (np. `gra(g1, g2, wynik)`)
**Kiedy:** strony relacji są zamienne w zależności od kolumny `wynik` (1 = wygrał `g1`, 2 = wygrał `g2`, `NULL` = remis).
**Jak działa:** oba `CASE` wykonują się dla każdego wiersza naraz — wynik ma zwykłe, płaskie kolumny `(wyg, prz)` w każdym wierszu. Raz prostujesz tabelę w CTE i dalej nie piszesz wszędzie `OR`.
```sql
WITH Wygrane AS (
  SELECT CASE WHEN wynik = 1 THEN g1 ELSE g2 END AS wyg,
         CASE WHEN wynik = 1 THEN g2 ELSE g1 END AS prz,
         czas, data
  FROM gra
  WHERE wynik IS NOT NULL -- wyrzuca remisy
)
SELECT * FROM Wygrane;
```

### "Dla każdego X" z zachowaniem zer (`LEFT JOIN`)
**Kiedy:** trzeba wypisać wszystkie rekordy ze słownika, nawet jeśli mają 0 pasujących faktów.
**Pułapka:** filtr na **prawą** tabelę (`f.typ = 'X'`) **musi** być w `ON`, nie w `WHERE`. W `WHERE` warunek `NULL = 'X'` daje `UNKNOWN` i kasuje niedopasowane wiersze (cofając `LEFT JOIN` do zwykłego `JOIN`).
```sql
SELECT s.id,
       COUNT(f.id) AS ile,          -- kolumna z prawej tabeli (NIE COUNT(*), bo da 1 dla braku dopasowań!)
       NVL(SUM(f.val), 0) AS suma   -- SUM po samych NULL-ach daje NULL, więc NVL(..., 0)
FROM slownik s
LEFT JOIN fakty f ON f.sid = s.id AND f.typ = 'X'
GROUP BY s.id;
```

### Brakujące kombinacje par `(A, B)` = 0 (siatka `CROSS JOIN`)
**Kiedy:** szukasz minimum lub progu ("nie zapewnia 20% na choć jeden składnik"), gdzie brak wiersza w tabeli faktów oznacza `0`. Zwykły `LEFT JOIN` bez `CROSS JOIN` nie wygeneruje brakującej pary `(posilek, substancja)`.
**Jak działa:** najpierw budujesz pełny iloczyn kartezjański `Siatka`, a potem dołączasz fakty przez `LEFT JOIN` (oba `LEFT JOIN`, żeby nie zgubić pary bez produktów ani produktu bez danej substancji).
```sql
WITH Siatka AS (
  SELECT p.id AS posilek, s.nazwa AS subst
  FROM (SELECT DISTINCT posilek AS id FROM obejmuje) p
  CROSS JOIN (SELECT DISTINCT substancja AS nazwa FROM potrzebuje) s
)
SELECT si.posilek, si.subst, NVL(SUM(o.porcje * d.zawartosc), 0) AS ilosc
FROM Siatka si
LEFT JOIN obejmuje o ON o.posilek = si.posilek
LEFT JOIN dostarcza d ON d.produkt = o.produkt AND d.substancja = si.subst
GROUP BY si.posilek, si.subst;
```

### Generator liczb `1..N` (np. 12 miesięcy)
**Kiedy:** "dla każdego miesiąca roku wypisz ..." (nawet gdy w jakimś miesiącu brak danych).
**Jak działa:** `DUAL` to wbudowana 1-wierszowa tabela Oracle; `CONNECT BY LEVEL <= 12` generuje 12 wierszy z kolumną `m` = `1..12`, od której startujesz `LEFT JOIN`.
```sql
WITH Miesiace AS (SELECT LEVEL AS m FROM DUAL CONNECT BY LEVEL <= 12)
```

---

## 4. Agregacja 2-poziomowa i warunkowa

**Zasada anty-fan-out:** nigdy nie łącz dwóch tabel w relacji 1-do-wielu przed `SUM`/`COUNT`, bo złączenie powieli wiersze i zawyży sumy. Najpierw zwiń poziom niższy w CTE (rejs / zwierzę / lokal), potem agreguj wyżej (statek / gatunek / okręg).

```sql
WITH NaRejs AS (
  -- Poziom 1: zwijamy wiele towarów z manifestu do dokładnie 1 wiersza na rejs
  SELECT r.numer, r.statek, s.ladownosc, NVL(SUM(m.ilosc), 0) AS masa
  FROM rejs r
  JOIN statek s ON s.nazwa = r.statek      -- INNER JOIN wyrzuca statki bez rejsów
  LEFT JOIN manifest m ON m.rejs = r.numer -- LEFT JOIN zachowuje puste rejsy z masą 0
  GROUP BY r.numer, r.statek, s.ladownosc  -- Oracle wymaga wszystkich 3 kolumn jawnie
)
-- Poziom 2: agregacja gotowych rejsów po statku
SELECT statek
FROM NaRejs
GROUP BY statek
HAVING SUM(CASE WHEN 2 * masa <= ladownosc THEN 1 ELSE -1 END) >= 0 -- >= połowa rejsów (+1/-1)
ORDER BY SUM(masa) DESC; -- w ORDER BY wolno użyć agregatu, którego nie ma w SELECT
```

**Idiomy agregacji wewnątrz `GROUP BY`:**
- Liczba wierszy spełniających warunek: `COUNT(CASE WHEN cond THEN 1 END)` (zawsze `>= 0`, nigdy `NULL`).
- "Co najmniej połowa wierszy w grupie": `SUM(CASE WHEN cond THEN 1 ELSE -1 END) >= 0`.
- "Wszystkie wiersze w grupie spełniają `cond`": `COUNT(CASE WHEN NOT cond THEN 1 END) = 0`.

---

## 5. Funkcje okna (`OVER`)

Funkcja okna bierze bieżący wiersz + całą tabelę jako kontekst i zwraca **1 skalar na wiersz** (nie zmienia liczby wierszy). `PARTITION BY` dzieli tabelę na rozłączne grupy, `ORDER BY` sortuje wewnątrz grupy. Ponieważ okno liczy się w `SELECT`, filtrujesz po jego wyniku dopiero w zewnętrznym `SELECT` po `WITH`.

### Rankingi — porównanie na wartościach `[10, 8, 8, 5]` (`ORDER BY val DESC`)
| Funkcja | Wynik | Kiedy użyć |
| :--- | :--- | :--- |
| `ROW_NUMBER()` | `1, 2, 3, 4` | Dokładnie `k` wierszy na grupę (arbitralne łamanie remisów) |
| `RANK()` | `1, 2, 2, 4` | Pozycja rankingowa z dziurą; wszyscy liderzy ex-aequo (`WHERE rk = 1`) |
| `DENSE_RANK()` | `1, 2, 2, 3` | Kolejny szczebel wartości mimo remisów (np. "następny na liście") |

```sql
-- Argmax z remisami w każdej grupie (dla dokładnie K wierszy zamień RANK na ROW_NUMBER i <= K)
WITH R AS (
  SELECT grupa, id, val,
         RANK() OVER (PARTITION BY grupa ORDER BY val DESC) AS rk
  FROM Dane
)
SELECT grupa, id FROM R WHERE rk = 1;

-- Udział top-3 elementów w sumie grupy (np. 3 najcięższe towary <= 50% masy rejsu)
-- Musi być ROW_NUMBER (nie RANK): przy 4 towarach po 10 kg bierzemy dokładnie 3, nie 4
WITH R AS (
  SELECT rejs, ilosc,
         ROW_NUMBER() OVER (PARTITION BY rejs ORDER BY ilosc DESC) AS rn
  FROM manifest
)
SELECT rejs
FROM R
GROUP BY rejs
HAVING 2 * SUM(CASE WHEN rn <= 3 THEN ilosc ELSE 0 END) <= SUM(ilosc);

-- Następny szczebel w rankingu (wszyscy ex-aequo, NULL jeśli brak następnego)
-- Musi być DENSE_RANK: po remisie na pozycji 2 kolejny szczebel to zawsze 3 (a.dr + 1)
WITH R AS (
  SELECT towar, kraj, DENSE_RANK() OVER (PARTITION BY towar ORDER BY suma DESC) AS dr
  FROM Eksport
)
SELECT a.kraj, a.towar, b.kraj AS nastepny
FROM R a
LEFT JOIN R b ON a.towar = b.towar AND b.dr = a.dr + 1;
```

### Poprzedni / następny wiersz (`LAG` / `LEAD`)
**Jak działa:** dla $i$-tego wiersza w posortowanej partycji bierze wartość z wiersza $i-1$ (`LAG`) lub $i+1$ (`LEAD`). Na brzegu zwraca `NULL`.
```sql
WITH T AS (
  SELECT statek, skad, poczatek,
         LAG(dokad)  OVER (PARTITION BY statek ORDER BY poczatek) AS pop_dokad,
         LAG(koniec) OVER (PARTITION BY statek ORDER BY poczatek) AS pop_koniec
  FROM rejs
)
SELECT statek, pop_dokad, pop_koniec, skad, poczatek
FROM T
WHERE pop_dokad != skad; -- 1. rejs ma pop_dokad = NULL -> porównanie daje UNKNOWN -> sam odpada
```

### Agregat grupowy doklejony do wiersza (`OVER (PARTITION BY ...)`)
Bez `ORDER BY` liczy wartość po **całej partycji** i dokleja ją do każdego wiersza tej partycji (zastępuje osobne CTE + `JOIN`):
```sql
-- Podział po równo (1/k zasobu lub pensji na każde z k zwierząt / k opiekunów):
-- Krok 1 (w CTE): doklejasz do każdego wiersza (zwierze, opiekun) liczbę opiekunów tego zwierzęcia
SELECT zwierze, opiekun, COUNT(*) OVER (PARTITION BY zwierze) AS k FROM opieka;
-- Krok 2: w kolejnym SELECT dzielisz mieso / k i sumujesz po opiekunie

100 * val / NULLIF(SUM(val) OVER (PARTITION BY okreg), 0) -- procent głosów w okręgu
SUM(kwota) OVER (PARTITION BY zw) - kwota >= koszt        -- czy po usunięciu tego kontraktu nadal starcza
efektywnosc < MAX(efektywnosc) OVER (PARTITION BY towar)  -- ściśle gorszy niż najlepszy inny zakład
COUNT(*) OVER (PARTITION BY kraj) = 1                     -- jedyny reprezentant kraju / wyłączny opiekun
```

---

## 6. Zamiatanie przedziałów (*sweep-line*)

**Kiedy:** maksymalna suma wag aktywnych przedziałów `[p, k]` w jednym momencie (równocześni pracownicy, równoczesne wypływy).
**Jak działa:** każdy przedział `[p, k]` o wadze `w` rozbijasz na dwa zdarzenia: `+w` w punkcie `p` oraz `-w` w punkcie `k`. Sortujesz po czasie `t` i liczysz sumy prefiksowe (`SUM(d) OVER (... ROWS UNBOUNDED PRECEDING)`). Maksimum sumy prefiksowej to wynik.
**Kluczowa różnica w punkcie styku `t`** (np. `[1, 5]` o wadze `10` i `[5, 8]` o wadze `20`):
- **Domknięte `[p, k]`** (styk w `5` liczy się jako równoczesny -> maks `30`): najpierw dodaj start, potem odejmij koniec (`typ = 1` dla startu, `typ = 2` dla końca -> `10 -> 30 -> 20`).
- **Półotwarte `[p, k)`** (koniec w `5` zwalnia zasób przed startem w `5` -> maks `20`): najpierw odejmij koniec, potem dodaj start (`typ = 1` dla końca, `typ = 2` dla startu -> `10 -> 0 -> 20`).

**Dlaczego `ROWS UNBOUNDED PRECEDING`:** domyślną ramką przy `ORDER BY` w oknie jest `RANGE`, która skleja remisy o tym samym kluczu sortowania w jeden blok; jawne `ROWS UNBOUNDED PRECEDING` (skrót od `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`) liczy sumę ściśle wiersz po wierszu.

```sql
WITH Zdarzenia AS (
  SELECT grupa, poczatek AS t, 1 AS typ,  wartosc AS d FROM przedzialy -- start (+)
  UNION ALL
  SELECT grupa, koniec   AS t, 2 AS typ, -wartosc AS d FROM przedzialy -- koniec (-)
),
Stany AS (
  SELECT grupa,
         SUM(d) OVER (
           PARTITION BY grupa
           ORDER BY t ASC, typ ASC
           ROWS UNBOUNDED PRECEDING
         ) AS stan
  FROM Zdarzenia
)
SELECT grupa, MAX(stan) AS maks
FROM Stany
GROUP BY grupa;
```

---

## 7. Kwantyfikatory, pary, równość zbiorów, kompletność

**`NOT EXISTS` i kwantyfikator ogólny ($\forall$):**
`SELECT 1` w środku jest ignorowane — liczy się tylko, czy podzapytanie zwróci choć 1 wiersz.
Prawo De Morgana: $\forall x \in B(a) : P(x) \iff \neg\exists x \in B(a) : \neg P(x)$.
**Pułapka pustego zbioru:** jeśli dla `a` zbiór $B(a)$ jest pusty, samo `NOT EXISTS` daje `TRUE`. Jeśli treść wymaga, by $B(a)$ był niepusty (np. "zbiornik musi przyjmować jakąś wodę"), dopisz `AND EXISTS (SELECT 1 FROM ...)`.

```sql
-- Zbiorniki przyjmujące wodę wyłącznie od ściśle mniejszych (¬∃ większy lub równy)
SELECT z.nazwa
FROM zbiornik z
WHERE NOT EXISTS (
  SELECT 1
  FROM przeplywy p JOIN zbiornik z2 ON z2.nazwa = p.skad
  WHERE p.dokad = z.nazwa AND z2.pojemnosc >= z.pojemnosc -- zaprzeczenie warunku "<"
);
```

**Nieuporządkowane pary bez duplikatów (`a < b`):**
Warunek `o1.posilek < o2.posilek` jednocześnie usuwa pary `(A, A)` i z pary `(A, B)/(B, A)` zostawia dokładnie jedną.
```sql
-- Pary posiłków mające co najmniej 3 wspólne produkty
SELECT o1.posilek, o2.posilek
FROM obejmuje o1
JOIN obejmuje o2 ON o1.produkt = o2.produkt AND o1.posilek < o2.posilek
GROUP BY o1.posilek, o2.posilek
HAVING COUNT(DISTINCT o1.produkt) >= 3;
```

**Równość niepustych zbiorów ($A = B \iff \vert{}A \cap B\vert{} = \vert{}A\vert{} = \vert{}B\vert{}$):**
CTE `R` liczy rozmiary $\vert{}A\vert{}$ i $\vert{}B\vert{}$; samozłączenie liczy elementy przekroju $A \cap B$; `HAVING` sprawdza równość trzech mocy. *(Pary zakładów o pustych zbiorach nie wejdą w `JOIN` — obsłuż osobno, jeśli trzeba.)*
```sql
WITH R AS (SELECT zaklad, COUNT(DISTINCT towar) AS n FROM konsumuje GROUP BY zaklad)
SELECT k1.zaklad, k2.zaklad
FROM konsumuje k1
JOIN konsumuje k2 ON k1.towar = k2.towar AND k1.zaklad < k2.zaklad
JOIN R r1 ON r1.zaklad = k1.zaklad
JOIN R r2 ON r2.zaklad = k2.zaklad
GROUP BY k1.zaklad, k2.zaklad, r1.n, r2.n -- r1.n, r2.n wymagane przez Oracle, bo użyte w HAVING
HAVING COUNT(DISTINCT k1.towar) = r1.n AND r1.n = r2.n;
```

**Brak pełnego pokrycia $L \times K$:**
Zaprzeczenie "wszystkie lokale przekazały wyniki wszystkich kandydatów" to "istnieje para `(kandydat, lokal)` w tym okręgu, której brak w `wynik`".
```sql
SELECT DISTINCT k.okreg
FROM kandydat k
JOIN lokal l ON l.okreg = k.okreg -- generuje wszystkie oczekiwane pary w okręgu
WHERE NOT EXISTS (
  SELECT 1 FROM wynik w WHERE w.kandydat = k.id AND w.lokal = l.id
);
```

---

## 8. Rekurencyjne `WITH` w Oracle

**Model wykonania:** baza (przed `UNION ALL`) produkuje front $\Delta_0$; każda iteracja podstawia w kroku rekurencyjnym (po `UNION ALL`) wyłącznie poprzedni front $\Delta_i$, wylicza $\Delta_{i+1}$ i dokłada do wyniku; stop gdy $\Delta_{i+1} = \emptyset$.

**Sztywne reguły Oracle:**
1. **Bez słowa `RECURSIVE`** — samo `WITH`.
2. **Obowiązkowa lista nazw kolumn:** `WITH R(a, b) AS (...)`.
3. **Wyłącznie `UNION ALL`** między bazą a krokiem.
4. **W kroku rekurencyjnym zakazane:** `DISTINCT`, `GROUP BY`, `HAVING`, `ORDER BY`, agregaty, `LEFT/RIGHT JOIN` do `R`. Wszystkie redukcje (`MIN`, `MAX`, `COUNT(DISTINCT ...)`) robisz w **zewnętrznym** `SELECT`.
5. **Detekcja cykli:** `CYCLE kol SET is_cyc TO '1' DEFAULT '0'` stawiasz zaraz za `)` definicji CTE (przed przecinkiem do kolejnego CTE lub zewnętrznym `SELECT`). Kolumny `is_cyc` **nie** wpisujesz w nagłówku `WITH R(...)` — Oracle dodaje ją sam. Gdy wartość `kol` powtórzy się na bieżącej ścieżce, wiersz dostaje `is_cyc = '1'` i **nie wchodzi** do następnego frontu (gałąź umiera).

### A. Domknięcie przechodnie / osiągalność (graf może mieć cykle)
**Jak działa:** baza = krawędzie długości 1; krok = przedłużenie ścieżki o 1 krawędź; `CYCLE` przerywa pętle; na zewnątrz `LEFT JOIN` zachowuje wierzchołki z wynikiem `0`, `akt_v != w.id` wyklucza powrót do samego siebie, a `COUNT(DISTINCT ...)` zlicza wierzchołki raz mimo wielu ścieżek.
```sql
WITH Osiagalne(start_v, akt_v) AS (
  SELECT v1, v2 FROM krawedzie
  UNION ALL
  SELECT o.start_v, k.v2
  FROM Osiagalne o JOIN krawedzie k ON k.v1 = o.akt_v
)
CYCLE akt_v SET is_cyc TO '1' DEFAULT '0'
SELECT w.id, COUNT(DISTINCT o.akt_v) AS ile
FROM wierzcholki w
LEFT JOIN Osiagalne o ON o.start_v = w.id AND o.akt_v != w.id
GROUP BY w.id
ORDER BY ile DESC, w.id ASC;
```

### B. Osiągalność w grafie czasowym (epidemia)
**Jak działa:** przejście `r.poczatek > i.koniec` wymusza ściśle rosnący czas, więc cykle są niemożliwe (nie trzeba `CYCLE`). Wirus może dotrzeć do portu wieloma ścieżkami — zewnętrzne `MIN(koniec)` wyznacza pierwszy moment infekcji.
```sql
WITH Inf(numer, dokad, koniec) AS (
  SELECT numer, dokad, koniec FROM rejs WHERE numer = 111
  UNION ALL
  SELECT r.numer, r.dokad, r.koniec
  FROM Inf i JOIN rejs r ON r.skad = i.dokad AND r.poczatek > i.koniec
)
SELECT dokad, MIN(koniec) AS czas_infekcji
FROM Inf
GROUP BY dokad;
```

### C. Ścieżka krytyczna w DAG-u (minimalny czas realizacji = najdłuższa ścieżka)
**Matematyka:** najwcześniejsze zakończenie zadania $v$ to $T(v) = \text{czas}(v) + \max_{(u \to v)} T(u)$, czyli długość najdłuższej ścieżki ważonej kończącej się w $v$.
**Jak działa:** w bazie startujesz **tylko od źródeł** (`NOT EXISTS` poprzednik), żeby nie generować zbędnych sufiksów; krok wydłuża ścieżkę i dodaje czas kolejnego zadania; na zewnątrz `MAX(czas)` daje minimalny czas całego projektu.
*(Dla przepływów: wierzchołkami są same przepływy, krawędź $p_1 \to p_2$ istnieje gdy $p_2$ musi czekać na $p_1$, np. `p2.dokad = p1.skad`.)*
```sql
WITH Sciezki(projekt, akt, czas) AS (
  SELECT z.projekt, z.id, z.czas
  FROM zadanie z
  WHERE NOT EXISTS (SELECT 1 FROM zalezy d WHERE d.zadanie = z.id) -- tylko stopień wejściowy 0
  UNION ALL
  SELECT s.projekt, z.id, s.czas + z.czas
  FROM Sciezki s
  JOIN zalezy d ON d.od_czego = s.akt
  JOIN zadanie z ON z.id = d.zadanie
)
SELECT projekt, MAX(czas) AS min_czas
FROM Sciezki
GROUP BY projekt;
```

---

## 9. Checklista przed wysłaniem

1. **"Dla każdego X"** — czy X bez dopasowań przetrwał (`LEFT JOIN` / `UNION ALL` z `0` / `CROSS JOIN` / `DUAL CONNECT BY`)?
2. **`LEFT JOIN`** — czy filtr na prawą tabelę jest w `ON` (nie w `WHERE`), czy masz `COUNT(prawa.kol)` zamiast `COUNT(*)` i `NVL(SUM(...), 0)`?
3. **Fan-out** — czy `JOIN` 1-do-wielu przed `SUM`/`COUNT` nie powielił wierszy?
4. **`NULL` i remisy** — `NULLS LAST` przy `ORDER BY ... DESC`, `NOT EXISTS` zamiast `NOT IN`, właściwy ranking (`ROW_NUMBER` vs `RANK` vs `DENSE_RANK`) i sortowanie wtórne.
5. **Pusty przypadek w `∀`** — czy dla pustego zbioru `NOT EXISTS` ma dać `TRUE`, czy trzeba `AND EXISTS`?
6. **Składnia Oracle** — brak `AS` przy aliasach tabel, `UNION ALL`, brak `RECURSIVE`, wszystkie niezagregowane kolumny w `GROUP BY`.