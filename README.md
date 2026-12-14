# hyperspec_mapa_wytchnienia
Analiza temperatury powierzchni (LST) Krakowa, model ML oraz aplikacja webowa - projekt koła naukowego HyperSpec AGH

# 🌡️ Termiczna Mapa Wytchnienia – Kraków

Projekt rozgrzewkowy realizowany w ramach **Koła Naukowego Informatyki Geoprzestrzennej HyperSpec AGH**.

## 🎯 Cel projektu
Celem projektu jest analiza temperatury powierzchni (LST) na obszarze Krakowa, kategoryzacja przestrzeni miejskiej za pomocą modelu uczenia maszynowego (ML) oraz stworzenie interaktywnej aplikacji webowej. Aplikacja pozwoli użytkownikowi wskazać swoją lokalizację, określić oczekiwaną różnicę temperatur i wyznaczyć **najkrótszą trasę spacerem do najbliższego chłodniejszego miejsca**.

## 📁 Gdzie co trzymamy? (Ważne zasady!)
* **GitHub (to repozytorium):** trzymamy tutaj wyłącznie **kod** (skrypty w Pythonie, kod aplikacji webowej, pliki konfiguracyjne `requirements.txt`, dokumentację).
* **Dysk Google:** trzymamy tutaj **ciężkie dane przestrzenne** (rastry `.tif`, paczki z ArcGIS Pro, surowe zobrazowania satelitarne, pełne warstwy wektorowe). **Nie wrzucamy dużych plików mapowych do repozytorium!**

## 🗂️ Struktura projektu
* `data_sample/` – lekkie próbki danych testowych (np. mały wycinek CSV/GeoJSON do testów kodu)
* `ml_model/` – skrypty w Pythonie odpowiedzialne za przetwarzanie cech i kategoryzację termiczną (AI/ML)
* `routing/` – skrypty wyznaczające sieć pieszą i najkrótsze trasy spacerowe (`OSMnx`, `NetworkX`)
* `web_app/` – kod interaktywnej aplikacji webowej (`Streamlit` / `Folium`)

## 🚀 Jak zacząć pracę z repozytorium?
1. Sklonuj repozytorium na swój komputer:
   
```bash
   git clone [https://github.com/berlinskaala/hyperspec_mapa_wytchnienia.git](https://github.com/berlinskaala/hyperspec_mapa_wytchnienia.git)
