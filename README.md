# LONDON ROULETTE

> *Londyn, listopad 1912. Zadymiona piwnica, zimny stół, rewolwer i człowiek naprzeciwko — dokładnie tak samo przerażony jak ty.*

**London Roulette** to mroczna gra turowa w minimalistycznej, czerwono-czarno-białej stylistyce, stworzona na silniku **LÖVE2D**. Obsługuje grę solo, lokalne starcia LAN, pojedynki przez internet na 5-znakowy kod pokoju oraz konsole przenośne (m.in. TrimUI z systemem KNULLI).

*Uwaga: Gra zawiera brutalne sceny, krew i wulgarny język (18+).*

---

## Tryby gry

* **Tryb Fabularny (Londyn, 1912)** — Cztery rundy w piwnicy pod torami z wprowadzeniem w klimacie starej prasy i londyńskiego syndykatu.
* **Szybka Gra** — Pojedynek 1v1 z pełnym arsenałem przedmiotów na stole *(odblokowywany po ukończeniu Trybu Fabularnego)*.
* **Gra w Karty (21 z piłą)** — Dobieraj karty jak najbliżej 21. Każda pomyłka przybliża ostrze.
* **Tryb Wieloosobowy (1v1):**
  * **LAN** *(zalecany)* — Gra w jednej sieci Wi-Fi lub przez hotspot telefonu (IP hosta + 5-znakowe hasło).
  * **Przez Internet** — Gra na odległość przez serwer Relay na sam **5-znakowy kod pokoju** (bez wpisywania IP i otwierania portów).

---

## Jak uruchomić

### Windows
1. Rozpakuj archiwum `.zip` w dowolnym folderze.
2. Kliknij dwukrotnie **`Graj_Windows.bat`**.
3. Jeśli nie masz zainstalowanego silnika LÖVE2D, skrypt zapyta o zgodę, automatycznie pobierze najnowszą wersję do lokalnego folderu `_love` (bez uprawnień administratora) i uruchomi grę.

### Linux
1. Rozpakuj archiwum `.zip`.
2. Uruchom w terminalu lub kliknij **`graj_linux.sh`** (w razie potrzeby nadaj uprawnienia: `chmod +x graj_linux.sh`).
3. Brakujący silnik LÖVE2D zostanie automatycznie pobrany jako przenośny `AppImage` (lub zainstalowany przez menedżer pakietów po potwierdzeniu).

### Konsole przenośne (TrimUI / KNULLI)
Wrzuć sam plik **`london_roulette.love`** do odpowiedniego folderu portów na konsoli (np. `/userdata/roms/ports/londonroulette/`). Gra ma pełne wsparcie dla pada, włącznie z klawiaturą ekranową do wpisywania kodów pokoju.

---

## Sterowanie

| Akcja | Komputer | Pad / Konsola |
| :--- | :--- | :--- |
| Obrót bębenka / Nawigacja | `W / S` • Strzałki • Scroll | Krzyżak • Lewa gałka |
| Wybór celu, akcji lub atutu | `A / D` • Lewo / Prawo | Krzyżak / Gałka Lewo-Prawo |
| Przełącz: Akcje ↔ Przedmioty | `W / S` • Góra / Dół • `TAB` | Góra / Dół • Przycisk `Y` |
| Strzał / Dobierz / Użyj | `ENTER` • `SPACJA` | Przycisk `A` |
| Przewiń tekst / Dalej | `ENTER` • `SPACJA` | Przycisk `A` • `B` |
| Pauza w grze | `ESC` | `START` • `SELECT` |
| Powrót / Wyjście z menu | `ESC` • `BACKSPACE` | Przycisk `B` • `SELECT` |

---

## Zapisy i ustawienia

Ustawienia jasności, szumów, głośności oraz postęp odblokowania Szybkiej Gry zapisują się lokalnie w systemowym katalogu LÖVE2D — nie są przechowywane wewnątrz paczki z grą:
* **Windows:** `%APPDATA%\LOVE\`
* **Linux:** `~/.local/share/love/`

---

*Created by **melozo** • Powered by LÖVE2D*
