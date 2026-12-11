## Hi, I'm Lukas 👋

I build practical AI tools with a focus on privacy, measurable quality and real users.

### Featured project: ARKIV – local AI research assistant for archival sources

A privacy-first **retrieval-augmented generation (RAG)** system for art historians working with 16th-century German manuscripts (Early New High German, no fixed spelling). It runs entirely on local hardware, so unpublished sources never leave the machine.

- **Hybrid search** (vector + full text + trigram) with query expansion to historical spelling variants and person/place registers. A query for the normalized name finds the person in every known spelling.
- **Question answering with verified citations:** a local LLM answers with a modern paraphrase, and every quotation is checked verbatim against the source. Guards reject unsupported answers.
- **Automatic metadata extraction** (sender, recipient, place, date, genre) with deterministic post-processing, register-based name normalization, saint's-day dating (Julian/Gregorian) and a review workflow with a correction log.
- **Research interface:** chat with source view, concordance, timeline, correspondence network, place map, text comparison, glossary, notes, Zotero export.
- **Evaluation-driven:** dev/test/external splits, Recall@k and MRR, citation correctness, per-field extraction accuracy. One change per measurement, no tuning on the test set.

| Document table with search across spellings | Place map (server-rendered SVG) | Correspondence network |
|---|---|---|
| ![Document table](bilder/arkiv-stuecke.png) | ![Place map](bilder/arkiv-orte.png) | ![Correspondence network](bilder/arkiv-korrespondenz.png) |

<sub>Screenshots of the local research interface. Source text, names and questions are blurred because the sources are unpublished.</sub>

**Stack:** n8n · PostgreSQL + pgvector · Ollama (bge-m3, qwen3:8b) · Python · JavaScript · SQL · Docker Compose · NocoDB · Caddy

The repository is private because it contains material from unpublished archival sources. **Code walkthrough or access on request.**

---

<details>
<summary>🇩🇪 Deutsch</summary>

### Projekt: ARKIV – lokale KI-Recherche in Archivquellen

Ein datenschutzfreundliches **RAG-System** für die Kunstgeschichte: Es durchsucht transkribierte Briefe und Akten des 16. Jahrhunderts in Frühneuhochdeutsch, beantwortet Fragen mit wörtlich geprüften Zitaten und füllt Metadaten (Aussteller, Empfänger, Ort, Datum, Gattung) automatisch aus. Alles läuft lokal; unveröffentlichte Quellen verlassen den Rechner nicht.

Schwerpunkte: hybride Suche mit Schreibvarianten und Registern, Zitatprüfung gegen das Original, regelbasierte Nachbearbeitung der Extraktion, Datierung nach Heiligentagen, Forschungsoberfläche, und Messung jeder Änderung an getrennten Entwicklungs- und Prüfsets.

Das Repository ist privat, weil es Material aus unveröffentlichten Quellen enthält. **Einblick in den Code auf Anfrage.**

</details>
