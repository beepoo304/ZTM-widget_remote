# ZTM Widget — zdalna konfiguracja

Ten plik steruje zdalnym dostępem do aplikacji **ZTM-widget**.

## Plik status.json

- `disabled`: `true` blokuje aplikację, `false` pozwala działać.
- `minVersionCode`: minimalny dozwolony numer wersji Android `versionCode`. Starsze wersje pokażą blokadę.
- `message`: komunikat widoczny na ekranie blokady. Można w nim użyć zwykłego adresu URL albo linku Markdown.

## Przykład — wyłączenie aplikacji

```json
{
  "disabled": true,
  "minVersionCode": 0,
  "message": "Przerwa techniczna. [Pobierz najnowszą APK](https://github.com/beepoo304/ZTM-widget/releases/latest/download/ZTM-widget.apk)"
}
```

## Przykład — wymuszenie aktualizacji

```json
{
  "disabled": false,
  "minVersionCode": 14,
  "message": "Ta wersja jest nieaktualna. [Pobierz aktualizację](https://github.com/beepoo304/ZTM-widget/releases/latest/download/ZTM-widget.apk)"
}
```

Aplikacja odczytuje plik z gałęzi `main`. Po udanym odczycie zapamiętuje ostatni status lokalnie. Jeśli nie może połączyć się z serwerem, korzysta z ostatniego poprawnego statusu; po 14 dniach bez udanego sprawdzenia blokuje działanie do czasu odzyskania połączenia.

**Ważne:** repozytorium musi być publiczne, ponieważ aplikacja pobiera `status.json` bez tokena logowania. Repozytorium prywatne nie jest dostępne dla anonimowego klienta Android.
