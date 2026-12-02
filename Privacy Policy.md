# Polityka prywatności — Terminal Poczty

**Aktualizacja:** 3 grudnia 2026 r.  
Dotyczy wersji instalowanej bezpośrednio oraz wersji dostarczanej przez Microsoft Store.

## Co zbiera twórca aplikacji

Twórca Terminala Poczty jest osobą prywatną i nie prowadzi dla aplikacji serwera, kont użytkowników, analityki ani systemu reklamowego. Aplikacja nie wysyła twórcy treści wiadomości, danych konta, haseł, tokenów OAuth, logów ani raportów użycia. Log działania aplikacji jest wyświetlany lokalnie na komputerze.

## Co pozostaje na komputerze

Aplikacja przechowuje lokalnie ustawienia konta, pamięć wiadomości SQLite, szkice, preferencje i dane potrzebne do działania. Hasło i token odświeżania są szyfrowane mechanizmem DPAPI w Windows, jeśli jest dostępny. Lokalna baza wiadomości SQLite nie jest szyfrowana przez aplikację. Odinstalowanie wersji instalowanej bezpośrednio może pozostawić dane profilu użytkownika; konto i pamięć można usunąć w aplikacji komendą `:konto usun`, a samą pamięć — `:pamiec wyczysc`.

## Połączenia z innymi usługami

Aplikacja nie wysyła poczty ani logów twórcy. Połączenia zewnętrzne wykonuje bezpośrednio do usług potrzebnych do funkcji wybranych przez użytkownika:

- **Dostawca poczty** otrzymuje dane logowania lub token, polecenia synchronizacji i wyszukiwania oraz wiadomości i załączniki wysyłane przez użytkownika.
- **Google OAuth dla Gmaila albo Microsoft OAuth dla kont Microsoft** obsługuje logowanie i zgodę na dostęp do skrzynki. Właściwy dostawca zależy od konfigurowanego konta. Hasło Google lub Microsoft nie trafia do aplikacji.
- **Microsoft Store albo GitHub** dostarcza aktualizacje zależnie od źródła instalacji. Te usługi mogą przetwarzać techniczne dane żądania, takie jak adres IP i czas połączenia, według własnych polityk. Microsoft Store może też przetwarzać dane związane z instalacją i aktualizacją aplikacji.
- **Wykrywanie ustawień poczty** może wysłać samą domenę adresu do bazy konfiguracji Mozilla/Thunderbird, zapytać DNS lub pobrać konfigurację z serwera tej domeny. Nie wymaga to wysyłania pełnej treści skrzynki do tych usług.
- **Obrazy z wiadomości** są domyślnie blokowane. Jeśli użytkownik zażąda ich pobrania, serwer obrazu może zobaczyć adres IP i żądany adres obrazu. Aplikacja nie pobiera obrazów śledzących ani z adresów lokalnej sieci.
- **Urząd certyfikacji (S/MIME)** — gdy użytkownik otworzy list podpisany S/MIME, a nadawca nie dołączył certyfikatu pośredniego, aplikacja pobiera ten publiczny certyfikat spod adresu zapisanego w certyfikacie nadawcy (tak samo robi Outlook) i zapamiętuje go lokalnie, więc przy kolejnych listach od tego urzędu już się z nim nie łączy. Serwer urzędu może zobaczyć adres IP i to, że pobrano certyfikat. Połączenie odbywa się bez ciasteczek i bez nagłówka Referer, nigdy z adresami lokalnej sieci, a do urzędu nie trafia treść listu ani adres użytkownika.

Każda z tych usług działa na własnych zasadach prywatności. Powyższe połączenia nie oznaczają, że twórca aplikacji otrzymuje te dane.

## Usuwanie danych

Wiadomości mogą pozostać na serwerze pocztowym według ustawień i zasad dostawcy poczty, niezależnie od usunięcia lokalnej kopii. Aby usunąć lokalne konto i jego pamięć, użyj `:konto usun`. Microsoft Store, GitHub i dostawcy poczty przechowują własne dane techniczne zgodnie ze swoimi politykami.

## Zmiany

Jeśli aplikacja zacznie wysyłać twórcy telemetrię, logi, raporty awarii lub inne dane, ta polityka zostanie zaktualizowana przed wprowadzeniem takiej funkcji.
