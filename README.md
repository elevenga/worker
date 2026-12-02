# Godziny pracy

Aplikacja na Androida do zapisywania godzin pracy: start/stop jednym przyciskiem, L4, urlop, święta, saldo godzin, nadgodziny i PDF za miesiąc.

## Jak dostać APK

1. Wrzuć wszystkie pliki z tego folderu do nowego repozytorium na GitHubie (z zachowaniem folderów, łącznie z ukrytym folderem `.github`).
2. Wejdź w zakładkę **Actions**. Budowanie rusza samo po każdym wrzuceniu zmian (albo kliknij **Zbuduj APK → Run workflow**).
3. Gdy zrobi się zielony ptaszek, kliknij w to budowanie i na dole pobierz **GodzinyPracy-APK** (to plik .zip).
4. Rozpakuj go na telefonie i zainstaluj `GodzinyPracy.apk` (telefon zapyta o zgodę na instalację z nieznanego źródła).

Każda nowa wersja instaluje się na starą bez utraty danych, bo aplikacja jest zawsze podpisana tym samym kluczem (`app/godziny.keystore`). Nie usuwaj tego pliku.

## Przeniesienie danych z wersji w przeglądarce

1. W starej wersji: **Ustawienia → Zapisz kopię**.
2. W aplikacji z APK: **Ustawienia → Wczytaj kopię** i wybierz ten plik.

## Gdzie co jest

- `app/src/main/assets/index.html` – cała aplikacja (wygląd i liczenie).
- `app/src/main/java/pl/godziny/pracy/MainActivity.java` – okno Androida, zapisywanie plików do Pobranych.
- `.github/workflows/build-apk.yml` – automatyczne budowanie APK.

PDF i kopie zapisują się w folderze **Pobrane** i od razu można je wysłać.
