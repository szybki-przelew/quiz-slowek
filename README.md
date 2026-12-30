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

# Tabelki odmiany – drugi skill

Interaktywne tabelki odmiany czasowników dla **dowolnego języka i czasu**. Wpisujesz formy dla każdej osoby, a każda kratka jest sprawdzana osobno: Enter sprawdza i przechodzi dalej, brak samego akcentu to tylko żółta uwaga, a ikona oka pokazuje odpowiedź. Do tego przyciski ze znakami specjalnymi, podpowiedź z regułą, polskie tłumaczenie każdej formy, wymowa na głos, losowanie (częściej trafiają czasowniki z błędami) i filtr „Do powtórki”. Claude bierze czasowniki z Twoich notatek albo sam dobiera je do poziomu.

**Instalacja:** pobierz plik **[tabelki-odmiany.zip](tabelki-odmiany.zip)** i wgraj go tak samo jak quiz: **Ustawienia → Capabilities → Skills → Upload skill**.

**Jak używać:** „Zrób mi tabelki odmiany z hiszpańskiego” i dołącz swoje notatki albo „Tabelki odmiany z francuskiego, A1, czas teraźniejszy”. Jedna strona to jeden czas.

**W środku:** `tabelki-odmiany/SKILL.md` (instrukcja i szablon), `tabelki-odmiany.zip` (do instalacji), `examples/demo-odmiana-francuski.html` (gotowy przykład, otwórz w przeglądarce).

---

## English

A clickable vocabulary quiz for **any language** (multiple choice, typing and dictation, a "don't know" button, accent and article checking, review of wrong words, words read aloud). Claude builds it from your own word list, or picks words for a level and topic if you have none.

**Install:** download [quiz-slowek.zip](quiz-slowek.zip), then in Claude go to **Settings → Capabilities → Skills → Upload skill**. Code execution and file creation must be on.

**Use:** "Make me a vocabulary quiz in French" plus your word list, or "Spanish quiz, A1, topic: food". The interface is written in your language.

### Second skill: conjugation tables

Fill-in verb conjugation tables for **any language and tense**, checked cell by cell (accent-only slips get a gentle warning), with special-character buttons, a rule hint, a "show answer" button, audio and a review filter. **Install:** download [tabelki-odmiany.zip](tabelki-odmiany.zip) and upload it the same way. **Use:** "Make me conjugation tables for Spanish, present tense", with or without your own notes. Demo: [examples/demo-odmiana-francuski.html](examples/demo-odmiana-francuski.html).
