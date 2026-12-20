---
data: 2026-12-19
kategoria: Zakupy i Integracje
tagi:
  - zakupy
  - garmin
  - synchronizacja
  - hermes
---

# 🛒 Stan prac nad 3-kierunkową listą zakupów (Garmin Fenix 8, Telefon, Hermes)
Data aktualizacji: 2026-12-19

## Co zostało już wdrożone i działa w 100%:
1. **Laptop / Hermes:**
   - Działa usługa systemowa w tle: `hermes-shopping-sync.service` (synchronizuje Google Tasks z plikiem `/home/maciek/Desktop/second brain/second brain/Zakupy_Lokalne.md` oraz `Zakupy_Online.md`).
   - Skrypt zarządzający: `/home/maciek/.hermes/scripts/shopping_sync.py` (obsługuje dodawanie, odznaczanie, usuwanie i czyszczenie).
   - Hermes w `SOUL.md` ma regułę: gdy wyślesz na Telegramie zdjęcie (kartki, lodówki, zrzutu ekranu), analizuje je Vision i zasila listę zakupów.
   - Połączone konto Google: `antyspamowo@gmail.com` (aplikacja OAuth w trybie produkcyjnym — bezterminowy `refresh_token`).
2. **Garmin Fenix 8:**
   - Połączony przez darmową oficjalną aplikację **ComingUp** (Connect IQ): `https://apps.garmin.com/apps/8342f639-335c-4833-b295-50312db331c3`.
   - Zsynchronizowana lista: `Zakupy Lokalne`.

---

## Otwarty temat do decyzji po ponownym uruchomieniu PC:
**Pytanie użytkownika:** *Jakie są dalsze kroki z listą zakupów?*
**Kontekst:** Na oficjalnym widżecie Google Tasks na telefonie odznaczone artykuły znikają z pulpitu (Google Tasks nie ma w oficjalnym widżecie opcji pokazywania ukończonych na pulpicie, trafiają one tylko do wnętrza aplikacji do sekcji "Zrealizowane").

### Opcje do wyboru dla użytkownika:
1. **Opcja 1 (Rekomendowana): Widżet Tasks.org na telefonie**
   - Pozostajemy w 100% przy obecnym Google Tasks i obecnej konfiguracji zegarka Garmin.
   - Na telefonie instalujesz darmowy widżet `Tasks.org` (z Google Play) podłączony do tego samego konta `konto.tanie.ai@gmail.com`.
   - W ustawieniach widżetu włączasz opcję: *„Pokaż ukończone zadania”*.
   - **Efekt:** Na pulpicie telefonu odznaczone artykuły zostają na dole z widocznym przekreśleniem i czekają na usunięcie.

2. **Opcja 2: Zostajemy przy oficjalnej aplikacji Google Tasks bez zmian**
   - Pozycje na pulpicie znikają, ale po wejściu w aplikację Google Tasks na dole rozwijasz sekcję *„Zrealizowane”*, gdzie wszystkie są przekreślone.

3. **Opcja 3: Przejście na Google Keep lub Todoist**
   - Widżet Google Keep na pulpicie natywnie trzyma skreślone rzeczy na dole, ale wymagałoby to sprawdzenia obsługi Keep na zegarku lub użycia Todoist (który jest natywnie wspierany przez Task Link na Fenixie 8).

---

**Powiązane:** [[Garmin_Fenix_8]] · [[Zakupy]] · [[Zakupy_Lokalne]] · [[Konfiguracja_Serwera]]
**Tagi:** #zakupy #garmin #synchronizacja #hermes
