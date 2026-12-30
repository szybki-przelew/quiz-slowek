# Quiz ze słówek – skill do Claude

Klikany quiz ze słówek dla **dowolnego języka**: wybór odpowiedzi, wpisywanie i dyktando, przycisk „Nie wiem”, sprawdzanie akcentów i rodzajników, powtórka błędnych słów, czytanie słówek na głos. Claude buduje go z Twojej własnej bazy słówek albo, jeśli jej nie masz, sam dobiera słowa do poziomu i tematu.

*English below.*

## Instalacja (2 minuty)

1. Pobierz plik **[quiz-slowek.zip](quiz-slowek.zip)** (kliknij plik, potem przycisk pobierania). Nie rozpakowuj go.
2. W Claude (claude.ai lub aplikacja) wejdź w **Ustawienia → Capabilities → Skills** i kliknij **Upload skill**. Wskaż pobrany plik.
3. Upewnij się, że skill jest włączony. W tej samej sekcji ustawień musi być też włączone wykonywanie kodu i tworzenie plików.

Nazwy w menu mogą się nieco różnić w zależności od wersji aplikacji.

## Jak używać

Napisz w rozmowie z Claude na przykład:

- „Zrób mi quiz ze słówek z francuskiego” i dołącz swój plik ze słówkami,
- „Quiz z hiszpańskiego, poziom A1, temat: jedzenie” (bez własnej bazy).

Baza może mieć dowolny prosty format: `słowo – tłumaczenie`, `słowo = tłumaczenie`, tabelę albo CSV. Przykład: [examples/francuski-baza-przyklad.md](examples/francuski-baza-przyklad.md).

## Co jest w środku

- `quiz-slowek/SKILL.md` – instrukcja dla Claude i szablon strony z quizem,
- `quiz-slowek.zip` – to samo, spakowane do instalacji,
- `examples/` – przykładowa baza i gotowy quiz francuski (`demo-francuski.html`, otwórz w przeglądarce).

---

## English

A clickable vocabulary quiz for **any language** (multiple choice, typing and dictation, a "don't know" button, accent and article checking, review of wrong words, words read aloud). Claude builds it from your own word list, or picks words for a level and topic if you have none.

**Install:** download [quiz-slowek.zip](quiz-slowek.zip), then in Claude go to **Settings → Capabilities → Skills → Upload skill**. Code execution and file creation must be on.

**Use:** "Make me a vocabulary quiz in French" plus your word list, or "Spanish quiz, A1, topic: food". The interface is written in your language.
