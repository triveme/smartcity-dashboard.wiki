Unter der Kategorie Karte können folgende Typen verwendet werden:
* Pin
* Pin (verknüpft)
* Komibierte Karte
* GeoJSON
* GeoJSON
* Eigene Karte


- Komponente **„Karte"** auswählen.
- Karten Typ: **"Kombinierte Karte"**: 
  - Diese Komponente fügt zwei Karten (Sensorgruppen) in einer Karte zusammen. Die erstellten Seitenbannereinstellungen der Ursprungskarte werden übernommen. Die kominierte Karte filtert nach den Ursprungskarten, somit Sensorgruppen. 
- Karten Typ **„Pin“** hinzufügen:
  Die Karte benötigt in jedem Konfigurationsgrad eine Query Konfiguration.
- Mit dem Setzen des entsprechenden Hakens können Popups (Seitenbanner), Scrollfunktionen, Zoomfunktionen, Filter und Legende auf der Karte aktiviert werden.
  * Setzen des dynamisch einfahrenden Seitenbanners
    * Für diese Teilkonfiguration muss eine Query Konfiguration vorgeschaltet durchgeführt werden. Erst dann können die richtigen dynamischen Attribute 
    * für die Komponenten auf dem Seitenbanner gesetzt werden. 
    * Auswahl der Komponente, die auf dem Seitenbanner angezeigt wird. Jede Komponente wird in reduzierter Form angelegt. Es gibt eine reduzierte Auswahl an Komponenten. In Version 1.0.4: 
      * Informationen (Text und Text mit Icon)
      * Diagramm (180°-Chart, Stageable Chart, reduziertes Liniendiagramm und reduziertes Balkendiagramm)
      * Wert mit dynamischen Interpretationselementen
      * Bild (als Sensorattribut und URL)
      * Buttons (Jumpoff URL und Jumpoff Sensor Attribute)
    * Über das „Plus“ werden Komponenten erweitert und über das „Minus“ wieder entfernt. 
    * Über das „Pfeil“ kann die Reihenfolge der Komponenten innerhalb des Seitenbanners verschoben werden.
  * Setzen eines Filters
    * Für diese Teilkonfiguration muss eine Query Konfiguration vorgeschaltet durchgeführt werden. Erst dann können die richtigen dynamischen Attribute für den Filter gesetzt werden. 
  * Setzen einer Legende
    * Auf der Legende erscheinen die Pins. Idealerweise haben die Pins auf der Karte und die Pins in der Legende die gleiche Farbe (HEX & RGB) und das gleiche Icon. Beides kann im Dashboard individualisiert werden.
    * Möglichkeit der Aktivierung eines Filters über das Setzen des entsprechenden Hakens. Der Filter zieht sich seine 
    * Über das „Plus“ werden Elemente der Legende erweitert und über das „Minus“ wieder entfernt. 
    * In der Legende kann ein Haftungsausschluss hinterlegt werden
- Anzeigemodi für Pins
Es ist möglich auszuwählen „Nur Pin“, „Nur geometrische Form“, „Kombinierter Pin und geometrische Form“
  * Der Pin gibt die Position klar wieder und die geometrische Form erzeugt die schwellenwertabhängig eingefärbten Raster der Heat Map.
  * Als geometrische Form können ausgewählt werden: Quadrat, Rechteck, Kreis, Hexagon
  * Die Größe der geometrischen Form wird über „Formgröße“ eingestellt
  * Die Formfarbe kann auf einen Farbton eingefärbt werden, um Bereich zu markieren.  
  * Für die Pins werden unter „Marker Optionen“ die Grundfarbe und die aktive Farbe ausgewählt. Anschließend wird ein Icon ausgewählt und mit einer Farbe (HEX & RGB) versehen. 
- Kartenstyles
  * Standardmäßig wird die Leaflet Ansicht von Open Street Map eingesetzt
  * Es besteht die Option WMS Layer URL und die das direkte WMS Layer über die Datenplattform einzubinden
- Zoomoptionen
Für die Kartenansicht definiert werden
  * Maximaler Zoom
  * Minimaler Zoom
  * Standard Zoom
  * Latitude
  * Longitude
- Im Anschluss speichern

![image](https://github.com/user-attachments/assets/ad3ff4cc-222d-4a39-9425-558231bdaa46)

![image](https://github.com/user-attachments/assets/7681b50c-2d74-4aa6-9704-fb3b50181a23)
