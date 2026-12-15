# Partien für den Modern Chess Trainer

Turnierpartien von Spitzenspielern (Elo-Schnitt ab 2200) ab 2026, aufbereitet als Stellungs-Index für den Reiter
„Partien“ im Analysebrett des [Modern Chess Trainers](https://trainer.modernchess.de).

**Quelle:** [Lichess-Übertragungen](https://database.lichess.org/#broadcasts) (lichess.org), Lizenz
[Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Diese Aufbereitung steht unter derselben Lizenz.

- `build_games_index.py` baut den Index (Auswahl und Dateiformat stehen oben im Skript).
- `.github/workflows/update.yml` lädt jeden Monat die neuen Übertragungen und veröffentlicht den Index im Zweig `dist`
  (wird bei jedem Lauf neu geschrieben, damit das Projekt klein bleibt). GitHub Pages zeigt den Zweig `dist` an:
  https://niclashuschenbeth.github.io/zugtrainer-partien/
