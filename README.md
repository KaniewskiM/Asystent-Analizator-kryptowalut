# Asystent - Analizator kryptowalut

Desktopowa aplikacja w **C++ i Qt 6**, która łączy bieżące i historyczne dane rynkowe z analizą generowaną przez AI. Pomaga śledzić rynek kryptowalut, przeglądać wykresy i wiadomości oraz wykonywać proste obliczenia podatku od zysku.

Aplikacja nie obsługuje portfeli ani nie składa zleceń na giełdzie. Pobiera publiczne dane i prezentuje je w jednym oknie.

## Co potrafi

- **Podgląd rynku:** wyświetla bieżące ceny BTC w PLN i USD oraz ceny tokenizowanego złota PAX Gold (PAXG) w USD.
- **Analiza kryptowalut:** pobiera 24-godzinne dane rynkowe, takie jak zmiana ceny, zakres cen i obrót, a następnie tworzy opisową analizę przy użyciu wybranego modelu AI.
- **Wykresy historyczne:** generuje wykresy liniowe lub świecowe dla wybranego zakresu dat. Dane pobiera z Binance, a w razie problemu próbuje skorzystać z MEXC.
- **Kapitalizacja rynkowa:** może oszacować ją na podstawie ceny i podaży w obiegu pobranej z CoinGecko.
- **Biuletyn wiadomości:** pobiera kanał RSS Cointelegraph i przygotowuje podsumowanie wybranego zakresu czasu.
- **Asystent AI:** odpowiada na pytania o kryptowaluty i blockchain, korzystając z lokalnego Ollama albo Google Gemini.
- **Kalkulator podatku:** szacuje zysk, podatek według stawki 19% i kwotę po podatku na podstawie podanych wartości zakupu i sprzedaży.

Obliczenia podatkowe mają charakter orientacyjny i nie uwzględniają indywidualnej sytuacji podatnika. Analizy AI nie są poradą inwestycyjną.

## Technologie i dane

- C++17, Qt 6 Widgets, Charts, Network i Concurrent
- CMake do konfiguracji i budowania aplikacji
- Python 3 oraz Pandas i Plotly do generowania wykresów
- Binance i MEXC — ceny i historyczne dane rynkowe
- CoinGecko — podaż kryptowalut
- Cointelegraph RSS — wiadomości
- Ollama lub Google Gemini — odpowiedzi i analizy AI

## Wymagania

- CMake 3.16 lub nowszy oraz kompilator C++17
- Qt 6 z modułami Widgets, Charts, Network, Concurrent i Test
- Python 3.10+ oraz `pip`
- `curl` dostępny w systemie
- Do funkcji AI: działający serwer Ollama z pobranym modelem albo klucz API Google Gemini

## Budowanie i uruchamianie

Zainstaluj zależności Pythona z katalogu głównego repozytorium:

```powershell
python -m pip install -r asystent/requirements.txt
```

Najprościej otworzyć w Qt Creatorze plik `asystent/CMakeLists.txt`, wybrać zestaw Qt 6 z kompilatorem C++17, a następnie skonfigurować i zbudować projekt.

Można też użyć CMake z terminala, jeśli Qt 6 jest skonfigurowane w środowisku:

```powershell
cmake -S asystent -B build
cmake --build build --config Release
```

## Konfiguracja AI

W zakładce **Ustawienia** wybierz dostępny model Ollama albo zapisz klucz Google Gemini. Klucz jest przechowywany lokalnie w pliku `api_key.txt` w katalogu roboczym aplikacji. Plik ten jest wykluczony z repozytorium — nie publikuj go ani nie wklejaj klucza do kodu.

Dla Ollama uruchom lokalny serwer i pobierz model, na przykład:

```powershell
ollama run llama3.1
```

## Struktura projektu

- `asystent/` — kod C++, interfejs Qt, plik CMake i skrypt generujący wykresy
- `asystent/requirements.txt` — biblioteki Pythona wymagane do wykresów
- `docs/` — wygenerowana dokumentacja Doxygen
- `tests/` — dodatkowe pliki testowe