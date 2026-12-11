# Matma Antka

Aplikacja do ćwiczenia dodawania, odejmowania, mnożenia i dzielenia dla drugoklasisty.
Projekt interfejsu: Antek (na kartce). Działa w przeglądarce i instaluje się na Androidzie jak zwykła aplikacja (PWA).

## Pliki

| Plik | Co robi |
|------|---------|
| `index.html` | cała aplikacja: ekran z działaniem, podpowiedź, menu, ustawienia |
| `manifest.json` | nazwa i ikonka do instalacji na telefonie |
| `sw.js` | zapisuje aplikację w telefonie, żeby działała bez internetu |
| `icon*.png`, `icon.svg` | ikonka |

## Uruchomienie na komputerze

```bash
python3 -m http.server 8000
```

Potem otwórz http://localhost:8000.

## Instalacja na telefonie (Android)

1. Otwórz adres strony z GitHub Pages w Chrome na telefonie.
2. Menu Chrome (⋮) → **Dodaj do ekranu głównego** / **Zainstaluj aplikację**.
3. Na ekranie telefonu pojawi się ikonka ➕✖️.

Po każdej zmianie wysłanej na GitHub telefon pobierze nową wersję przy następnym otwarciu z internetem.
