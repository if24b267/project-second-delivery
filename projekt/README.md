# Formel 1 und Wetter – Big Data Analytics Final Project (Zwischenlieferung)

Frage: Wie stark beeinflusst das Wetter den Ausgang eines Formel-1-Rennens?

## Inhalt
- `f1_wetter_projekt.ipynb` – Haupt-Notebook (alle 4 Schichten, Big-Data-Kriterien, Stand)
- `requirements.txt` – benötigte Bibliotheken
- `data/raw/` – unveränderte API-Antworten (Jolpica F1, Open-Meteo)
- `data/processed/` – bereinigte Tabellen (Parquet/CSV)
- `output/` – Diagramme

## Ausführen (GitHub Codespace mit dem Kurs-Devcontainer: Python 3.11, Java 17)
1. `pip install -r requirements.txt`
2. MongoDB Atlas (kostenlos) einrichten und die Verbindungs-URL (`mongodb+srv://...`) bereithalten.
   Sie wird beim Ausführen der MongoDB-Zelle abgefragt oder als Umgebungsvariable `MONGO_URI` gesetzt.
   Ohne URL wird nur der MongoDB-Teil übersprungen.
3. Notebook von oben nach unten ausführen (Run All). Die API-Antworten werden in `data/raw/` zwischengespeichert,
   ein zweiter Lauf braucht keine API-Aufrufe mehr.

## Datenquellen
- Jolpica F1 API (Ergast-kompatibel): https://api.jolpi.ca/ergast/f1/
- Open-Meteo Historical Weather API: https://archive-api.open-meteo.com/v1/archive (Quellenangabe: Open-Meteo.com)

Die Tabellen in PostgreSQL haben das Präfix `if24b267_f1w_` (Schema `streaming_data`).
