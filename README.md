# Wędrówki po gminie Purda

Interaktywna mapa gminy Purda: dziesięć miejscowości z historią i quizem,
bestiariusz warmińskich legend oraz pięć traktów do przejścia i przejechania.
Pomysł gry, plansza i pytania pochodzą od uczennic Szkoły Podstawowej
w Klebarku Wielkim. Stronę złożyła i rozwija Lucid Academy.

**Strona: https://lucid-academy.github.io/purda/**

## Wersja 1.0 (listopad 2026)

- Pięć traktów z opisami historycznymi, przystankami, czasem przejazdu,
  linkiem do Map Google (cała trasa) i plikiem GPX do nawigacji.
- Panel „Gmina Purda w liczbach” — dane z purda.pl i GUS, źródło przy każdej liczbie.
- Tabliczki terenowe z kodami QR (`docs/media/druk/tabliczki-qr.pdf`). Kod otwiera
  kartę miejsca i przyznaje odznakę „odwiedzone na miejscu”.
- Zdjęcia miejscowości oczyszczone (perspektywa, marginesy, kolor) i pokazywane
  w stałym kadrze z powiększeniem; mapa bez zniekształconych napisów.
- Plansza zgodna z terenem: kształt gminy przycięty do granic z rejestru PRG
  (Geoportal, 2025), Jezioro Kośno w rzeczywistym miejscu, położenie dziesięciu
  miejscowości sprawdzone ze współrzędnymi (odchyłka do ok. 2 km na planszy).
- Muzyka pod mapą (kompozycja własna, pętla bez szwu) z osobnym wyłącznikiem.
- Fonty serwowane z repozytorium — strona nie łączy się z serwerami Google.
- Kolorystyka „Warmia nocą” (granat, złoto, turkus wody, zieleń lasu, cegła)
  i stopka Lucid Academy.

## Adresy do udostępniania

    /purda/#miejsce=purda    karta miejsca
    /purda/#trakt=biskupi    historia traktu
    /purda/#liczby           gmina w liczbach
    /purda/#qr=purda         wejście z tabliczki (karta + odznaka terenowa)

Identyfikatory miejsc: zgnilocha, baldy, butryny, nowa-wies, gilawy, purda,
smutna-gora, patrycki-mlyn, klewki, klebark-wielki. Traktów: wedrowca, kapitula,
dzwony, wody, biskupi.

## Licznik odwiedzin

Wbudowany jest GoatCounter (bez plików cookie i bez danych osobowych), domyślnie
wyłączony. Po założeniu darmowego konta na goatcounter.com wpisz jego kod w
`docs/index.html`: `const LICZNIK = { kod:'nazwa-konta' };`. Liczone są wejścia
i zdarzenia: otwarte miejsca (`miejsce/…`), skany tabliczek (`qr/…`), poprawne
odpowiedzi, ukończone trakty, pobrania GPX i otwarcia Map Google.

## Co tu leży

    docs/index.html        cała strona — style, skrypt i dane w jednym pliku
    docs/media/            filmy, postery, tła aren, mapa, muzyka, fonty
    docs/media/foto/       zdjęcia miejscowości
    docs/media/gpx/        pliki GPX traktów
    docs/media/druk/       tabliczki z kodami QR do druku (PDF, A5)

Bez budowania i bez zależności. GitHub Pages serwuje katalog `docs/`
z gałęzi `main`.

## Źródła i prawa

- Historia miejscowości: purda.pl (historie sołectw) oraz źródła podane w opisie
  każdego traktu; Kopernik w Klebarku: J. Hochleitner, Komunikaty
  Mazursko-Warmińskie 2014, nr 3.
- Dane liczbowe: purda.pl, GUS (Bank Danych Lokalnych, NSP 2011 i 2021).
- Fotografie: J. Laskowski, W. Katarzyński, P. Czułowski (z monografii gminy) —
  przed szerszą publikacją potrzebna zgoda autorów lub gminy.
  Mapa K. Hennenbergera — domena publiczna.
- Ilustracje, filmy i tła aren wygenerowano z pomocą AI.
- Muzyka: kompozycja własna Lucid Academy.
- Fonty Cinzel i Outfit: SIL Open Font License (`docs/media/fonts/`).
