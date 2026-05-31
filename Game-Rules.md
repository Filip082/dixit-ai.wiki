# Dixit AI Online — Zasady gry

## Ogólny opis

Gra dla **minimum 4** i **maksymalnie 6** graczy na rozgrywkę. W każdej rozgrywce jest opcja dodania botów AI. Nie ma opcji rozpoczęcia gry, póki nie uczestniczy w niej min. 4 graczy i/lub botów AI.

---

## Przebieg rundy

W pierwszej rundzie narrator zostaje wybrany losowo.

### 1. Narrator

Narrator wybiera 1 z 6 swoich kart i podaje skojarzenie związane z jej treścią (max **8 słów** — dopuszczalne wielkie litery i emotikony). Skojarzenie nie może być zbyt oczywiste — wtedy narrator nie zdobędzie punktów. Czas: **40 sekund**.

> Jeśli narrator nie poda skojarzenia (pusty prompt, nawet jeśli wybrał kartę), runda jest pomijana. Wyświetlany jest ekran punktacji na 5 sek.

### 2. Gracze

Każdy z pozostałych graczy wybiera 1 z 6 swoich kart — tę, która jego zdaniem najlepiej obrazuje prompt narratora. Czas: **30 sekund**.

Po upływie czasu wybierana jest losowa karta z decku gracza.

### 3. Głosowanie

Wszystkie wybrane karty są wyświetlane w losowej kolejności. Celem każdego gracza (poza narratorem) jest wskazanie karty należącej do narratora. Czas: **20 sekund**.

> Gracz może nie wskazać żadnej karty — traci wtedy prawo do punktów bonusowych za głosy oddane na jego kartę w tej rundzie.

---

## Punktacja po rundzie

### Przypadek 1 — wszyscy zgadli **lub** nikt nie zgadł

| Rola | Punkty |
|------|--------|
| Narrator | +0 |
| Wszyscy pozostali gracze | +2 |

### Przypadek 2 — tylko część graczy zgadła

| Rola | Punkty |
|------|--------|
| Narrator | +3 |
| Gracze którzy zgadli | +3 |
| Gracze którzy nie zgadli | +0 |
| Bonus za głosy na czyjąś kartę* | +1 za każdy głos |

> \* Bonus nie przysługuje narratorowi ani graczowi, który nie oddał głosu w fazie głosowania.

### Skrótowo (pseudokod)

```
if (wszyscy zgadli) or (nikt nie zgadł):
    narrator        += 0
    pozostali       += 2
else:
    narrator                       += 3
    gracze którzy zgadli           += 3
    gracze którzy nie zgadli       += 0
    bonus za głosy na czyjąś kartę += 1 pkt / głos *
```

---

## Koniec rundy

Punkty są sumowane i wyświetlane. Każdy gracz dobiera 1 kartę (aby mieć ich znów 6). Narratorem zostaje kolejny gracz.

---

## Koniec gry

Gra kończy się po rundzie, w której:
- **Klasyczna wersja:** co najmniej jeden gracz osiągnął **30 punktów**, lub
- **Wersja na rundy:** upłynęła zadana przed grą liczba rund (min. 2).

W przypadku remisu zwycięstwo jest współdzielone.

---

## Waluta wewnętrzna

```
Monety += punkty_końcowe × 10 + 50 (jeśli gracz jest zwycięzcą)
```

---

## Uwagi projektowe

- Gdy narrator nie poda skojarzenia, nie ma sensu go karać ani generować hasła AI — zasady punktacji są wystarczająco zbalansowane, by gracz mógł wygrać mimo pominięcia roli narratora.
- Gracz, który nie oddał głosu w fazie głosowania, nie powinien otrzymywać punktów bonusowych za głosy na jego kartę — traktowane jest to jako nieuczestniczenie w rundzie.
