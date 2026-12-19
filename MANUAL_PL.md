# BM TG Profiler — instrukcja obsługi (wersja web)

Aplikacja webowa pozwala zapisywać profile (listy talk groupów DMR) i stosować je jednym kliknięciem na urządzeniu BrandMeister. Działa w całości w przeglądarce, bez żadnego backendu — komunikuje się bezpośrednio z API BrandMeister (`api.brandmeister.network`).

## 1. Zasada działania

- Brak instalacji i backendu — wystarczy otworzyć `index.html` lub wejść na stronę hostowaną (GitHub Pages).
- Wszystkie dane (token, lista urządzeń, profile, cache nazw talk groupów, język, motyw) są zapisywane lokalnie w `localStorage` przeglądarki. Nic nie jest wysyłane na żaden serwer poza samym BrandMeister.
- Token API nigdy nie opuszcza przeglądarki — jest wysyłany tylko w nagłówku `Authorization: Bearer <token>` do API BrandMeister.
- Zastosowanie profilu wykonuje zawsze tę samą sekwencję 5 kroków na wybranym **slocie czasowym** (0 = simplex, 1, 2):
  1. Usunięcie wszystkich statycznych talk groupów na tym slocie.
  2. Zrzucenie dynamicznych grup.
  3. Przerwanie aktualnego połączenia (call route).
  4. Reset kontekstu połączenia urządzenia.
  5. Dodanie statycznych talk groupów z wybranego profilu.
- Inne sloty niż wybrany nie są w żaden sposób dotykane.

## 2. Dodanie klucza API (tokenu)

1. W panelu **Settings** wpisz swój **BrandMeister API Token** w pole z kłódką (ikonka oka pokazuje/skrywa wartość).
2. Token wygenerujesz na stronie BrandMeister — link pod polem tokenu prowadzi do instrukcji (`Introducing User API Keys`).
3. Kliknij **Save Settings**, żeby zapisać token (razem z callsign, urządzeniem i slotem) w `localStorage`.

Bez tokenu nie da się pobrać urządzeń ani zastosować profilu.

## 3. Dodanie/wybór urządzenia

1. Wpisz swój **callsign** (znak wywoławczy) w pole powyżej listy urządzeń — zostanie automatycznie zamieniony na wielkie litery.
2. Kliknij **Fetch** — aplikacja zapyta API o wszystkie urządzenia przypisane do tego callsignu i wypełni listę rozwijaną.
3. Nowo znalezione urządzenia są dopisywane do lokalnej listy zapisanych urządzeń (zapamiętane na przyszłość).
4. Wybierz właściwe urządzenie z listy rozwijanej **Device**.
5. Ustaw **Slot** (0/1/2) — domyślnie 0 (simplex).
6. Kliknij **Save Settings**, by zapamiętać wybór.

## 4. Zarządzanie profilami

Profil = nazwa + lista ID talk groupów.

- **Nowy profil**: przycisk **New** w karcie Profiles → otwiera modal. Wpisz nazwę, dodawaj TG ID pojedynczo (pole + **Add**, Enter też działa).
- **Import listy TG** w modalu: można wkleić JSON (pole **Paste**) albo wczytać z pliku (**File**) — oczekiwany format to lista ID lub obiekt z `static_groups`.
- **Edycja profilu**: kliknij profil na liście, potem ikonę edycji — otwiera ten sam modal z wypełnionymi danymi.
- **Usuwanie profilu**: z listy profili (ikona kosza) — jeśli usuwany profil był aktualnie wybrany, selekcja jest czyszczona.
- **Zmiana kolejności profili**: przyciski ⏫ / ⬆️ / ⬇️ / ⏬ pod każdym profilem przenoszą go na górę, o jedną pozycję wyżej, o jedną niżej lub na dół. Kolejność jest zapisywana i zachowywana przy **Export all**.
- **Export pojedynczego profilu**: ikona eksportu przy profilu — zapisuje go jako plik JSON.
- **Export wszystkich profili / Import wszystkich profili**: przyciski w toolbarze karty Profiles (**Export all** / **Import all**) — operują na całej liście profili na raz, przydatne do backupu/przenoszenia na inny komputer.
- **Zapisanie aktualnych grup urządzenia jako profilu**: po **View Current Groups** (patrz niżej) przycisk **Save as profile** w karcie wyników tworzy nowy profil z aktualnie wykrytych TG.

## 5. Stosowanie profili

1. Kliknij profil na liście po lewej, aby go zaznaczyć (podświetlenie + aktualizacja etykiety nad krokami).
2. Kliknij **Apply Profile** — pojawi się modal potwierdzenia z nazwą profilu, liczbą talk groupów i wybranym slotem. To krok nieodwracalny bez ponownego zastosowania innego profilu, więc sprawdź dane przed potwierdzeniem.
3. Po potwierdzeniu aplikacja wykonuje sekwencję 5 kroków opisaną w sekcji 1, pokazując postęp na pięciu kropkach (Delete → Drop dynamic → Drop call → Reset → Add) oraz w logu z dokładnymi znacznikami czasu.
4. Status widoczny jako badge: **idle → running → ok/err**.

Ustawienie pojedynczej grupy: karta **Pojedyncza grupa** nad Profilami pokazuje wszystkie talk groupy ze wszystkich profili, bez duplikatów, posortowane numerycznie. Lista odświeża się przy każdej zmianie profili. Kliknij TG, potwierdź, a aplikacja wykona tę samą sekwencję 5 kroków z tą TG jako jedyną grupą statyczną na wybranym slocie. Zaznaczenie profilu się nie zmienia.

Dodatkowe przyciski w karcie Apply:
- **View Current Groups** — pobiera i pokazuje aktualne statyczne talk groupy na wybranym slocie (z nazwami, jeśli są w cache'u).
- **Clear Slot** — usuwa wszystkie statyczne grupy z wybranego slotu bez dodawania nowych (z potwierdzeniem przed akcją).
- **Clear Log** — czyści log aktywności w interfejsie (nie wpływa na urządzenie).

Nazwy talk groupów są pobierane z API i cache'owane lokalnie na 24h, żeby ograniczyć liczbę zapytań.
