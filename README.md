# English Trainer – specyfikacja projektu

**Autor:** Joanna Tchórzewska

**Przedmiot:** Programowanie w C++

**Rok akademicki:** 2026/2027

## 1. Opis projektu

Celem projektu jest stworzenie programu wspomagającego samodzielną naukę języka angielskiego. Program będzie umożliwiał naukę słownictwa, rozwiązywanie różnych rodzajów zadań językowych oraz sprawdzanie swoich postępów.

Chciałabym, aby użytkownik miał możliwość zarówno korzystania z gotowych materiałów, jak i dodawania własnych słówek i ćwiczeń. Program będzie również zapamiętywał wyniki użytkownika, dzięki czemu możliwe będzie powtarzanie zadań, które wcześniej sprawiały mu trudność.

Program zostanie napisany obiektowo w języku C++ i będzie korzystał z lokalnej bazy danych SQLite.

## 2. Podstawowe funkcjonalności

### Nauka słownictwa

Nauka słownictwa będzie odbywała się za pomocą fiszek polsko-angielskich oraz angielsko-polskich, podzielonych na kategorie tematyczne. Użytkownik będzie miał możliwość wyboru kategorii oraz kierunku tłumaczenia.

Dostępne będą dwa tryby nauki:

- Tryb klasyczny – użytkownik odsłania tłumaczenie słówka, a następnie sam ocenia, czy znał odpowiedź.
- Tryb wpisywania – użytkownik samodzielnie wpisuje tłumaczenie, a program porównuje je z poprawnymi wariantami odpowiedzi zapisanymi w bazie danych.

Program nie będzie sprawdzał tłumaczeń całych zdań ani samodzielnie rozpoznawał synonimów. Użytkownik będzie mógł dodawać własne fiszki oraz określać akceptowane tłumaczenia.

### Ćwiczenia językowe

Program będzie obsługiwał trzy rodzaje zadań:

- Zadania jednokrotnego wyboru (ABCD).
- Uzupełnianie luk w zdaniach (Open Cloze).
- Słowotwórstwo (Word Formation).

Po udzieleniu odpowiedzi użytkownik będzie mógł sprawdzić jej poprawność oraz zobaczyć prawidłową odpowiedź i jej wyjaśnienie, jeśli zostało ono dodane do zadania.

### Testy i powtórki

- Tworzenie testów poprzez losowanie zadań z bazy danych.
- Możliwość wyboru kategorii i liczby zadań.
- Wyświetlanie wyniku po zakończeniu testu.
- Zapamiętywanie błędnie rozwiązanych zadań i możliwość ich ponownego wykonania.

### Zarządzanie materiałami

- Dodawanie własnych słówek i zadań.
- Import gotowych zestawów materiałów z plików o określonym formacie.
- Zapisywanie materiałów w bazie danych.

### Statystyki

- Liczba poprawnych i błędnych odpowiedzi.
- Procentowa skuteczność użytkownika.
- Statystyki dla poszczególnych kategorii.
- Zapisywanie wyników pomiędzy kolejnymi uruchomieniami programu.

## 3. Komunikacja z użytkownikiem

W podstawowej wersji program będzie działał w terminalu. Użytkownik będzie wybierał odpowiednie opcje z menu oraz wpisywał odpowiedzi i pozostałe dane za pomocą klawiatury.

### Przewidywane menu główne

1. Nauka słownictwa.
2. Ćwiczenia językowe.
3. Losowy test.
4. Powtórka błędnie rozwiązanych zadań.
5. Zarządzanie materiałami.
6. Statystyki.
7. Pomoc.
8. Zakończenie programu.

### Działanie poszczególnych opcji

**1. Nauka słownictwa**

Podmenu:
- Fiszki klasyczne.
- Fiszki z wpisywaniem odpowiedzi.

Po wybraniu trybu program zapyta użytkownika o kategorię tematyczną oraz kierunek tłumaczenia (PL–EN lub EN–PL), a następnie rozpocznie sesję nauki.

**2. Ćwiczenia językowe**

Podmenu:
- ABCD.
- Open Cloze.
- Word Formation.

Po wybraniu rodzaju ćwiczeń program zapyta o kategorię tematyczną i rozpocznie wyświetlanie zadań.

**3. Losowy test**

Program zapyta użytkownika kolejno o:

- Rodzaj zadań (jeden wybrany lub wszystkie).
- Kategorię tematyczną (jedną wybraną lub wszystkie).
- Liczbę pytań.

Na podstawie podanych informacji program wylosuje zadania z bazy danych. W przypadku słownictwa wykorzystany zostanie tryb wpisywania tłumaczenia. Wynik testu i poprawne odpowiedzi zostaną wyświetlone po jego zakończeniu.

**4. Powtórka błędnie rozwiązanych zadań**

Program pobierze zadania, w których ostatnia odpowiedź użytkownika była niepoprawna, i umożliwi ich ponowne rozwiązanie.

**5. Zarządzanie materiałami**

Podmenu:
- Dodawanie fiszek.
- Dodawanie ćwiczeń językowych.
- Import materiałów z pliku.

W przypadku dodawania materiałów program poprosi o wprowadzenie danych potrzebnych do utworzenia danego zadania, a w przypadku importu o podanie ścieżki do pliku.

**6. Statystyki**

Podmenu:
- Statystyki ogólne.
- Statystyki według kategorii.

**7. Pomoc**

Wyświetlenie krótkiej instrukcji obsługi programu.

**8. Zakończenie programu**

Zamknięcie aplikacji.

Po zakończeniu korzystania z danej funkcji użytkownik będzie mógł wrócić do menu głównego.

Instrukcja obsługi będzie dostępna również po uruchomieniu programu z argumentem `-help`.

Program będzie sprawdzał poprawność wprowadzanych danych i wyświetlał odpowiednie komunikaty w przypadku błędów.

## 4. Przewidywana struktura klas

| Klasa | Przeznaczenie |
|---|---|
| `Exercise` | Abstrakcyjna klasa bazowa dla różnych rodzajów ćwiczeń. |
| `Vocabulary` | Klasa pochodna odpowiedzialna za fiszki i sprawdzanie tłumaczeń. |
| `MultipleChoice` | Klasa pochodna obsługująca zadania ABCD. |
| `GapExercise` | Klasa pochodna obsługująca uzupełnianie luk i słowotwórstwo. |
| `ExerciseBank` | Zarządzanie zadaniami, tworzenie obiektów ćwiczeń, filtrowanie, losowanie oraz przygotowywanie zapytań SQL dotyczących materiałów. |
| `LearningSession` | Obsługa przebiegu nauki, testów i powtórek. |
| `Progress` | Rejestrowanie wyników, obliczanie statystyk, identyfikowanie błędnie rozwiązanych zadań oraz przygotowywanie zapytań SQL dotyczących wyników. |
| `DatabaseManager` | Techniczna obsługa bazy danych SQLite, otwieranie i zamykanie połączenia, wykonywanie zapytań SQL oraz zwracanie ich wyników. |
| `FileManager` | Import materiałów z plików. |

### Współpraca klas

Klasy `Vocabulary`, `MultipleChoice` oraz `GapExercise` będą dziedziczyły po abstrakcyjnej klasie `Exercise`, dzięki czemu możliwe będzie przechowywanie i obsługiwanie różnych rodzajów ćwiczeń w jednym kontenerze.

Klasa `DatabaseManager` będzie odpowiadała jedynie za techniczną obsługę bazy danych oraz wykonywanie zapytań SQL. Za przygotowywanie konkretnych zapytań będą odpowiadały klasy `ExerciseBank` i `Progress`, każda w zakresie swoich funkcjonalności.

Klasy reprezentujące poszczególne ćwiczenia nie będą bezpośrednio komunikowały się z bazą danych. Potrzebne dane będą przekazywane im podczas tworzenia obiektów przez `ExerciseBank`.

Klasa `LearningSession` będzie korzystała z `ExerciseBank` w celu pobierania zadań oraz z `Progress` w celu rejestrowania wyników.

Podczas importowania materiałów `FileManager` będzie odpowiadał za odczyt danych z pliku, które następnie zostaną przekazane do `ExerciseBank` w celu zapisania ich w bazie danych.

W projekcie planuję wykorzystać m.in. enkapsulację, dziedziczenie, polimorfizm, klasy abstrakcyjne oraz inteligentne wskaźniki.

Kod zostanie podzielony na pliki nagłówkowe (`.h`), pliki implementacyjne (`.cpp`) oraz plik `main.cpp`.

Struktura klas może ulec zmianie podczas tworzenia programu.

## 5. Baza danych

Materiały do nauki oraz wyniki użytkownika będą przechowywane w lokalnej bazie danych SQLite.

Wstępnie zakładam wykorzystanie czterech tabel przechowujących:

- Kategorie tematyczne.
- Słówka i zadania językowe.
- Odpowiedzi przypisane do zadań.
- Wyniki użytkownika.

Program będzie korzystał z gotowych zadań zapisanych w bazie danych, a nie samodzielnie generował ich treści.

## 6. Wykorzystywane technologie i biblioteki

- C++17.
- Biblioteka standardowa C++ (STL).
- SQLite – przechowywanie materiałów i wyników.
- Opcjonalnie nlohmann/json – import materiałów z plików JSON.
- CMake – kompilacja programu.
- Git i GitHub – kontrola wersji.

W repozytorium znajdzie się plik `README.md` z opisem programu oraz instrukcją kompilacji i obsługi. Przygotowane zostaną również przykładowe zestawy materiałów i scenariusze testowe.

Wykorzystanie AI podczas tworzenia projektu będzie dokumentowane w pliku `AI_LOG.md`.

## 7. Możliwe rozszerzenia

Jeżeli czas na to pozwoli, chciałabym rozbudować program o:

- Automatyczne wyznaczanie terminów kolejnych powtórek.
- Wykresy przedstawiające postępy w nauce.
- Graficzny interfejs użytkownika z wykorzystaniem Qt.

Rozszerzenia te są opcjonalne i nie są wymagane do działania podstawowej wersji programu.
