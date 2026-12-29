# wFirmaSync – Dokumentacja integracji z Allegro REST API

## 1. Opis i cel aplikacji
**wFirmaSync** to prywatna aplikacja stworzona wyłącznie na potrzeby obsługi własnego konta sprzedawcy na platformie Allegro. Jej głównym celem jest usprawnienie obsługi posprzedażowej poprzez automatyzację procesu pobierania zamówień, zarządzania statusem ich realizacji w sieci lokalnej oraz automatycznego wystawiania i przesyłania dokumentów sprzedaży (faktur) we współpracy z systemem księgowym wFirma.

Aplikacja nie jest udostępniana podmiotom trzecim.

## 2. Zakres funkcjonalny aplikacji
* Okresowe pobieranie opłaconych zamówień gotowych do realizacji.
* Prezentacja listy zamówień oraz wewnętrznych statusów realizacji w lokalnym panelu.
* Przekazywanie danych zamówienia do systemu wFirma w celu wystawienia dokumentu sprzedaży.
* Automatyczne przesyłanie wygenerowanych plików PDF z fakturami bezpośrednio do zamówień na Allegro.
*  Generowanie etykiet nadawczych za pośrednictwem usługi Wysyłam z Allegro.

## 3. Sposób połączenia z Allegro
Aplikacja komunikuje się z Allegro REST API z wykorzystaniem protokołu **OAuth 2.0 (Device Flow – `device_code`)**. Autoryzacja wykonywana jest jednorazowo przez właściciela konta, a aplikacja następnie bezpiecznie odświeża token dostępowy (`access_token`) przy użyciu `refresh_token`.

## 4. Wykorzystanie Allegro API i wymagane uprawnienia

| Scope | Funkcja aplikacji | Wykorzystanie |
| :--- | :--- | :--- |
| `allegro:api:orders:read` | Pobieranie zamówień | Odczyt szczegółów opłaconych zamówień, pozycji, danych do faktury oraz wiadomości do sprzedającego. |
| `allegro:api:orders:write` | Wysyłka faktur | Przesyłanie plików PDF z dokumentami sprzedaży (fakturami) do zrealizowanych zamówień. |
| `allegro:api:shipments:read` | Obsługa przesyłek | Odczyt statusów przesyłek i pobieranie wygenerowanych etykiet nadawczych. *(usuń, jeśli nie zaznaczasz)* |
| `allegro:api:shipments:write` | Tworzenie przesyłek | Nadawanie przesyłek w ramach usługi Wysyłam z Allegro. *(usuń, jeśli nie zaznaczasz)* |
| `allegro:api:messaging` | Obsługa wiadomości | Odczyt wiadomości od kupujących w celu weryfikacji danych do faktury. *(usuń, jeśli nie zaznaczasz)* |
| `allegro:api:sale:offers:read` | Mapowanie produktów | Odczyt identyfikatorów i sygnatur ofert w celu powiązania ich z nazwami na fakturze. *(usuń, jeśli nie zaznaczasz)* |

## 5. Dostęp i bezpieczeństwo danych
* Aplikacja działa wyłącznie w środowisku lokalnym (skonteneryzowanym w Dockerze, bez publicznego wystawiania panelu do sieci Internet).
* Dane uwierzytelniające (`Client ID`, `Client Secret`) oraz tokeny OAuth (`access_token`, `refresh_token`) są przechowywane lokalnie w odizolowanych plikach konfiguracyjnych / bazie danych, bez dostępu osób nieuprawnionych.
* Komunikacja z Allegro REST API odbywa się wyłącznie po szyfrowanym protokole HTTPS.
* Dane kupujących przetwarzane są wyłącznie w zakresie niezbędnym do realizacji zamówienia i wystawienia dokumentu księgowego.

## 6. Dane kontaktowe
W sprawach związanych z działaniem lub weryfikacją integracji prosimy o kontakt z właścicielem aplikacji:
* **E-mail:** beeworks.biuro@gmail.com
