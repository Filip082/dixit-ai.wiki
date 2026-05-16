# Dokumentacja API Dixit Bot

## Przegląd

API Dixit Bot dostarcza enpointy do generowania wskazówek z obrazów i wyboru najlepiej pasującej karty z zestawu do wskazówki. Obsługuje wiele metod wprowadzania danych (identyfikatory bazy danych lub obrazy zakodowane w base64) oraz wiele języków.

**Bazowy URL:** `http://localhost:8000`

---

## Autoryzacji

Obecnie API nie wymaga autoryzacji. Klucz `GEMINI_API_KEY` musi być ustawiony w pliku `.env` na serwerze.

---

## Endpointy

### 1. Generuj Wskazówkę (Język Domyślny - Polski)

Wygeneruj wskazówkę dla obrazu w języku polskim.

**Endpoint:** `POST /generate-prompt/`

**Treść Żądania:**
```json
{
  "image_id": "uuid (opcjonalnie)",
  "image_b64": "base64_string (opcjonalnie)"
}
```

**Parametry:**
- `image_id` (UUID, opcjonalnie): Identyfikator obrazu karty w bazie danych
- `image_b64` (string, opcjonalnie): Dane obrazu zakodowane w base64
- **Dokładnie jeden** z `image_id` lub `image_b64` musi być podany

**Odpowiedź:**
```json
{
  "clue": "string"
}
```

**Kody Statusu:**
- `200 OK`: Sukces
- `400 Bad Request`: Niepoprawne wejście (brakujące lub oba parametry podane, niepoprawny base64)
- `404 Not Found`: Identyfikator karty nie znaleziony w bazie danych
- `500 Internal Server Error`: Błąd API Gemini
- `502 Bad Gateway`: Pobieranie obrazu nie powiodło się

**Przykłady:**

Po identyfikatorze bazy danych:
```bash
curl -X POST "http://localhost:8000/generate-prompt/" \
  -H "Content-Type: application/json" \
  -d '{"image_id":"9f5d7e2d-8c28-4f6f-8a8d-1bbd6f8d4e0c"}'
```

Po obrazie w base64:
```bash
base64 -w0 card.png | jq -R -s '{image_b64: .}' | \
  curl -X POST "http://localhost:8000/generate-prompt/" \
  -H "Content-Type: application/json" \
  --data-binary @-
```

---

### 1. Generuj Wskazówkę

Wygeneruj wskazówkę dla obrazu w określonym języku.

**Endpoint:** `POST /generate-prompt/{lang}`

**Parametry Ścieżki:**
- `lang` (string, opcjonalny): Kod języka (np. `en`, `fr`, `de`, `pl`) domyślny `pl`.

**Treść Żądania:**
```json
{
  "image_id": "uuid (opcjonalnie)",
  "image_b64": "base64_string (opcjonalnie)"
}
```

**Parametry:**
- `image_id` (UUID, opcjonalnie): Identyfikator obrazu karty w bazie danych
- `image_b64` (string, opcjonalnie): Dane obrazu zakodowane w base64
- **Dokładnie jeden** z `image_id` lub `image_b64` musi być podany

**Odpowiedź:**
```json
{
  "clue": "string"
}
```

**Kody Statusu:**
- `200 OK`: Sukces
- `400 Bad Request`: Niepoprawne wejście (brakujące lub oba parametry podane, niepoprawny base64)
- `404 Not Found`: Identyfikator karty nie znaleziony w bazie danych
- `500 Internal Server Error`: Błąd API Gemini
- `502 Bad Gateway`: Pobieranie obrazu nie powiodło się

**Przykłady:**

Po identyfikatorze bazy danych:
```bash
curl -X POST "http://localhost:8000/generate-prompt/" \
  -H "Content-Type: application/json" \
  -d '{"image_id":"9f5d7e2d-8c28-4f6f-8a8d-1bbd6f8d4e0c"}'
```

Po obrazie w base64:
```bash
base64 -w0 card.png | jq -R -s '{image_b64: .}' | \
  curl -X POST "http://localhost:8000/generate-prompt/" \
  -H "Content-Type: application/json" \
  --data-binary @-
```

Angielski (po ID):
```bash
curl -X POST "http://localhost:8000/generate-prompt/en" \
  -H "Content-Type: application/json" \
  -d '{"image_id":"9f5d7e2d-8c28-4f6f-8a8d-1bbd6f8d4e0c"}'
```

Angielski (po base64):
```bash
base64 -w0 card.png | jq -R -s '{image_b64: .}' | \
  curl -X POST "http://localhost:8000/generate-prompt/fr" \
  -H "Content-Type: application/json" \
  --data-binary @-
```

---

### 2. Wybierz Kartę

Wybierz najlepiej pasującą kartę z zestawu na podstawie wskazówki.

**Endpoint:** `POST /choose-card`

**Treść Żądania:**
```json
{
  "clue": "string (wymagany)",
  "image_ids": ["uuid", "uuid", ...] (opcjonalnie),
  "images_b64": ["base64_string", "base64_string", ...] (opcjonalnie)
}
```

**Parametry:**
- `clue` (string, wymagany): Wskazówka do dopasowania do obrazów (minimum 1 znak)
- `image_ids` (tablica UUID, opcjonalnie): Identyfikatory obrazów kart w bazie danych
- `images_b64` (tablica string, opcjonalnie): Dane obrazów zakodowane w base64
- **Dokładnie jeden** z `image_ids` lub `images_b64` musi być podany
- **Co najmniej jeden obraz** musi być podany

**Odpowiedź:**
```json
{
  "best_index": 0,
  "probabilities": [0.23, 0.67, 0.10]
}
```

**Pola Odpowiedzi:**
- `best_index` (integer): Indeks najlepiej pasującej karty (liczony od 0)
- `probabilities` (tablica float): Prawdopodobieństwo dopasowania dla każdego obrazu (skala 0-1, suma=1)

**Kody Statusu:**
- `200 OK`: Sukces
- `400 Bad Request`: Niepoprawne wejście (brakująca wskazówka, oba lub żaden parametr podane, niepoprawny base64)
- `404 Not Found`: Co najmniej jeden identyfikator karty nie znaleziony w bazie danych
- `500 Internal Server Error`: Błąd przetwarzania
- `502 Bad Gateway`: Pobieranie obrazu nie powiodło się

**Przykłady:**

Po identyfikatorach bazy danych:
```bash
curl -X POST "http://localhost:8000/choose-card" \
  -H "Content-Type: application/json" \
  -d '{
    "clue": "księżycowe wspomnienia twojego imienia",
    "image_ids": [
      "9f5d7e2d-8c28-4f6f-8a8d-1bbd6f8d4e0c",
      "4d4f66c5-11f9-4c8d-96b8-0b7ff77f2b2c",
      "57a4e9fd-e03e-4df2-89f8-46d2e6d109af"
    ]
  }'
```

Po obrazach w base64:
```bash
A=$(base64 -w0 img1.png)
B=$(base64 -w0 img2.png)
C=$(base64 -w0 img3.png)

jq -n --arg clue "księżycowe wspomnienia twojego imienia" \
      --arg a "$A" --arg b "$B" --arg c "$C" \
      '{clue:$clue, images_b64:[$a,$b,$c]}' | \
  curl -X POST "http://localhost:8000/choose-card" \
  -H "Content-Type: application/json" \
  --data-binary @-
```

---

## Odpowiedzi Błędów

Wszystkie błędy zwracają obiekt JSON z polem `detail`:

```json
{
  "detail": "Opis błędu"
}
```

**Typowe Komunikaty Błędów:**
- `"Provide exactly one of 'image_id' or 'image_b64'."` — Oba lub żaden parametr podane
- `"Card with id {uuid} was not found."` — Identyfikator karty nie istnieje w bazie danych
- `"Invalid base64 image"` — Ciąg base64 jest zniekształcony
- `"Invalid image file."` — Format obrazu nie jest obsługiwany
- `"GEMINI_API_KEY is not set."` — Problem z konfiguracją serwera
- `"Failed to download image: ..."` — Błąd sieci podczas pobierania z URL

---

## Konfiguracja i Wdrażanie

### Programowanie Lokalne
```bash
# Zainstaluj zależności
uv sync

# Pobierz model
uv run python src/setup.py

# Uruchom serwer
uv run uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

### Docker

> [!CAUTION]
> Pierwsze uruchomienie kontenera może zająć nawet godzinę. 

```bash
# Z docker-compose (programowanie)
docker-compose -f docker-compose.dev.yml up bot

# Produkcja
docker-compose up bot
```

### Zmienne Środowiskowe
```
GEMINI_API_KEY=<twój-klucz-gemini-api>
DATABASE_URL=postgresql://użytkownik:hasło@host:5432/baza_danych
```

---

## Ograniczenie Szybkości

Obecnie nie ma wdrożonego ograniczenia szybkości. Bądź uprzejmy przy wysyłaniu żądań, aby uniknąć przekroczenia limitów przyddziału API.

---

## Uwagi

- Przetwarzanie obrazów odbywa się na serwerze; obsługuje PNG, JPG i większość popularnych formatów obrazów
- Model OpenCLIP wymaga ~1GB przestrzeni dyskowej na wagi modelu
- Kodowanie base64 może spowodować bardzo duże ładunki żądań; w miarę możliwości rozważ używanie identyfikatorów z bazy danych
