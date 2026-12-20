# BalconyCow

[Zobacz stronę](https://tomaszjader.github.io/balcony-cow/)

Fikcyjna opowieść o Mućce z czwartego piętra, inspirowana [BalconyFarm](https://tomaszjader.github.io/balcony-farm/). Zdjęcia i film z dźwiękiem powstały w Higgsfieldzie. Żadna krowa nie mieszka na balkonie.

## Działanie

- Przewijanie steruje wyciszonym filmem w obu kierunkach. Przycisk „Posłuchaj” odtwarza go z dźwiękiem. Przy ustawieniu prefers-reduced-motion film jest pobierany wyłącznie na żądanie.
- Kalkulator mnoży liczbę kaw dziennie przez 30 oraz liczbę mililitrów mleka na kawę. Dzieli wynik przez 1000 i oblicza koszt zużytego mleka według podanej ceny litra. Liczbę kartonów zaokrągla w górę.
- Formularz przygotowuje treść lokalnie, do skopiowania lub otwarcia w programie pocztowym. Użytkownik sam wysyła wiadomość. Adres odbiorcy jest w index.html oraz app.js.
- Zdjęcia, film, logo i fonty są w repozytorium. DM Sans i Fraunces są dostępne na licencjach SIL Open Font License w folderze fonts.

## Uruchomienie

Otwórz katalog projektu w terminalu i uruchom `python3 -m http.server 8000`. Wejdź na http://localhost:8000/. Strona nie wymaga instalacji pakietów, kluczy ani kompilacji.

GitHub Pages publikuje bezpośrednio katalog główny gałęzi `main`. Ścieżki do zasobów są względne. W przypadku zmiany adresu strony zaktualizuj canonical i metadane Open Graph w index.html.

## Wersje językowe

Polska strona jest w katalogu głównym. Wersje angielska i chińska uproszczona są dostępne pod adresami `/en/` i `/zh/` względem strony projektu. Każda wersja ma oddzielny plik HTML z własnymi metadanymi. Wszystkie korzystają ze wspólnych plików app.js i style.css oraz tych samych filmów i zdjęć. W kalkulatorze pozostają polskie złote.

Przy zmianach treści zaktualizuj wszystkie trzy pliki HTML i odpowiednie komunikaty w app.js. Przełącznik języków korzysta z tych samych identyfikatorów sekcji w każdej wersji.
