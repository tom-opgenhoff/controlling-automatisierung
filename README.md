# Automatisiertes Controlling: von der Buchungsprüfung bis zum Management-Cockpit

**Projekt 1 · Fiktives SaaS-Unternehmen · Daten 2022–2025**
Tom Opgenhoff · Controller / Financial Analyst

Viele Unternehmen im Mittelstand planen und berichten noch in Excel. Dieses Projekt zeigt, wie ein moderner, datengetriebener Controlling-Prozess aussehen kann: Buchungen werden automatisch auf mögliche Fehler geprüft, Budget und Forecast entstehen nachvollziehbar aus Treibern, und die Geschäftsführung bekommt ein Cockpit mit Drill-down und Szenarien.

> **Zum Einstieg:** Am schnellsten verschafft man sich mit dem [Abschlussbericht (PDF)](<Bericht/Abschlussbericht – Automatisiertes Finance Reporting & Forecasting.pdf>) einen Überblick. Der Kurzbericht auf den ersten Seiten fasst alles in wenigen Minuten zusammen.

---

## Der Prozess

![Prozesskette: sechs Notebooks liefern geprüfte Daten an ein Power-BI-Cockpit](<Bilder/prozesskette.png>)

| Schritt | Was passiert | Notebook |
|---|---|---|
| 1 Kontrollsystem | Regeln, Statistik und ML markieren verdächtige Buchungen. Das Accounting prüft und korrigiert. | [1_Kontrollsystem](<Notebooks/1_Kontrollsystem.ipynb>) |
| 2 Vollständigkeitscheck | Findet regelmäßige Rechnungen, die in einem Monat fehlen. | [2_Vollstaendigkeitscheck](<Notebooks/2_Vollstaendigkeitscheck.ipynb>) |
| 3 Actuals Export | Erstellt die saubere Ist-Datenschicht inkl. Bilanz und Cashflow. | [3_Actuals_Export](<Notebooks/3_Actuals_Export.ipynb>) |
| 4 Budget | Treiberbasiertes Budget von der GuV über die Bilanz bis zum Cashflow. | [4_Budget](<Notebooks/4_Budget.ipynb>) |
| 5 Forecast | Rollierender 12-Monats-Forecast mit CRM-Daten, Bandbreite und Frühwarnung. | [5_Forecast](<Notebooks/5_Forecast.ipynb>) |
| 6 Pipeline Check | Prüft alle Exporte, bevor Power BI sie lädt. | [6_Pipeline_Check](<Notebooks/6_Pipeline_Check.ipynb>) |
| 7 Power BI | Management-Cockpit mit 14 Seiten. | [.pbix](<Power BI/Projekt_1_Software.pbix>) · [PDF](<Power BI/Projekt_1_Software_Power_BI.pdf>) |

**Wichtig:** Das System findet nur *mögliche* Fehler. Ob es wirklich ein Fehler ist, entscheidet das Accounting. Korrekturen erfolgen ausschließlich durch Menschen.

---

## Das Management-Cockpit

![Management-Übersicht in Power BI](<Bilder/management_uebersicht.png>)

![Szenario-Analyse in Power BI](<Bilder/szenario_analyse.png>)

---

## Ergebnisse auf einen Blick

- **Kontrollsystem:** Von 97 gemeldeten Belegen waren 83 echte Fehler (Trefferquote 85,6 %).
- **Vollständigkeitscheck:** 5 Befunde für 2025, darunter zwei echte Lücken bei einem Lieferanten.
- **Forecast:** Das Umsatz-Ist lag in 11 von 12 Forecast-Versionen innerhalb der Bandbreite.
- **Datenqualität:** Bilanz und Cashflow gehen in Ist, Budget und allen Forecast-Versionen auf den Cent auf.
- **Umfang:** 6 Notebooks mit rund 2.900 Codezeilen, 14 Power-BI-Seiten, über 100 automatisch erzeugte Dateien.

---

## Inhalt dieses Projekts

```
Projekt_1_Software/
├── Bericht/                              Abschlussbericht als PDF
├── Notebooks/                            6 Python-Notebooks (Google Colab / Jupyter)
├── Power BI/                             Bericht als .pbix und als PDF
├── Daten/
│   ├── Data Inputs/                      Fiktive Rohdaten: Buchungen, Stammdaten, Kennzahlen
│   └── Prüfungs- Vollständigkeitscheck/  Prüfliste, Review-Backlog, Vollständigkeitscheck
└── Bilder/                               Abbildungen für diese Seite
```

**Die drei Transaktionsdatensätze** bilden die Prüfschritte nach:

| Datei | Stand | Verwendet in |
|---|---|---|
| `Transaktionsdatensatz_…_2022-2025-1.xlsx` | Original mit bewusst eingebauten Fehlern in 2025 | 1 Kontrollsystem |
| `Transaktionsdatensatz_…_Clean_2022-2025-1.xlsx` | Nach der Fehlerkorrektur durch das Accounting | 2 Vollständigkeitscheck |
| `Transaktionsdatensatz_…_Vollständig_2022-2025-1.xlsx` | Nach den Abgrenzungen für fehlende Rechnungen | 3 Actuals Export |

Die Notebooks lassen sich direkt hier auf GitHub lesen, inklusive aller Tabellen, Kennzahlen und Grafiken. Die Ergebnisdateien von Ist, Budget und Forecast sind nicht enthalten. Sie entstehen beim Ausführen der Notebooks automatisch.

---

## Selbst ausführen

1. Projekt herunterladen: **Code → Download ZIP** und entpacken.
2. Den Ordner in Google Drive (für Google Colab) oder lokal (für Jupyter) ablegen.
3. In jedem Notebook im ersten Code-Block die Zeile `PROJEKT_ORDNER` an den eigenen Speicherort anpassen.
   In Google Colab zusätzlich die beiden Zeilen zum Verbinden von Google Drive einkommentieren.
4. Notebooks der Reihe nach ausführen: 1 → 2 → 3 → 4 → 5 → 6.
   **Forecast:** Ein Lauf erzeugt eine Forecast-Version für den `stichtag` im Einstellungsblock.
   Für alle 12 Versionen das Notebook 5 nacheinander mit den Stichtagen `2024-11` bis `2025-11` ausführen,
   danach Notebook 6.
5. Power BI: Die .pbix enthält die Daten bereits und lässt sich sofort öffnen. Zum Aktualisieren unter
   *Start → Daten transformieren → Datenquelleneinstellungen* den Ordner `C:\Projekt_1_Software\` anpassen.

**Verwendete Werkzeuge:** Python (pandas, DuckDB/SQL, statsmodels, scikit-learn, matplotlib), Google Colab, Power BI Desktop (Sternschema, DAX).

---

## Hinweise

- **Fiktive Daten:** Unternehmen, Kunden, Lieferanten und alle Zahlen sind frei erfunden. Der Datensatz wurde mit KI (Claude) erzeugt, damit realitätsnahe Daten zur Verfügung stehen, ohne echte Unternehmensdaten zu nutzen. Ähnlichkeiten mit realen Unternehmen sind zufällig.
- **Einsatz von KI:** Teile des Codes und der DAX-Measures sind mit KI-Unterstützung entstanden. Jede Zelle wurde geprüft, nachvollzogen und gegen Kontrollsummen getestet. Die fachlichen Entscheidungen zu Methoden, Annahmen und Zeitpunkten sind meine eigenen. Mehr dazu in Kapitel 11 des Abschlussberichts.

**© 2026 Tom Opgenhoff. Alle Rechte vorbehalten.**
Ansehen ist ausdrücklich erwünscht. Wenn du das Projekt nutzen oder weiterentwickeln möchtest, melde dich bitte vorher kurz bei mir.

**Kontakt:** [LinkedIn](https://www.linkedin.com/in/tom-opgenhoff)
