•	System zarządzania bazą danych, w skrócie SZBD, znany także jako DBMS (od angielskiego database management system), to oprogramowanie lub system informatyczny przeznaczony do zarządzania bazą danych. Systemy zarządzania bazą danych umożliwiają manipulowanie danymi zgromadzonymi w systemach komputerowych oraz ich aktualizowanie.

Są przystosowane do obsługi bardzo dużych zbiorów danych i zapewniają możliwość zarządzania złożonymi strukturami. Wykorzystywane są głównie do obsługi relacyjnych baz danych, które od lat 80. są ich dominującym rodzajem baz danych.

Najważniejsze cechy systemów zarządzania bazami danych to:

- współbieżny dostęp dla wielu użytkowników,
- optymalizacja dostępu poprzez jak najszybsze dostarczenie danych użytkownikowi,
- ochrona danych przed niepowołanych dostępem,
- możliwość odtworzenia bazy danych po awarii,
- niezależność danych od aplikacji,
- fizyczna struktura danych oparta na jednym logicznym modelu danych,
- uwzględnienie standardu języka zapytań,
- rozdział modelu fizycznego od modelu logicznego,
- automatyczna obsługa spójności bazy danych,
- ograniczenie redundancji danych.
 
Architektura klient-serwer

Większość najpopularniejszych systemów zarządzania bazą danych działa w trybie klient-serwer, podobnie jak poczta elektroniczna. Baza danych udostępniania jest użytkownikom za pomocą SZBD wcielającego się w rolę serwera. Dane mogą być udostępniane bezpośrednio bądź przez inny serwer. Istnieją również systemy zarządzania bazą danych nierozróżniające podziału na klienta i serwer. Używane są do obsługi baz danych, które nie muszą być współdzielone przez wielu użytkowników jednocześnie.
 
Przykłady systemów zarządzania bazą danych

Istnieje wiele systemów zarządzania bazą danych. Do najpopularniejszych zaliczyć można:

1. MySQL – otwarte oprogramowanie opracowane przez szwedzką firmę MySQL AB, a obecnie rozwijane przez firmę Oracle;
2. Oracle Database – inny system zarządzania bazą danych amerykańskiej firmy. Znany także jako Oracle DBMS lub po prostu Oracle;
3. PostgreSQL – wolne i otwarte oprogramowanie, który ma swoje korzenie na Uniwersytecie Kalifornijskim w Berkeley;
4. Microsoft SQL Server – system zarządzania bazą danych rozwijany przez Microsoft od 1989 roku. Jego najnowsza wersja to SQL Server 2019;
5. Microsoft Access – najpopularniejszy system zarządzania bazami danych nieuwzględniających podziału na klienta i serwer.

•	Uwierzytelnianie wieloskładnikowe (Multi-factor Authentication, MFA) 
Daje pewność, że użytkownicy są tym, za kogo się podają. Wymaga od nich udowodnienia swojej tożsamości poprzez przedstawienie co najmniej dwóch dowodów, z których każdy należy do innej kategorii. Kategorie te obejmują: coś, co wiedzą, coś, co mają i coś, czym są.

W przypadku uwierzytelniania wieloskładnikowego użytkownicy muszą podać więcej niż jedną weryfikowalną informację w celu uwierzytelnienia. Usługa MFA została zaprojektowana w celu dodania dodatkowych warstw zabezpieczeń do poufnych informacj

 Zalety MFA

- Dodatkowa warstwa bezpieczeństwa logowania
Stosowanie Multi-Factor Authentication to dodatkowa warstwa zabezpieczająca, zmniejszająca prawdopodobieństwo uzyskania nieuprawnionego dostępu do konta aż o 99,9%. Jesteś chroniony nawet jeśli Twoje hasło zostanie skradzione.

- Uwierzytelnianie w wybranej formie
Powiadomienie push, odcisk palca, czy jednorazowy kod? Wybór należy do Ciebie. Co więcej – jednokrotnym logowaniem, zapewnisz sobie dostęp do wszystkich aplikacji Twojego pakietu Microsoft.

- Zgodność z regulacjami prawnymi (RODO)
Korzystanie z uwierzytelniania wieloskładnikowego jest działaniem wykazującym należytą staranność w ochronie dostępu do danych, której wymagają od przedsiębiorstw przepisy RODO. W przypadkach zaniechania dodatkowej ochrony uwierzytelniania możesz narazić się na dotkliwe kary (dyrektywa PSD2).

- Nieskomplikowane i tanie wdrożenie
Implementacja Azure AD MFA jest łatwa, nieinwazyjna i niedroga. Z naszą pomocą możesz więc sprawnie wprowadzić dodatkową, ale szalenie ważną warstwę bezpieczeństwa logowania.

•	Single sign-on (SSO)
Umożliwia użytkownikowi zalogowanie się przy użyciu jednego zestawu poświadczeń i uzyskanie dostępu do wielu aplikacji i usług. 
SSO zwiększa bezpieczeństwo i zapewnia lepszą obsługę klientom, pracownikom i partnerom, zmniejszając liczbę wymaganych kont/haseł dla wszystkich aplikacji i usług, których potrzebują.

Zalety single sign-on
Przede wszystkim SSO poprawia wygodę korzystania z serwisu, czyli pozytywnie wpływa na user experience. Użytkownik nie musi tworzyć następnego, osobnego konta do zarządzania kolejną aplikacją czy usługą. Wystarczy posiadany już przez niego zestaw „nazwa użytkownika plus hasło” albo dane logowania do konta np. na Facebooku. Przełączanie się między usługami nie wymaga też ponownego logowania się. Coraz więcej osób docenia płynącą z tego oszczędność czasu, bowiem np. na Facebooku większość z nas i tak zalogowana jest przez cały czas. Co więcej, dzięki SSO użytkownik uzyskuje możliwość zmiany w jednym miejscu hasła do wszystkich tych usług, a także swoich danych osobowych, zdjęcia profilowego czy informacji dodatkowych na swój temat.

Korzystanie z SSO to dla użytkownika gwarancja bezpieczeństwa danych, które są przechowywane w jednej, spójnej bazie, zabezpieczonej zgodnie z najwyższymi standardami. Co ważne: podczas logowania przy pomocy SSO nie są przesyłane żadne dane wrażliwe, a jedynie potwierdzana jest tożsamość logującego się użytkownika. Korzystając z Twoich serwisów, może on więc być o to spokojny.

•	Privileged Access Management (PAM)
to rozwiązanie zarządzające całą uprzywilejowaną architekturą, zarządzanie użytkownikami, kontami oraz zdalnymi sesjami. Jedną z najważniejszych zasad działania PAM jest tak zwana zasada najmniejszego dostępu (z ang. Zero Trust Access). Polega na tym, że użytkownik otrzymuje tylko te uprawnienia, które są konieczne do wymaganej pracy. W ten sposób system ogranicza uprawnienia wszystkich użytkowników, aplikacji czy systemów, a także urządzeń do poziomu minimalnego, które umożliwiają wykonywanie codziennych obowiązków.

Oznacza to również, że zdecydowana większość użytkowników w organizacji nie ma dostępu do krytycznych danych, które potencjalnie mogą być wykorzystywane podczas cyberataku.

Zalety Pam:
-Monitoring w czasie rzeczywistym.
-To narzędzie umożliwia bieżącą kontrolę, kto uzyskuje dostęp do każdej sieci serwera, aplikacji czy urządzenia.
-Umożliwia śledzenie prób uzyskiwania dostępu do nieautoryzowanych obszarów. 
-Wiele narzędzi PAM bazujących na sztucznej inteligencji odpowiednio wcześniej może informować , gdy działanie jednego z użytkowników odbiega od normy.
-Rozliczalność kontraktorów i wewnętrznych administratorów.
Umożliwia śledzenie czasu sesji użytkowników, co pomaga w późniejszym rozliczeniu między kontrahentami czy dostawcami wykonującymi usługi.
-Zgodność z przepisami - Rozwiązanie konieczne jest do spełnienia pewnych zgodności branżowych związane z wytycznymi i przepisami np. SOC 2, ISO 27001 czy RODO.
-Oszczędność czasu - Zdecydowana większość narzędzi PAM działa w sposób automatyczny. W ten sposób firma oszczędza czas pracy pracowników, a przez to ogranicza koszty.

•	Customer Identity and Access Management (CIAM) 
to rodzaj zarządzania tożsamościami i dostępem (IAM), który integruje uwierzytelnianie i autoryzację w aplikacjach skierowanych do klienta. 





CIAM robi trzy główne rzeczy:

1 Poprawia rejestrację i logowanie klientów, jednocześnie zmniejszając ryzyko przejęcia konta (powszechny problem w przestrzeni konsumenckiej z powodu ponownego użycia hasła).
2. Oferuje spersonalizowane i markowe doświadczenia dla konsumentów, firm i klientów korporacyjnych.
3. Zapewnia skalowalne rozwiązanie, które może obsługiwać setki milionów klientów.

CIAM może składać się z szerokiej gamy narzędzi i aplikacji, często łącząc oprogramowanie wielu dostawców w celu osiągnięcia pożądanej funkcjonalności

Zarządzanie tożsamością i dostępem klientów (CIAM) umożliwia organizacjom bezpieczne przechwytywanie tożsamości i danych profilowych klientów oraz zarządzanie nimi, a także kontrolowanie dostępu klientów do aplikacji i usług.

 

Rozwiązania CIAM (znane również jako Customer Identity)  zwykle zapewniają kombinację funkcji, w tym rejestrację klienta, samoobsługowe zarządzanie kontem, zarządzanie zgodami i preferencjami, jednokrotne logowanie (SSO) , uwierzytelnianie wieloskładnikowe (MFA) , zarządzanie dostępem, usługi katalogowe i zarządzanie dostępem do danych. Najlepsze rozwiązania CIAM zapewniają bezpieczną, bezproblemową obsługę klienta w ekstremalnej skali i wydajności, bez względu na to, z jakich kanałów (sieć, urządzenia mobilne itp.) klienci korzystają w celu interakcji z marką.

 
Rozwiązania te mogą być dostarczane za pośrednictwem oprogramowania, które można wdrożyć lokalnie, w chmurach prywatnych lub za pośrednictwem platform tożsamości jako usługi (IDaaS) . Niektóre platformy udostępniają swoje możliwości — w tym możliwości administracyjne — za pośrednictwem interfejsów API i są przeznaczone dla zespołów programistycznych, które chcą osadzić usługi CIAM w swoich aplikacjach. Niezależnie od metody dostarczania, celem jest zapewnienie bezproblemowego i bezpiecznego dostępu do aplikacji cyfrowych.

•	Zintegrowana konsola sterująca
Umożliwiająca wygodne i praktyczne wykorzystywanie wszystkich powyższych funkcji, systemów z jednego panelu w czasie rzeczywistym. Jej celem jest zapewnienie wydajności, wygody obsługi eksploatowania zintegrowanych funkcji systemu IAM.

