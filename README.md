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

- Nauka za pomocą fiszek w obu kierunkach (PL–EN i EN–PL).
- Samodzielne wpisywanie tłumaczeń i sprawdzanie ich poprawności.
- Podział słownictwa na kategorie tematyczne.
- Możliwość wyboru kategorii do nauki.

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

W podstawowej wersji program będzie działał w terminalu. Użytkownik będzie wybierał odpowiednie opcje z menu oraz wpisywał odpowiedzi za pomocą klawiatury.

Przewidywane menu główne:

1. Nauka słownictwa.
2. Ćwiczenia językowe.
3. Losowy test.
4. Powtórka błędnie rozwiązanych zadań.
5. Zarządzanie materiałami.
6. Statystyki.
7. Pomoc.
8. Zakończenie programu.

Instrukcja obsługi będzie dostępna z poziomu menu oraz po uruchomieniu programu z argumentem `-help`.

Program będzie również sprawdzał poprawność wprowadzanych danych i wyświetlał odpowiednie komunikaty w przypadku błędów.

## 4. Przewidywana struktura klas

| Klasa | Przeznaczenie |
|---|---|
| `Exercise` | Abstrakcyjna klasa bazowa dla różnych rodzajów ćwiczeń. |
| `Vocabulary` | Klasa pochodna odpowiedzialna za fiszki i sprawdzanie tłumaczeń. |
| `MultipleChoice` | Klasa pochodna obsługująca zadania ABCD. |
| `GapExercise` | Klasa pochodna obsługująca uzupełnianie luk i słowotwórstwo. |
| `ExerciseBank` | Zarządzanie zadaniami, ich filtrowanie i losowanie. |
| `LearningSession` | Obsługa przebiegu nauki, testów i powtórek. |
| `Progress` | Zapisywanie wyników i obliczanie statystyk. |
| `DatabaseManager` | Komunikacja z bazą danych SQLite. |
| `FileManager` | Import materiałów z plików. |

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
