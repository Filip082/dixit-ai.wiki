## Połączenie

Socket.IO. Autoryzacja przez cookie `token` (JWT ustawiane przez `/api/auth/login`). Jeśli brak tokena → połączenie odrzucone.

---

## REST API (autoryzacja)

```
POST /api/auth/register   { login, password, email? }
POST /api/auth/login      { login, password }         → ustawia cookie token
POST /api/auth/logout
GET  /api/auth/me                                      → { username, id }
```

---

## Eventy wysyłane przez FRONTEND

### Lobby

**`join_room`** — dołącz do pokoju (lobby lub reconnect do trwającej gry)
```js
{ room_id: "uuid" }
```

**`leave_room`** — opuść lobby (tylko gdy gra jeszcze nie wystartowała)
```js
// brak payload
```

**`start_game`** — host rozpoczyna grę (wymaga ≥ 4 graczy w pokoju)
```js
// brak payload
```

### Gra

**`submit_prompt`** — narrator wybiera kartę i hasło
```js
{ card_id: "uuid", prompt: "jakieś skojarzenie" }
```

**`submit_card`** — pozostali gracze wybierają kartę
```js
{ card_id: "uuid" }
```

**`submit_vote`** — gracze głosują na kartę narratora
```js
{ submission_id: "uuid" }
```

---

## Eventy wysyłane przez BACKEND

### `roomUpdated` — stan lobby
```js
{
  room_id: "uuid",
  status: "waiting",          // "waiting" | "active"
  host_user_id: "uuid",
  max_players: 6,
  players: [
    { id: "uuid", username: "Ala", is_bot: false, online: true }
  ]
}
```

### `gameStateUpdate` — główny event stanu gry (po każdej zmianie fazy)
```js
{
  phase: "prompting",          // "prompting" | "submitting" | "voting" | "scoring"
  round_number: 1,
  narrator_player_id: "uuid",
  is_narrator: false,          // czy TEN gracz jest narratorem w tej rundzie
  prompt: null,                // null w fazie "prompting", string w pozostałych
  hand: [ { id, image_url, ... } ],          // karty w ręce gracza (tylko jego)
  cards_on_table: null,        // null w prompting/submitting; tablica w voting/scoring
  players: [
    { id, username, is_bot, score }
  ],
  game_id: "uuid"
}
```

**`cards_on_table`** różni się w zależności od fazy:

*Voting* — karty przetasowane, bez informacji kto co zagrał:
```js
[
  { submission_id: "uuid", card: { id, image_url } }
]
```

*Scoring* — pełna informacja, kto zagrał co i kto na co głosował:
```js
[
  {
    submission_id: "uuid",
    card: { id, image_url },
    player_id: "uuid",
    is_narrator_card: true,
    votes: ["uuid", "uuid"]    // player_id-y tych, którzy zagłosowali na tę kartę
  }
]
```

### `roundSkipped` — narrator nie podał hasła w czasie
```js
{ reason: "narrator_timeout" }
```

### `gameEnded` — gra zakończona
```js
{
  winners: ["uuid"],          // może być więcej przy remisie
  scores: [ { player_id, score } ]
}
```

### `error` — każdy błąd walidacji
```js
{ message: "Opis błędu po polsku" }
```

---

## Przepływ gry

```
join_room
  └─ roomUpdated (wszyscy w lobby)

start_game (host)
  └─ gameStateUpdate { phase: "prompting" }   ← narrator ma 40s

submit_prompt (narrator)
  └─ gameStateUpdate { phase: "submitting" }  ← pozostali mają 30s

submit_card (każdy gracz, nie narrator)       ← po ostatnim graczu:
  └─ gameStateUpdate { phase: "voting" }      ← wszyscy mają 20s

submit_vote (każdy gracz, nie narrator)       ← po ostatnim głosie:
  └─ gameStateUpdate { phase: "scoring" }     ← 5s na wyświetlenie wyników
       └─ gameStateUpdate { phase: "prompting" }  ← nowa runda, nowy narrator
            lub
       └─ gameEnded
```

**Timery** — jeśli gracz nie zdąży, backend działa automatycznie:
- Narrator bez hasła (40s) → runda pomijana, brak punktów, `roundSkipped`
- Gracz bez karty (30s) → losowa karta z jego ręki
- Gracz bez głosu (20s) → brak punktów bonusowych za tę rundę

---

## Uwagi

- `join_room` działa też jako reconnect — jeśli strona się odświeżyła, a gra trwa, po `join_room` przychodzi od razu `gameStateUpdate` z aktualnym stanem
- Pokój jest tworzony przez oddzielne REST API (jeszcze nie zaimplementowane) — frontend potrzebuje `room_id` żeby wysłać `join_room`
- Karty w `hand` znikają z listy gdy gracz je zagra — nie trzeba tego śledzić po stronie klienta
