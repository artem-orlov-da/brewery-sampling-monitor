# Brewery Sampling Monitor

Automatyzacja monitorowania realizacji poboru próbek
laboratoryjnych w środowisku produkcyjnym.

## 1. Informacje o projekcie

| Informacja | Szczegóły |
|---|---|
| Autor | Artem Orlov |
| Typ projektu | Business Process Automation |
| Forma prezentacji | Case Study |
| Status | Wdrożony i użytkowany |
| Środowisko | Przedsiębiorstwo produkcyjne |
| Technologie | Excel, Power Query, VBA |
| Metoda tworzenia | AI-Assisted Development |

## 2. Problem biznesowy

Przed wdrożeniem rozwiązania realizacja poboru próbek
laboratoryjnych była monitorowana za pomocą papierowej
ewidencji aktualizowanej ręcznie przez pracowników.

Dotychczasowy proces wymagał ręcznego porównywania
informacji dotyczących planowanej produkcji oraz
zrealizowanych poborów próbek.

Istniało ryzyko przeoczenia wymaganych próbek,
powielania czynności oraz błędnej interpretacji
aktualnego stanu realizacji zadań.

## 3. Cel projektu

Celem projektu było usprawnienie procesu monitorowania
poboru próbek poprzez:

- zastąpienie papierowej ewidencji rozwiązaniem cyfrowym,
- automatyzację aktualizacji danych,
- ograniczenie ręcznego wprowadzania informacji,
- prezentowanie aktualnego stanu realizacji zadań,
- zwiększenie przejrzystości procesu,
- ograniczenie ryzyka przypadkowej modyfikacji danych,
- uproszczenie obsługi przez pracowników produkcji.

## 4. Zakres rozwiązania

Rozwiązanie zostało opracowane jako rozszerzenie
istniejącego skoroszytu Microsoft Excel.

Obejmuje dwa główne obszary:

### Monitorowanie tygodniowe

- Aktualizacja informacji na podstawie planu produkcji.
- Identyfikacja produktów przewidzianych do produkcji.
- Prezentowanie informacji o wymaganych próbkach.
- Monitorowanie realizacji poboru próbek.
- Automatyczne prezentowanie statusu miesięcznego.

### Monitorowanie miesięczne

- Tworzenie listy unikalnych produktów.
- Monitorowanie realizacji wymaganych poborów.
- Wyróżnianie produktów zaplanowanych do produkcji
  w bieżącym tygodniu.
- Automatyczne przygotowanie ewidencji na kolejny miesiąc.

## 5. Architektura rozwiązania

    Zewnętrzny plan produkcji
                |
                v
          Power Query
                |
                v
    Filtrowanie i transformacja danych
                |
                v
    Aktualizacja list produktów
                |
                v
    Formuły i reguły biznesowe Excel
                |
                v
    Monitorowanie tygodniowe i miesięczne
                |
                v
    Prezentacja aktualnego stanu realizacji

## 6. Wykorzystane technologie

| Technologia | Zastosowanie |
|---|---|
| Microsoft Excel | Interfejs użytkownika i przetwarzanie danych |
| Power Query | Import, filtrowanie i transformacja danych |
| VBA | Automatyzacja powtarzalnych operacji |
| Formuły Excel | Reguły biznesowe i obliczenia |
| Formatowanie warunkowe | Wizualizacja statusów |
| Ochrona arkuszy | Ograniczenie przypadkowych modyfikacji |
| Generatywna AI | Wsparcie tworzenia i rozwoju rozwiązania |

## 7. Automatyzacja procesów

Rozwiązanie wykorzystuje cztery główne mechanizmy
automatyzacji.

### Przygotowanie nowego tygodnia

- Aktualizacja danych i list produktów.
- Usunięcie oznaczeń z poprzedniego tygodnia.
- Przygotowanie arkusza do dalszej pracy.
- Przywrócenie ochrony arkusza.

### Przygotowanie nowego miesiąca

- Wyczyszczenie oznaczeń i komentarzy.
- Przygotowanie ewidencji na nowy okres.

### Ochrona arkuszy

- Zabezpieczenie formuł i obszarów automatycznych.
- Pozostawienie dostępnych pól przeznaczonych
  do obsługi przez użytkowników.

### Aktualizacja danych

- Odświeżanie danych za pomocą Power Query.
- Aktualizacja informacji wykorzystywanych
  przez pozostałe elementy rozwiązania.

## 8. Integralność danych

Istotnym elementem projektu było ograniczenie ryzyka
przypadkowego usunięcia lub zmodyfikowania formuł.

Zastosowano:

- ochronę arkuszy,
- ograniczenie dostępu do obszarów obliczeniowych,
- automatyczną aktualizację danych,
- rozdzielenie pól edytowalnych i automatycznych,
- wizualne oznaczenia statusów realizacji.

## 9. Mój zakres odpowiedzialności

Projekt powstał z mojej własnej inicjatywy.

Mój zakres odpowiedzialności obejmował:

- identyfikację problemu biznesowego,
- analizę istniejącego procesu,
- określenie wymagań funkcjonalnych,
- zaprojektowanie struktury rozwiązania,
- definiowanie reguł biznesowych,
- tworzenie i rozwijanie automatyzacji przy wsparciu AI,
- testowanie rozwiązania w środowisku produkcyjnym,
- identyfikację i usuwanie błędów,
- przygotowanie instrukcji użytkownika,
- przekazanie rozwiązania pracownikom,
- komunikację z laboratorium i personelem technicznym,
- zgłoszenie rozwiązania w ramach inicjatywy Kaizen.

## 10. Wdrożenie i efekty

Rozwiązanie zostało wdrożone w rzeczywistym środowisku
produkcyjnym i jest wykorzystywane przez pracowników.

Zaobserwowane efekty:

- zastąpienie papierowej ewidencji rozwiązaniem cyfrowym,
- automatyzacja aktualizacji list produktów,
- ograniczenie zakresu ręcznego wprowadzania danych,
- zwiększenie przejrzystości stanu realizacji zadań,
- uproszczenie przygotowania kolejnych okresów,
- zabezpieczenie kluczowych elementów arkusza.

Rozwiązaniem zainteresował się również personel
techniczny innej linii produkcyjnej.

Nie przeprowadzono formalnych pomiarów oszczędności
czasu ani finansowych wskaźników efektywności.
Z tego względu projekt nie przedstawia szacunkowych
korzyści jako potwierdzonych wyników.

## 11. Rozwój i utrzymanie

Po wdrożeniu rozwiązanie było rozwijane na podstawie
doświadczeń wynikających z jego codziennego użytkowania.

Wprowadzane usprawnienia obejmowały:

- poprawę mechanizmów aktualizacji danych,
- modyfikację formuł,
- rozszerzenie funkcjonalności,
- poprawę ochrony arkuszy,
- usuwanie wykrytych błędów,
- dostosowanie rozwiązania do zmieniających się
  warunków produkcyjnych.

## 12. Wykorzystanie generatywnej AI

Generatywna AI była wykorzystywana jako narzędzie
wspierające tworzenie i rozwijanie rozwiązania.

Wsparcie AI obejmowało między innymi:

- tworzenie i modyfikowanie kodu VBA,
- analizowanie formuł Excel,
- rozwiązywanie problemów technicznych,
- analizę błędów,
- opracowywanie alternatywnych rozwiązań.

Za wymagania biznesowe, decyzje dotyczące funkcjonalności,
weryfikację działania i praktyczne wdrożenie odpowiadałem
osobiście.

## 13. Ograniczenia

- Zależność od zewnętrznych źródeł danych.
- Konieczność zachowania odpowiedniej struktury
  dokumentów źródłowych.
- Zależność od środowiska Microsoft Excel.
- Konieczność przestrzegania instrukcji przez użytkowników.
- Brak modułu historycznej archiwizacji danych.
- Brak potwierdzonego wdrożenia na innych liniach.

Rozwiązanie ma charakter operacyjny i służy monitorowaniu
realizacji poboru próbek, a nie analizie wyników badań
laboratoryjnych.

## 14. Poufność

Ze względu na ochronę informacji przedsiębiorstwa
repozytorium zawiera wyłącznie opis projektu.

Nie udostępniono:

- oryginalnego skoroszytu Excel,
- wewnętrznych danych produkcyjnych,
- dokumentów źródłowych,
- kodu VBA,
- zapytań Power Query,
- wewnętrznej dokumentacji przedsiębiorstwa.

## 15. Autor

**Artem Orlov**

Data Analytics Student | Business Process Automation |
AI-Assisted Development

GitHub: https://github.com/artem-orlov-da