# PolicyLens Mini

**Redaktionelle KI zur Erkennung von Änderungen in Gesetzestexten**

Ein exploratives NLP-Projekt zur Frage, ob ein lokal ausgeführtes Sprachmodell inhaltliche Änderungen zwischen zwei Gesetzesfassungen besser erkennt als einfache Textregeln – und wie zuverlässig seine Erklärungen und Quellenbelege sind.

## Daten & Methodik

Zehn ausgewählte Textpaare zur Krankenhausreform aus parlamentarischen Originaldokumenten: [Regierungsentwurf (BT-Drs. 21/2512)](https://dserver.bundestag.de/btd/21/025/2102512.pdf), [Ausschussunterlagen (BT-Drs. 21/4527)](https://dserver.bundestag.de/btd/21/045/2104527.pdf) und [Beschlussfassung (BR-Drs. 120/26)](https://dserver.bundestag.de/brd/2026/0120-26.pdf). Zwei Paare dienen der Entwicklung, acht der abschließenden Evaluation.

- **Baseline:** exakter Textvergleich, Datumsextraktion (Regex) und lexikalische Ähnlichkeit (`difflib`, Schwellenwert 0,9).
- **LLM:** Qwen3:8b über die lokale Ollama-API, fester Prompt, strukturierte JSON-Ausgabe mit Pydantic.
- **Qualitätssicherung:** Vergleich mit Referenzlabels, Prüfung wörtlicher Textbelege und KI-gestützte, menschlich bestätigte Fehleranalyse.

## Ergebnisse

| Methode | Korrekt | Accuracy | F1 (inhaltliche Änderung) |
|---|---:|---:|---:|
| Regelbasierte Baseline | 7/8 | 87,5 % | 0,909 |
| Qwen3:8b | 7/8 | 87,5 % | 0,909 |

Das LLM erreichte bei 2/8 Fällen die Referenzkategorie; bei 3/8 waren die Belege auf beiden Seiten exakt und nicht leer. Die bestätigte Erklärungsbewertung ergab 3/8 korrekte, 4/8 teilweise korrekte und 1/8 fehlerhafte Erklärungen.

**Fazit:** Auf dieser Stichprobe verbessert das LLM die binäre Klassifikation nicht. Richtige Labels allein gewährleisten keine verlässlichen Erklärungen oder Quellenbelege. Redaktionelle Überprüfung bleibt notwendig.

## Projektstruktur

| Ordner | Inhalt |
|---|---|
| `notebooks/` | [Baseline](notebooks/01_exploration_baseline.ipynb), [LLM-Integration](notebooks/02_llm_ollama.ipynb), [Evaluation](notebooks/03_evaluation.ipynb) |
| `data/` | Referenzdatensatz und Annotationen |
| `config/` | Modell- und Experimentkonfiguration |
| `results/` | [Metriken](results/evaluation_metrics.csv), [Detailergebnisse](results/evaluation_results.csv), [Human Review](results/explanation_review.csv) und gespeicherte Modellantworten |

## Ausführung

Python 3.12 empfohlen. Im Projektordner:

```bash
python3 -m pip install -r requirements.txt
```

Notebooks in VS Code/Jupyter mit dem passenden Kernel der Reihe nach öffnen. Mit `RUN_LOCAL = False` und `RUN_TEST = False` werden die vorhandenen Modellantworten ausgewertet; Ollama oder ein API-Key sind dafür nicht erforderlich. Neue lokale Inferenz erfordert Ollama und die ursprüngliche Modellversion und -konfiguration. Referenzdaten (inklusive Dateibytes) und Konfiguration unverändert lassen.

## Limitationen & KI-Unterstützung

Die kleine, gezielt ausgewählte Stichprobe erlaubt keine allgemeingültigen Güteaussagen. Das LLM erhält zusätzlichen Kontext, die Baseline nicht. Referenzannotation und Erklärungsbewertung sind KI-gestützt und menschlich bestätigt, aber nicht unabhängig oder verblindet.

**Nadine Daum · Dezember 2026.** ChatGPT unterstützte Konzeption, Datenaufbereitung, Annotation, Codeentwicklung und Fehleranalyse. Nadine führte die Notebooks und Modellläufe aus, prüfte die Ergebnisse und bestätigte die Annotationen und Erklärungsbewertungen. Das Projekt ist ein Forschungsprototyp, keine produktionsreife Redaktionstool-Lösung.
