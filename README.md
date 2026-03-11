Black Desert Online Market Analytics
Opis projektu

Celem projektu jest stworzenie platformy internetowej umożliwiającej analizę rynku w grze Black Desert Online. Narzędzie ma pozwolić graczom na przeanalizowanie całego rynku w ciągu kilku minut, podczas gdy obecnie podobne analizy wykonywane ręcznie mogą zajmować nawet kilka godzin.

Aplikacja zbiera dane rynkowe, zapisuje je w bazie danych, przeprowadza analizę oraz prezentuje wyniki w postaci czytelnych wizualizacji na stronie internetowej.

Choć projekt opiera się na danych z gry komputerowej, jego architektura i pipeline danych odzwierciedlają rzeczywiste procesy wykorzystywane w data engineering i data science.

Źródło danych
- Dane rynkowe są pobierane z API Arsha.
- dane pobierane są raz dziennie
- odpowiedzi zapisywane są w bazie PostgreSQL
- przechowywana jest historia danych umożliwiająca dalszą analizę

Przetwarzanie danych
Po zebraniu danych wykonywane są różne operacje analityczne, m.in.:
- analiza trendów cenowych
- analiza zmienności rynku
- obliczanie wskaźników rotacji (turnover)
- filtrowanie i agregacja danych
- podstawowe prognozowanie (forecasting)

Do zbierania danych oraz ich analizy wykorzystywany jest Python.

Wizualizacja
Przetworzone dane są prezentowane użytkownikom poprzez interfejs webowy, w formie:
- wykresów
- tabel
- podsumowań rynku

Pozwala to na szybkie zrozumienie aktualnej sytuacji na rynku w grze.

Technologie
- Python – pobieranie danych i analiza
- PostgreSQL – przechowywanie danych
- Java – backend aplikacji webowej
- Frontend webowy – wizualizacja danych

Cel projektu
Głównym celem projektu jest rozwijanie podstawowych umiejętności w zakresie:
- data engineering
- analizy danych
- projektowania pipeline'ów danych
- przetwarzania danych rynkowych

Zastosowana architektura może zostać wykorzystana również w innych kontekstach, takich jak analiza rynków finansowych, systemy tradingowe czy badania ekonomiczne.
