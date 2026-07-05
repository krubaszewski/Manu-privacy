# Polityka prywatności aplikacji Gorąca Pączkarnia

Niniejsza polityka prywatności opisuje, w jaki sposób przetwarzane są dane osobowe w związku z korzystaniem z aplikacji mobilnej **Gorąca Pączkarnia**.

---

## 1. Administrator danych osobowych

Administratorem danych osobowych w rozumieniu rozporządzenia Parlamentu Europejskiego i Rady (UE) 2016/679 (RODO) jest:

**Kacper Rubaszewski Sweat IT**  
Adres: **Ameriga Vespucciego 43/31, 51-505 Wrocław**  
E-mail kontaktowy w sprawach prywatności: **sweat.it.kontakt@gmail.com**

Aplikacja służy do obsługi produkcji i sprzedaży w lokalach produkujących wypieki. Nie jest przeznaczona do publicznej dystrybucji masowej - korzystają wyłącznie osoby uprawnione przez administratora.

---

## 2. Zakres stosowania

Polityka dotyczy:

- aplikacji mobilnej Gorąca Pączkarnia na systemy Android i iOS;
- powiązanych usług w chmurze (m.in. Firebase, Google Sign-In, Sign in with Apple, powiadomienia push);
- danych zapisywanych w bazie w związku z działaniem aplikacji.

Polityka **nie** zastępuje dokumentów podmiotów trzecich (np. Google, Apple). W razie rozbieżności między opisem usług zewnętrznych a niniejszym dokumentem, w odniesieniu do przetwarzania przez te podmioty obowiązują ich własne regulacje.

---

## 3. Jakie dane przetwarzamy

W zależności od sposobu korzystania z aplikacji mogą być przetwarzane następujące kategorie danych:

### 3.1. Dane konta i logowania

- adres e-mail powiązany z kontem Google lub Apple (w tym adres **Apple Private Relay** przy „Ukryj mój e-mail”);
- identyfikator użytkownika nadawany przez Firebase Authentication (UID);
- informacja, czy konto znajduje się na liście uprawnionych użytkowników w bazie danych oraz - dla wybranych kont - uprawnienie właściciela do korekt danych;
- dane sesji logowania przechowywane lokalnie na urządzeniu w zabezpieczonym magazynie (w celu utrzymania zalogowania).

Logowanie odbywa się przez **Google Sign-In** lub **Sign in with Apple** (iOS). Aplikacja nie prowadzi osobnej rejestracji hasłem. Dostęp jest przyznawany wyłącznie kontom wcześniej dodanym przez administratora do listy uprawnionych.

### 3.2. Dane operacyjne (produkcja i sprzedaż)

Dane wprowadzane, wyświetlane lub synchronizowane w aplikacji w związku z prowadzoną działalnością, w tym m.in.:

- informacje o produkcji danego dnia (np. podsumowania, partie produkcyjne, smaki);
- dane strat dziennych i pączków pracowniczych;
- dane sprzedaży z systemu POS;
- straty końca dnia;
- powiązane metadane techniczne zapisu (np. znaczniki czasu w bazie).

Te dane są przechowywane w **Google Cloud Firestore** w projekcie Firebase powiązanym z aplikacją. Większość użytkowników ma dostęp **wyłącznie do odczytu** tych danych w aplikacji.

### 3.3. Korekty danych przez właściciela (zapis w aplikacji mobilnej)

Wybrane konta oznaczone przez administratora jako **właściciel** mogą w aplikacji:

- usuwać błędne wpisy strat dziennych i pączków pracowniczych;
- edytować smaki i flagi ciast produkcyjnych (np. zamówienie specjalne, przeniesienie z innej lokalizacji);
- korygować straty końca dnia.

Zmiany zapisywane są bezpośrednio w Firestore. Dostęp do zapisu jest ograniczony regułami bezpieczeństwa Firebase - tylko zweryfikowane konta właściciela i tylko w określonych polach dokumentów. Pracownicy nadal wprowadzają dane produkcyjne przez osobny formularz tabletowy (Google Apps Script); ten kanał nie jest obsługiwany przez aplikację mobilną.

### 3.4. Powiadomienia push (opcjonalnie)

Jeśli użytkownik wyrazi zgodę w ustawieniach systemu operacyjnego urządzenia, aplikacja może:

- uzyskać token powiadomień push (Expo Push Token);
- zapisać w bazie powiązanie tokenu z identyfikatorem użytkownika w celu wysyłania powiadomień o produkcji.

Bez zgody systemowej na powiadomienia token nie jest rejestrowany do wysyłki push.

### 3.5. Dane techniczne

- typ i wersja systemu operacyjnego urządzenia (w zakresie niezbędnym do działania aplikacji i powiadomień);
- podstawowe informacje diagnostyczne wyświetlane w aplikacji w trybie deweloperskim (nie są zbierane masowo ani sprzedawane).

Aplikacja **nie** wyświetla reklam, **nie** prowadzi profilowania marketingowego ani **nie** sprzedaje danych osobowych.

---

## 4. Cele i podstawy prawne przetwarzania (RODO)

| Cel | Przykładowe dane | Podstawa prawna (art. 6 RODO) |
|-----|------------------|-------------------------------|
| Logowanie i kontrola dostępu tylko dla uprawnionych osób | e-mail, UID, wpis na liście dozwolonych | Wykonanie umowy / świadczenie usługi oraz **prawnie uzasadniony interes** administratora (bezpieczeństwo systemu) |
| Prowadzenie ewidencji produkcji i sprzedaży w aplikacji | dane operacyjne w Firestore | **Prawnie uzasadniony interes** administratora (prowadzenie działalności gospodarczej) lub wykonanie umowy ze współpracującą osobą |
| Korekta błędnych danych operacyjnych przez właściciela | dane produkcji, strat, straty końca dnia | **Prawnie uzasadniony interes** administratora (prawidłowa ewidencja i jakość danych) |
| Synchronizacja sprzedaży z systemu POS | dane sprzedaży | Jak wyżej - niezbędność do prawidłowego działania aplikacji |
| Powiadomienia push o produkcji | token push, UID | **Zgoda** użytkownika (ustawienia powiadomień w systemie Android/iOS) |
| Zapewnienie bezpieczeństwa i rozliczalności dostępu | logi po stronie dostawców infrastruktury | **Prawnie uzasadniony interes** administratora |

Podanie danych logowania (konto Google lub Apple na liście uprawnionych) jest **wymagane** do korzystania z aplikacji. Bez tego dostęp nie zostanie przyznany.

---

## 5. Odbiorcy danych i podmioty przetwarzające

Dane mogą być udostępniane lub przetwarzane przez następujące kategorie odbiorców wyłącznie w zakresie niezbędnym do działania aplikacji:

| Podmiot | Rola | Zakres |
|---------|------|--------|
| **Google Ireland Limited / Google LLC** | Google Sign-In, Firebase (Authentication, Firestore, Cloud Functions) | Hosting bazy, uwierzytelnianie |
| **Apple Inc.** | Sign in with Apple (iOS) | Uwierzytelnianie; Apple może udostępnić e-mail lub identyfikator relay |
| **Expo (Expo.dev)** | Infrastruktura powiadomień push | Przekazywanie powiadomień push na urządzenia |
| **Google Apps Script** (Web App) | Integracja synchronizacji POS i formularz pracowników | Zapis/odczyt danych operacyjnych - poza aplikacją mobilną |

Polityki prywatności dostawców:

- Google: https://policies.google.com/privacy
- Apple: https://www.apple.com/legal/privacy/
- Expo: https://expo.dev/privacy

Dane **nie** są przekazywane do podmiotów trzecich w celach marketingowych.

---

## 6. Przekazywanie danych poza Europejski Obszar Gospodarczy

Google, Apple i Expo mogą przetwarzać dane również na serwerach poza EOG (np. w Stanach Zjednoczonych), z zastosowaniem mechanizmów przewidzianych przez RODO (np. standardowe klauzule umowne Komisji Europejskiej) lub innych podstaw dopuszczalnych transferu. Szczegóły opisują polityki prywatności tych dostawców.

---

## 7. Okres przechowywania danych

- **Dane konta i dostępu** - przez czas korzystania z aplikacji oraz do momentu usunięcia konta z listy uprawnionych lub żądania usunięcia, z zastrzeżeniem obowiązków prawnych.
- **Dane operacyjne (produkcja, sprzedaż)** - przez okres prowadzenia działalności i w zakresie niezbędnym do celów biznesowych administratora, chyba że przepisy wymagają dłuższego przechowywania.
- **Tokeny push** - do czasu wygaśnięcia, wycofania zgody na powiadomienia, usunięcia z bazy lub usunięcia konta uprawnionego użytkownika.
- **Dane sesji na urządzeniu** - do wylogowania lub usunięcia aplikacji z urządzenia.

---

## 8. Bezpieczeństwo danych

Stosowane są m.in. następujące środki:

- logowanie przez Google lub Apple oraz weryfikacja uprawnień na liście dozwolonych użytkowników;
- reguły bezpieczeństwa Firebase ograniczające odczyt i zapis do bazy (zapis w aplikacji mobilnej wyłącznie dla kont właściciela);
- szyfrowane połączenia HTTPS przy komunikacji z usługami zewnętrznymi;
- lokalne przechowywanie danych sesji w zabezpieczonym magazynie urządzenia;
- brak publicznej rejestracji - aplikacja jest narzędziem wewnętrznym dla upoważnionych osób.

Żaden system nie gwarantuje jednak 100% bezpieczeństwa. W razie podejrzenia naruszenia ochrony danych prosimy o niezwłoczny kontakt na adres e-mail podany w § 1.

---

## 9. Prawa osób, których dane dotyczą

Przysługują Państwu następujące prawa (w granicach przewidzianych przez RODO):

- **dostęp** do danych i otrzymanie kopii;
- **sprostowanie** nieprawidłowych danych;
- **usunięcie** danych („prawo do bycia zapomnianym”) - gdy zachodzą przesłanki;
- **ograniczenie** przetwarzania;
- **przenoszenie** danych - w zakresie, w jakim przetwarzanie odbywa się na podstawie zgody lub umowy i w sposób zautomatyzowany;
- **sprzeciw** wobec przetwarzania opartego na prawnie uzasadnionym interesie;
- **cofnięcie zgody** na powiadomienia push - w dowolnym momencie przez ustawienia systemu Android/iOS;
- **wniesienie skargi** do organu nadzorczego - **Prezes Urzędu Ochrony Danych Osobowych** (ul. Stawki 2, 00-193 Warszawa, https://uodo.gov.pl).

W celu realizacji praw prosimy o kontakt: **sweat.it.kontakt@gmail.com**. Odpowiemy bez zbędnej zwłoki, nie później niż w terminach wynikających z RODO (zwykle do jednego miesiąca, z możliwością przedłużenia w uzasadnionych przypadkach).

---

## 10. Dzieci

Aplikacja nie jest kierowana do osób poniżej 16 roku życia i nie jest przeznaczona do świadomego zbierania ich danych. Jeśli dowiesz się, że dane dziecka trafiły do systemu bez podstawy prawnej, skontaktuj się z administratorem - dane zostaną usunięte.

---

## 11. Zautomatyzowane podejmowanie decyzji

Aplikacja nie podejmuje wobec użytkowników decyzji wywołujących skutki prawne lub w podobny sposób istotnie na nich wpływających wyłącznie na podstawie zautomatyzowanego przetwarzania, w tym profilowania w rozumieniu art. 22 RODO.

---

## 12. Zmiany polityki prywatności

Administrator może aktualizować niniejszą politykę w razie zmian funkcji aplikacji, przepisów prawa lub dostawców usług. O istotnych zmianach poinformuje przez:

- aktualizację daty „Ostatnia aktualizacja” na górze dokumentu;
- w razie potrzeby - komunikat w aplikacji lub drogą mailową do uprawnionych użytkowników.

Dalsze korzystanie z aplikacji po wejściu w życie zmian oznacza akceptację zaktualizowanej polityki, o ile zmiany nie wymagają odrębnej zgody wynikającej z prawa.

---

## 13. Kontakt

Wszelkie pytania dotyczące prywatności i ochrony danych prosimy kierować na:

**E-mail:** **sweat.it.kontakt@gmail.com**  
**Administrator:** **Kacper Rubaszewski Sweat IT**

---
