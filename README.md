# AlpenPeak – ERP-Datenqualität und Reporting

Übungsprojekt mit simulierten ERP-Daten (ca. 40 Stunden): Datenqualitätsprüfung und Reporting mit Power Query, Power Pivot und Excel. Die Aufgabenstellung ist fiktiv.

## Inhalt

- [AlpenPeak_Datenanalyse_Jan_Gombala.xlsx](https://github.com/gombala-jan/alpenpeak-erp-datenqualitaet-reporting/raw/main/AlpenPeak_Datenanalyse_Jan_Gombala.xlsx)
**Excel-Arbeitsmappe mit Power-Query-Abfragen, Datenmodell, PivotTables, Dashboards und Fehlerbericht. Die Datei ist zu groß für die Vorschau auf GitHub und muss zum Ansehen heruntergeladen werden (Klick startet den Download)** 
- [AlpenPeak_Projektdokumentation_Jan_Gombala.pdf](AlpenPeak_Projektdokumentation_Jan_Gombala.pdf) Dokumentation des Vorgehens und der Ergebnisse. 
- [Daten/](Daten/) 11 CSV-Quelldateien (simuliert).

## Ergebnisse (Auswahl)

- Fehlerbericht für import_staging: 455 Fehlermeldungen, 434 betroffene Datensätze
- Ausschussquote 2,64 %, 35,44 % verspätete abgeschlossene Produktionsaufträge
- Auffällige Stillstände: Faltschachtelkleber 2 (Sensorstörungen), Stanze 3 (Materialstau)

## Aktualisieren

CSV-Dateien in einen Ordner legen, den Pfad im Blatt Anleitung (Zelle A3, mit `\` am Ende) eintragen, dann Daten → Alle aktualisieren.

## Einschränkungen

Simulierte Daten; Kapazität nur bei theoretischer 24-h-Produktion; Auftragswert ist kein fakturierter Umsatz.

**Autor: Jan Gombala**
