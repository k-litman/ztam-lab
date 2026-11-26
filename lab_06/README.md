# Lab 06 - Nawigacja, wspólny stan i formularze w Ionic React

## Co zostało zrealizowane

W trakcie laboratorium utworzono projekt Ionic React z szablonu `tabs` i zbudowano w nim aplikację, w której kilka zakładek korzysta ze wspólnych danych (biblioteka Zustand), a ostatnia zakładka zawiera formularz krokowy z walidacją (react-hook-form + Swiper).

Aplikacja spełnia wszystkie wymagania, tj.:

- **zakładki** (`src/App.tsx`):
  - zakładki „Ludzie”, „Obserwowani” i „Rejestracja” z ikonami `people`, `heart` i `create`
- **wspólny stan - Zustand**:
  - typ `Person` i dane startowe (`src/data/people.ts`), zdjęcia z serwisu pravatar.cc
  - store `usePeopleStore` (`src/store/peopleStore.ts`) z listą osób i funkcjami `toggleFollowing` oraz `addPerson`, które tworzą nowy stan zamiast zmieniać stary
  - komponent `PersonItem` (`src/components/PersonItem.tsx`) z awatarem `IonAvatar`, imieniem i nazwiskiem oraz przyciskiem „Obserwuj” / „Obserwujesz”
  - zakładka „Ludzie” (`src/pages/Tab1.tsx`) pokazuje wszystkie osoby, a zakładka „Obserwowani” (`src/pages/Tab2.tsx`) tylko obserwowane, z komunikatem „Nikogo nie obserwujesz.” przy pustej liście
  - zmiana obserwowania na jednej zakładce jest od razu widoczna na drugiej
  - filtrowanie obserwowanych odbywa się poza selektorem, żeby uniknąć błędu `Maximum update depth exceeded`
- **widok szczegółów - routing z parametrem** (`src/pages/PersonDetail.tsx`):
  - trasa `/tab1/:id`, parametr odczytywany przez `useParams` i zamieniany na liczbę
  - widok otwiera się „w środku” zakładki „Ludzie”, a `IonBackButton` (z `defaultHref="/tab1"`) wraca do listy
  - w szczegółach można zmienić obserwowanie, a zmiana jest widoczna na obu zakładkach
  - dla nieistniejącego numeru (np. `/tab1/99`) wyświetlany jest komunikat „Nie ma osoby o numerze 99.”
  - kliknięcie „Obserwuj” na liście nie otwiera szczegółów (`preventDefault` i `stopPropagation`)
- **pull-to-refresh** (`src/pages/Tab1.tsx`):
  - `IonRefresher` po przeciągnięciu listy w dół i sekundzie oczekiwania (`setTimeout`) dodaje na początek listy nową osobę „Nowa Osoba N” o numerze o 1 większym od największego
  - nowe osoby są przechowywane tylko w pamięci, po przeładowaniu strony lista wraca do stanu startowego
- **formularz krokowy** (`src/pages/Tab3.tsx`):
  - trzy kroki na slajdach Swiper: imię i nazwisko, hasło, telefon i e-mail
  - pola `IonInput` połączone z formularzem przez `Controller` z react-hook-form, walidacja w trybie `onChange`
  - reguły: wszystkie pola wymagane, hasło ma co najmniej 8 znaków, e-mail jest sprawdzany wzorcem
  - przycisk „Dalej” sprawdza przez `trigger` tylko pola bieżącego kroku i przechodzi dalej, gdy są poprawne
  - na krokach 2 i 3 przyciski „Wstecz” i „Dalej” / „Wyślij” obok siebie w siatce `IonGrid`
  - przesuwanie slajdów gestem jest wyłączone (`allowTouchMove={false}`), więc nie da się ominąć walidacji
  - „Wyślij” (`handleSubmit`) sprawdza wszystkie pola i wypisuje dane w konsoli
- **podsumowanie formularza** (`src/pages/Tab3.tsx`):
  - po wysłaniu dane zapisywane są w stanie, a pod formularzem pojawia się karta `IonCard` „Wysłane dane” z imieniem i nazwiskiem, telefonem i e-mailem
  - zamiast hasła wyświetlane są gwiazdki w liczbie równej długości hasła

Wykonano również zadania dla chętnych:

- numer telefonu musi mieć dokładnie 9 cyfr (reguła `pattern`)
- na przycisku zakładki „Obserwowani” wyświetlana jest liczba obserwowanych osób (`IonBadge`), pobierana w `App.tsx` ze store

## Uruchomienie

```bash
npm install
ionic serve
```

Gdy Ionic CLI nie jest zainstalowane globalnie, zamiast `ionic serve` można użyć `npx @ionic/cli serve`.

Aplikacja jest dostępna pod adresem http://localhost:8100/.

## Screenshoty

Lista osób:

![Lista osób](screenshots/ludzie.png)

Lista obserwowanych:

![Lista obserwowanych](screenshots/obserwowani.png)

Widok szczegółów osoby:

![Szczegóły osoby](screenshots/szczegoly.png)

Lista po odświeżeniu (z nową osobą):

![Lista po odświeżeniu](screenshots/odswiezenie.png)

Formularz z komunikatem błędu:

![Formularz z błędem](screenshots/formularz-blad.png)

Karta z wysłanymi danymi:

![Wysłane dane](screenshots/wyslane-dane.png)
