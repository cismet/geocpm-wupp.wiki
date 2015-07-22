Der OAB_FolderGeoCPMImportTransformer kann GeoCPM Projekte aus Ordnern erstellen. Er setzt eine bestimmte GeoCPM Import Projekt Struktur voraus

![GeoCPM Ordner Struktur v1]( https://raw.githubusercontent.com/wiki/cismet/geocpm-wupp/geocpm-folder-structure-v1.png)

Das Wurzel-Verzeichnis enthält den kompletten Inhalt des GeoCPM Projekts. Es muss eine ``projekt.info`` Datei mit Meta-Informationen enthalten. Jeder Ordner im Wurzel-Verzeichnis gilt als zu bearbeitender Zustand oder Maßnahme (mit Ausnahme des ``import_out`` Ordners, der zur Ausgabe genutzt wird). Jeder Zustand oder Maßnahme Ordner muss eine ``zm.info`` Datei mit Meta-Informationen enthalten. Jeder Ordner innerhalb eines Zustand oder Maßnahme Ordners gilt als zu bearbeitender Berechnungs-Ordner. Jeder Berechnungs-Ordner muss eine ``berechnung.info`` Datei mit Meta-Informationen enthalten. Es wird erwartet, dass ein Berechnungs-Ordner ausserdem die Dateien ``GeoCPM.ein`` und ``GeoCPMSubInfo.aus`` sowie genau einen Ordner mit den Dateien ``GeoCPMInfo.aus``, ``GeoCPMMax.aus`` und ``ResultsElements.aus`` enthält.

## projekt.info
- geocpm.projekt.gep.name=\<Name des Gewässereinzugsgebiets\> ``erforderlich``
- geocpm.projekt.name=\<Projekt Name\> ``erforderlich``
- geocpm.projekt.beschreibung=\<Projekt Beschreibung\> ``optional``
- geocpm.projekt.wms.baseurl=\<WMS Basis URL\> ``optional``
- geocpm.projekt.auftragnehmer=\<Auftragnehmer\> ``optional``

## zm.info
- geocpm.projekt.zm.name=\<Zustand/Maßnahme Name\> ``erforderlich``
- geocpm.projekt.zm.typ=\<Zustand/Maßnahme Typ\> ``erforderlich, einer Wert aus (Ist, Prognose, Sanierung)``
- geocpm.projekt.zm.beschreibung=\<Zustand/Maßnahme Beschreibung\> ``optional``

## berechnung.info
- geocpm.projekt.zm.berechnung.zr.startzeit=\<Startzeit des Zeitreihen-Visualisierungs-Intervalls in Minuten\> ``erforderlich``
- geocpm.projekt.zm.berechnung.zr.endzeit=\<Endzeit des Zeitreihen-Visualisierungs-Intervalls in Minuten\> ``erforderlich``
- geocpm.projekt.zm.berechnung.zr.anzahlSchritte=\<Anzahl der Schritte der Visualiserungs-Zeitreihe, mindestens 2\> ``erforderlich``