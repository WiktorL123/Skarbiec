# Audyt npm i zależności — 2026-12-11

## Metryka i zakres

- **Branch:** `audit/npm-dependencies-2026-12-11`
- **Bazowy commit:** `bee3a0b` (`main` / `origin/main` w chwili rozpoczęcia)
- **Docelowy toolchain:** Node.js `24.19.0`, npm `11.17.0`
- **Zakres:** `package.json`, `package-lock.json`, pełne drzewo npm, zgodność z Expo SDK 58, podatności, podpisy paczek, licencje, skrypty instalacyjne, powtarzalność instalacji i regresja projektu.
- **Poza zakresem:** zastosowanie aktualizacji, `npm audit fix` w repo, zmiana konfiguracji CI/CD, push/PR/merge oraz modyfikacja GitHub Issues.

Status backlogu został odczytany z GitHuba zgodnie z decyzją właściciela: A01.1 i A01.2 są zamknięte jako completed, a A01.3 pozostaje otwarte z `status:backlog`. Audyt nie rozpoczyna A01.3.

## Werdykt audytu bazowego

**FAIL dla bieżącego drzewa zależności; aplikacja i testy pozostają funkcjonalne.**

Lockfile jest powtarzalny, paczki mają poprawne podpisy, a typecheck, lint i testy przechodzą. Eksport iOS przechodzi również po symulowanej naprawie w kopii tymczasowej. Drzewo bazowe nie powinno jednak zostać uznane za zdrowe, ponieważ:

1. `npm audit` zgłasza **30 podatności: 1 critical, 28 moderate, 1 low**.
2. Krytyczne zgłoszenie dotyczy `cross-spawn@7.0.6` i w szczególności uruchamiania poleceń na Windows; Windows jest wskazany w dokumentacji jako środowisko Metro.
3. Expo Doctor przechodzi 17/18 kontroli i wskazuje sześć wersji niezgodnych z aktualną macierzą SDK 58.
4. Repo nie wymusza docelowego Node/npm mimo że dokumentacja wskazuje konkretne wersje.

Nie używać `npm audit fix --force`: npm proponuje między innymi cofnięcie Expo do 52 i Jest do 30.4.2, co narusza zatwierdzony stos i wymagałoby osobnej walidacji.

## Wynik naprawy A01.4

Po zatwierdzeniu przez użytkownika plan naprawczy został wdrożony na tym branchu:

- sześć pakietów zaktualizowano do wersji wymaganych przez Expo SDK 58;
- zwykłe `npm audit fix` bez `--force` usunęło podatności critical i low;
- pozostały 22 podatności moderate w narzędziowych łańcuchach Jest/Glob/Minimatch i fingerprint Expo;
- `cross-spawn` rozwiązano do 7.1.2, `terser` do 5.51.4, a `node-forge` do 1.4.4;
- Node 24.19.0 i npm 11.17.0 przypięto w `.nvmrc`, `packageManager` i `engines`;
- Expo Doctor przechodzi 18/18, a `expo install --check` nie zgłasza niezgodności;
- czyste `npm ci`, typecheck, lint, testy, coverage, podpisy paczek i eksport iOS przechodzą.

**Werdykt po naprawie: PASS z zaakceptowanym czasowo ryzykiem umiarkowanym.** Pełne wyzerowanie audytu wymagałoby obecnie wymuszonych, niezgodnych downgrade'ów, dlatego nie zastosowano `--force`.

## Stan bazowy

### Struktura

- `package-lock.json`: lockfile v3, 1395 wpisów zależności (plus root).
- Zależności bezpośrednie: 16 produkcyjnych i 10 developerskich.
- Metadane npm audit: 971 prod, 347 dev, 68 optional, 39 peer; 1395 łącznie.
- `npm ls --depth=0`: brak brakujących wymaganych peer dependencies i brak invalid/extraneous na poziomie bezpośrednim.
- Wszystkie wpisy ze źródłem zdalnym prowadzą do `registry.npmjs.org`; brak zależności Git/file i brak wpisów bez `integrity`.

### Powtarzalna instalacja na Node 24

`npm ci` na Node `24.19.0` i npm `11.17.0` zakończyło się powodzeniem: 1334 zainstalowane paczki. Instalacja zgłasza:

- przestarzałe `inflight@1.0.6`, `whatwg-encoding@3.1.1`, `glob@7.2.3`, osiem kopii `glob@10.5.0` oraz bezpośrednie `eslint@9.39.5`;
- dwa niezatwierdzone skrypty instalacyjne w mechanizmie npm `allowScripts`: `@parcel/watcher@2.6.0` i `fsevents@2.3.3`.

Obie paczki ze skryptami są narzędziami obserwowania plików. Eksport i testy działają bez ich zatwierdzenia w tym środowisku macOS, ale przed uznaniem polityki za gotową trzeba osobno sprawdzić Metro na docelowym Windows.

## Podatności

### Critical

- `cross-spawn@7.0.6`: podatności command/argument injection przy uruchamianiu poleceń, szczególnie `.cmd`/`.bat` na Windows.
- Ścieżki obejmują Expo CLI, ESLint, Jest oraz `foreground-child` z drzewa glob.
- Jest to ryzyko narzędzi developerskich/buildowych, a nie logiki finansowej uruchamianej w gotowej aplikacji iOS. Nadal jest istotne, bo dotyczy lokalnych poleceń wykonywanych przez toolchain.
- Wersja naprawiona zweryfikowana w symulacji: `cross-spawn@7.1.2`.

### Moderate i low

- `glob` / `minimatch`: DoS, obchodzenie limitów wzorców i niepoprawne escaping; obecne głównie w Jest, coverage, ESLint i fingerprint Expo.
- `terser@5.51.2`: możliwość ujawnienia `sourcesContent` wejściowych source map.
- `@typescript-eslint/*`: łańcuch przez podatne `minimatch`.
- Jest / Babel / Istanbul: podatne łańcuchy `glob`, `minimatch`, `test-exclude` i transformacji testowych.
- `node-forge@1.4.3` (low): problem obsługi wielopierwszych kluczy RSA w Expo CLI/code signing.

Bezpośrednio oznaczone przez npm są między innymi `expo`, `jest` i `jest-expo`; większość zgłoszeń jest tranzytywna.

`npm audit --omit=dev` nadal raportuje 23 pozycje (1 critical, 21 moderate, 1 low). Wynik nie oznacza, że wszystkie te moduły są częścią gotowego bundla iOS: Expo jako zależność produkcyjna wnosi także CLI i narzędzia buildowe, a część łańcuchów prowadzi do Jest. Ryzyko oceniono więc według faktycznej ścieżki użycia, a nie wyłącznie flagi prod/dev z lockfile.

## Zgodność z Expo SDK 58

`npx expo install --check` i Expo Doctor wskazują:

| Pakiet | Jest | Oczekiwane przez Expo |
| --- | ---: | ---: |
| `expo` | 58.0.25 | ~58.1.2 |
| `expo-router` | 58.0.31 | ~58.0.35 |
| `expo-status-bar` | 58.0.5 | ~58.0.6 |
| `react-native` | 0.88.1 | 0.88.2 |
| `react-native-screens` | 4.30.1 | ~4.31.0 |
| `jest-expo` | 58.0.14 | ~58.0.16 |

Pozostałe 17 kontroli Expo Doctor przechodzą, w tym config/schema, Metro, peer dependencies, duplikaty, native tooling i React Native Directory.

`npm outdated` nie jest właściwym przewodnikiem dla pakietów natywnych Expo: należy trzymać się wersji oczekiwanych przez SDK, a nie ślepo instalować npm `latest`.

## Supply chain i licencje

- `npm audit signatures`: **1334/1334 paczek z poprawnym podpisem rejestru**.
- 324 paczki mają także zweryfikowane attestations.
- Brak paczek bez deklaracji licencji w zainstalowanym drzewie.
- Dominujące licencje: MIT (1134), ISC (100), BSD-3-Clause (33), Apache-2.0 (26), BlueOak-1.0.0 (16), BSD-2-Clause (11).
- Pojedyncza zależność ma alternatywę `(BSD-3-Clause OR GPL-2.0)`; nie oznacza to automatycznie obowiązku GPL, ale przy przyszłej dystrybucji warto wygenerować formalny notice/licence report.

## Weryfikacja bieżącego drzewa

Wszystkie poniższe kontrole wykonano na Node `24.19.0` / npm `11.17.0`:

- `npm ci` — PASS, z ostrzeżeniami opisanymi wyżej.
- `npm run typecheck` — PASS.
- `npm run lint` — PASS.
- `npm test` — PASS, 2/2 suites, 2/2 tests.
- `npm run test:coverage` — PASS, 86,95% statements, 83,33% branches, 75% functions, 90,47% lines.
- `expo config --type public` — PASS.
- `expo install --check` — FAIL: sześć niezgodnych wersji.
- Expo Doctor 1.18.19 — 17/18, FAIL wyłącznie na zgodności wersji.
- `npm audit` — FAIL: 30 zgłoszeń.
- `npm audit signatures` — PASS.
- Maestro i fizyczny iPhone — niewykonane; nie są potrzebne do samego audytu npm.

## Symulacja naprawy poza repo

W tymczasowej kopii projektu wykonano:

1. instalację sześciu wersji wymaganych przez Expo;
2. zwykłe `npm audit fix` **bez** `--force`;
3. pełną regresję techniczną.

Rezultat:

- `npm audit`: **22 moderate, 0 critical, 0 high, 0 low**;
- `cross-spawn` podniesiony do 7.1.2; `terser` do 5.51.4; `node-forge` do 1.4.4; zaktualizowane również bezpieczne wersje części `@typescript-eslint/*` i Babel/Istanbul;
- `expo install --check` — PASS;
- Expo Doctor — **18/18 PASS**;
- typecheck, lint, 2/2 testy i coverage — PASS;
- `expo export --platform ios` — PASS, bundle iOS 3,6 MB.

Pozostałe 22 umiarkowane zgłoszenia pochodzą z łańcuchów Jest/Glob/Minimatch oraz fingerprint Expo. Aktualny npm nie wskazuje zgodnej pełnej naprawy bez wymuszonych, potencjalnie niekompatybilnych downgrade'ów. Są to ryzyka narzędziowe; należy je jawnie zaakceptować czasowo i monitorować upstream, nie maskować audytu.

## Rekomendowany plan naprawczy

1. Na osobnym, zatwierdzonym tasku zależności przypiąć toolchain w repo: `engines.node` zgodne z Expo/RN (co najmniej 22.13; preferowane zatwierdzone 24.19.0), `packageManager: npm@11.17.0` i plik wersji używany przez lokalne środowisko.
2. Zaktualizować sześć pakietów dokładnie według `expo install --check`, nie według ogólnego `npm latest`.
3. Uruchomić zwykłe `npm audit fix` bez `--force`, przejrzeć diff lockfile i potwierdzić, że `cross-spawn >=7.1.2`, `terser >=5.51.3` oraz `node-forge >=1.4.4` są rozwiązywane.
4. Zdecydować o jawnej polityce npm `allowScripts` dla `@parcel/watcher` i `fsevents`; sprawdzić Metro na Windows po tej decyzji.
5. Powtórzyć: `npm ci`, `npm ls`, `npm audit`, podpisy, Expo check/Doctor, typecheck, lint, testy, coverage i eksport iOS. Dodać ręczny smoke test Metro na Windows.
6. Pozostałe umiarkowane zgłoszenia zapisać jako czasowo zaakceptowane ryzyko z datą ponownego przeglądu; nie używać `npm audit fix --force`.

## Dług dokumentacyjny ujawniony podczas audytu

- README nadal opisuje A01.1/A01.2 jako niezakończone, mimo że GitHub oznacza oba taski jako completed.
- Lokalne taski mają statyczne pole `Status: Backlog`; zgodnie z najnowszą decyzją właściciela status jest odczytywany z GitHuba, a Markdown pozostaje specyfikacją zakresu i kryteriów.
- Warto przy osobnej korekcie dokumentacji jednoznacznie opisać statyczny charakter pola `Status` w plikach tasków; `docs/14-github-workflow.md` już poprawnie przypisuje GitHub Issues rolę źródła statusu.

## Pliki zmienione przez audyt

- Dodano ten raport, `.nvmrc` i task A01.4.
- Zaktualizowano `package.json`, `package-lock.json`, lokalny backlog i dokument lokalnego uruchamiania.
- Kod aplikacji i `PROGRESS.md` nie zostały zmienione.
