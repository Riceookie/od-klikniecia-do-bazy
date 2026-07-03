# Od kliknięcia do bazy — pełna ścieżka

**Zadanie:** wybrać dowolną akcję z używanej aplikacji i rozpisać jej pełną
ścieżkę w 5 krokach: **formularz → wysłanie → walidacja → zapis → odświeżenie**.

**Wybrana akcja:** „**Dodaj serial do mojej listy**" w moim projekcie **Serialoteka**
(Next.js App Router + Supabase). Użytkownik wyszukuje serial i klika „Dodaj",
a tytuł ma trafić do bazy na jego prywatną listę.
Repo: https://github.com/Riceookie/serialoteka

## Skrót całej drogi

```
[klik „Dodaj"] → authFetch POST /api/watchlist (+token)
      1                      2
                → serwer sprawdza: token? JSON? tytuł? duplikat?
                             3
                → insert do tabeli watchlist → 201 z rekordem
                             4
                → komunikat „Dodano…”, lista przeładowana z API
                             5
```

## Krok 1 — Formularz (przeglądarka)

Na stronie głównej (`app/page.jsx`) użytkownik wyszukuje serial, a przy każdym
wyniku jest przycisk „Dodaj". Klik wywołuje funkcję `add(movie)`:

```js
async function add(movie) {
  setAddingId(movie.id)                 // blokujemy przycisk, żeby nie kliknąć 2×
  await authFetch('/api/watchlist', {
    method: 'POST',
    body: JSON.stringify(movie),        // dane serialu → JSON
  })
  setMsg(`Dodano „${movie.title}" do Twojej listy.`)
}
```

To jest „formularz" tej akcji: dane (`movie`) + zdarzenie (klik) zebrane po
stronie przeglądarki.

## Krok 2 — Wysłanie (przeglądarka → serwer)

`authFetch` to nasz `fetch` z doklejonym **tokenem sesji**, żeby serwer wiedział,
**kto** dodaje (`components/AuthProvider.jsx`):

```js
fetch('/api/watchlist', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${token}`,   // „to ja, zalogowany user”
  },
  body: JSON.stringify(movie),
})
```

Żądanie **POST** rusza po HTTPS do naszego endpointu `app/api/watchlist/route.js`.

## Krok 3 — Walidacja (serwer, zanim cokolwiek zapisze)

Serwer **nie ufa** temu, co przyszło z przeglądarki, i sprawdza po kolei
(`app/api/watchlist/route.js`). Każdy błąd = odpowiedni kod HTTP i **żaden zapis**:

```js
const user = await getUserFromRequest(req)
if (!user) return json({ error: 'Wymagane logowanie.' }, 401)   // brak/zły token

let body
try { body = await req.json() }
catch { return json({ error: 'Nieprawidłowy JSON.' }, 400) }    // zepsute dane

const title = String(body.title ?? '').trim()
if (!title) return json({ error: 'Tytuł jest wymagany.' }, 400) // puste pole

// duplikat: ten sam serial u tego samego użytkownika
if (existing) return json({ error: 'Ten serial jest już na Twojej liście.' }, 409)
```

| Sprawdzenie | Gdy źle |
|---|---|
| Czy token ważny (kto to)? | **401** — wymagane logowanie |
| Czy body to poprawny JSON? | **400** — nieprawidłowy JSON |
| Czy jest tytuł? | **400** — tytuł wymagany |
| Czy to nie duplikat? | **409** — już na liście |

## Krok 4 — Zapis (serwer → baza)

Dopiero po przejściu walidacji serwer buduje wiersz (z **`user_id` z tokenu**,
nie z przeglądarki!) i wstawia go do tabeli `watchlist`:

```js
const row = { user_id: user.id, title, year, poster, genre, source_id }
const { data } = await adminClient()
  .from('watchlist')
  .insert(row)
  .select().single()          // od razu odbieramy zapisany wiersz (z id, created_at)
return NextResponse.json(data, { status: 201 })   // 201 Created
```

Baza dokłada swoje: `id` (klucz główny), `created_at`, `watched=false` (wartości
domyślne z `schema.sql`). Serwer zwraca **201** i gotowy rekord.

## Krok 5 — Odświeżenie (z powrotem w przeglądarce)

Przeglądarka reaguje na odpowiedź:

- **Sukces (201):** pokazuje komunikat „Dodano „…” do Twojej listy".
- **Błąd (401/400/409):** pokazuje treść błędu z serwera (`setError(e.message)`).

Gdy użytkownik wejdzie na pulpit `/watchlist`, `useEffect` **pobiera świeżą listę
z API** (`authFetch('/api/watchlist')`) i renderuje ją z nowym serialem —
widok jest znów zgodny z bazą. To jest „odświeżenie": UI odzwierciedla zapisany
stan, bez ręcznego przeładowania strony.

## Dlaczego akurat tak? (wnioski)

- **Walidacja i `user_id` są po stronie serwera**, nie frontu — bo dane z
  przeglądarki można podrobić. Front tylko wygodnie pokazuje efekt.
- **Każdy krok ma jasną odpowiedzialność:** formularz zbiera, `fetch` przenosi,
  endpoint pilnuje reguł, baza trwale zapisuje, UI odświeża widok.
- Dokładnie ten sam schemat pasuje do „wyślij komentarz", „oceń", „usuń" —
  zmienia się tylko tabela i reguły walidacji.
