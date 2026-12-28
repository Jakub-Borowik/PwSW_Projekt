<div align="center">

# 🎧 SpotiFlow

**Behawioralny asystent odtwarzania Spotify**

Obserwuje, jak słuchasz, i sam dobiera następny utwór do kolejki.

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WinUI 3](https://img.shields.io/badge/WinUI-3-0078D4?style=flat-square)
![Spotify Web API](https://img.shields.io/badge/Spotify-Web%20API-1DB954?style=flat-square&logo=spotify&logoColor=white)
![xUnit](https://img.shields.io/badge/testy-xUnit-5E5E5E?style=flat-square)

</div>

---

## O projekcie

SpotiFlow to aplikacja desktopowa na Windows, która działa obok Spotify. Sama nie odtwarza muzyki: sprawdza,
co gra na Twoim koncie, ocenia, czy utwór Ci się spodobał, i na tej podstawie dodaje do kolejki kolejny.

| Co robisz | Jak to rozumie SpotiFlow | Co trafia do kolejki |
|---|---|---|
| Przełączasz utwór przed upływem 25% | Nie podoba Ci się | Utwór o **przeciwnym** charakterze |
| Słuchasz co najmniej 25% utworu | Podoba Ci się | Utwór **podobny** |
| Klikasz **Start** | Punkt wyjścia | Utwór podobny do tego, który właśnie gra |

### Funkcje

- **Dobór utworów na żywo** na podstawie tego, jak długo słuchasz
- **Logowanie OAuth 2.0 z PKCE**, bez podawania *client secret*
- **Bez powtórek**: utwory z ostatniej godziny nie są proponowane ponownie
- **Najwyżej jedna propozycja naraz**, więc kolejka się nie zapycha
- **Historia sesji** z okładkami, atrybutami i oceną każdego utworu
- **Obsługa błędów API**: odświeżanie tokenu, pauza po przekroczeniu limitu zapytań, ponowienie przy błędach serwera

## Jak to działa

```mermaid
flowchart TD
    A["Sprawdź odtwarzacz<br/>(co 1,5 s)"] --> B{"Zmienił się utwór?"}
    B -- nie --> C["Zapisz największy postęp"] --> A
    B -- tak --> D["Oblicz W = t / T"]
    D --> E{"W < 0,25?"}
    E -- "tak: pominięty" --> F["Cel = 1 − A"]
    E -- "nie: wysłuchany" --> G["Cel = A"]
    F --> H["Pobierz 20 kandydatów<br/>z ReccoBeats"]
    G --> H
    H --> I["Odrzuć niedawno grane,<br/>wybierz najbliższy celowi"]
    I --> J["Dodaj do kolejki Spotify"] --> A
```

- **W** to współczynnik odsłuchu: największy osiągnięty postęp *t* podzielony przez długość utworu *T*.
- **A** to profil utworu, czyli cztery atrybuty w skali 0–1: taneczność, energia, nastrój i akustyczność.
- **Najbliższy** oznacza najmniejszą sumę różnic między atrybutami kandydata a celem.

<details>
<summary><b>Przykład liczbowy</b></summary>

<br/>

Utwór trwa 200 s i został przełączony po 10 s, więc **W = 10 / 200 = 0,05**. To mniej niż 0,25, czyli pominięcie.

| | Taneczność | Energia | Nastrój | Akustyczność | Odległość od celu |
|---|:-:|:-:|:-:|:-:|:-:|
| Pominięty utwór (A) | 0,80 | 0,90 | 0,70 | 0,10 | |
| **Cel (1 − A)** | **0,20** | **0,10** | **0,30** | **0,90** | |
| Kandydat 1 | 0,30 | 0,20 | 0,30 | 0,80 | **0,30** ✅ |
| Kandydat 2 | 0,75 | 0,85 | 0,65 | 0,15 | 2,40 |

Do kolejki trafia kandydat 1.

</details>

## Uruchomienie

### Wymagania

- Windows 10 (1809 lub nowszy) albo Windows 11
- [.NET 10 SDK](https://dotnet.microsoft.com/download) lub Visual Studio 2026 z obsługą aplikacji WinUI
- konto **Spotify Premium** (sterowanie kolejką nie działa na kontach darmowych)

### 1. Utwórz aplikację w Spotify

1. Otwórz [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) i kliknij **Create app**.
2. W polu **Redirect URIs** wpisz dokładnie:

   ```text
   http://127.0.0.1:5543/callback
   ```

3. Zaznacz **Web API**, zapisz i skopiuj **Client ID**.
4. W **User Management** dodaj konto, na które będziesz się logować.

### 2. Uruchom SpotiFlow

W Visual Studio otwórz `SpotiFlow.sln`, ustaw `SpotiFlow` jako projekt startowy i naciśnij **F5**. Możesz też użyć terminala:

```bash
git clone https://github.com/Jakub-Borowik/PwSW_Projekt.git
cd PwSW_Projekt
dotnet run --project SpotiFlow
```

### 3. Słuchaj

1. Włącz muzykę w Spotify na dowolnym urządzeniu.
2. Wklej **Client ID** i kliknij **Zaloguj się przez Spotify** (na dokończenie logowania w przeglądarce masz 15 sekund).
3. Kliknij **Start** i słuchaj jak zwykle.

> [!NOTE]
> Na dysku zapisywany jest tylko Client ID (`%AppData%\SpotiFlow\settings.json`).
> Token logowania nie jest zapisywany, więc po ponownym uruchomieniu trzeba się zalogować.

## Struktura projektu

```text
PwSW_Projekt/
├── SpotiFlow/            Aplikacja WinUI 3: okno i ViewModele (MVVM)
├── SpotiFlow.Core/       Logika niezależna od interfejsu
│   ├── Logic/            Pętla monitorująca, ocena odsłuchu, dobór utworów
│   ├── Spotify/          Logowanie, odtwarzacz, kolejka, okładki
│   └── ReccoBeats/       Atrybuty utworów i rekomendacje
├── SpotiFlow.Tests/      Testy jednostkowe (xUnit)
└── SpotiFlow.sln
```

### Technologie

| Obszar | Rozwiązanie |
|---|---|
| Interfejs | WinUI 3 (Windows App SDK) |
| Wzorzec | MVVM z CommunityToolkit.Mvvm |
| Odtwarzacz i kolejka | [Spotify Web API](https://developer.spotify.com/documentation/web-api) |
| Atrybuty i rekomendacje | [ReccoBeats API](https://reccobeats.com) |
| Testy | xUnit |

## Testy

Testy obejmują algorytm i pętlę monitorującą. Odpowiedzi API są symulowane, więc nie potrzebujesz konta ani internetu.

```bash
dotnet test SpotiFlow.Tests
```

## Rozwiązywanie problemów

| Problem | Rozwiązanie |
|---|---|
| Błąd **403** | Sprawdź, czy konto ma Premium i jest dodane w **User Management** |
| Błąd **401** | Sesja wygasła, zaloguj się ponownie |
| Błąd **429** | Za dużo zapytań. Aplikacja sama odczeka i wznowi pracę |
| Spotify odrzuca adres przekierowania | Użyj `127.0.0.1` zamiast `localhost` |
| „Brak aktywnej sesji Spotify” | Uruchom Spotify i włącz dowolny utwór |

---

<div align="center">

**Autor:** [Jakub Borowik](https://github.com/Jakub-Borowik)

Projekt zaliczeniowy z przedmiotu *Programowanie w Środowisku Windows*, 2026/2027

</div>
