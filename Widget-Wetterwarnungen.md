Mit dem Widget **Wetterwarnungen** können amtliche Wetterwarnungen für einen definierten Standort direkt auf dem Dashboard angezeigt werden. Nutzer erhalten dadurch aktuelle Informationen zu Unwettern, Sturm, Gewitter, Starkregen oder weiteren Wetterereignissen.
Das Wetterwarnungen-Widget zeigt verfügbare Warnmeldungen übersichtlich an. Je nach Warnlage können folgende Informationen dargestellt werden:
* Art der Wetterwarnung
* Warnstufe
* Gültigkeitszeitraum
* Beschreibung der Wetterlage
* Verhaltensempfehlungen oder weiterführende Informationen

Sind aktuell keine Wetterwarnungen vorhanden, wird dies entsprechend im Widget angezeigt.

Um Wetterwarnungen auf einem Dashboard darzustellen, sind folgende Schritte erforderlich:
1.	Datenplattform ist eingerichtet für den Abruf der Wetterwarnungsdaten.
2.	Wetterwarnungen-Widget erstellen und konfigurieren.
3.	Optional die Farbgestaltung an das Corporate Design anpassen.
4.	Das Widget anschließend auf einem Panel einbinden.

Erst nach Abschluss dieser Schritte werden die aktuellen Wetterwarnungen auf dem Dashboard angezeigt.

**Voraussetzungen für die Nutzung**
Für die Anzeige von Wetterwarnungen müssen die entsprechenden Wetterdaten in einer NGSI-fähigen Datenplattform bereitgestellt werden. Die Daten werden dabei in der Regel durch den Deutschen Wetterdienst (DWD) zur Verfügung gestellt und müssen in die angebundene Datenplattform integriert sein.
Das Widget kann nur verwendet werden, wenn eine Datenplattform vorhanden ist, die die Wetterwarnungsdaten des Deutschen Wetterdienstes bereitstellt. Sollte die Datenquelle noch nicht verfügbar sein oder Fragen zur Einrichtung bestehen, wenden Sie sich bitte an Ihren Datenplattformanbieter oder Systemadministrator.

## So erstellen Sie ein Wetterwarnung-Widget
**Vorgehensweise**

**1. Neues Widget erstellen**
* Wechseln Sie in den Bereich Widgets.
* Klicken Sie auf Neues Widget erstellen.

**2. Widget Wizard ausfüllen**

Erfassen Sie im Wizard die allgemeinen Informationen für das Widget:
* Name
* Beschreibung
* Subheadline
* Höhe und Breite
* Sichtbarkeit
* Icon

**3. Komponente auswählen**
* Wechseln Sie zur Widget-Konfiguration.
* Wählen Sie als Komponente Wetterwarnungen aus.

**4. Konfiguration**
* Datenplattform auswählen
* Aktualisierungs-Intervall (in Sekunden) einstellen
* Wert Rundung aktivieren (falls gewünscht)
* > Rundungsmodus auswählen
* > Schritt
* Meldung von Schwellenwertüberschreitungen aktivieren (falls gewünscht
* > Meldungsname
* > Auslösender Sensorwert
* > Trigger auswählen
* > Empfangende E-Mail-Adressen eintragen
* > E-Mail-Text 
* Klicken Sie auf Speichern.

**5. Widget auf einer Dashboardseite einbinden**

Damit das Widget sichtbar wird, muss es einer Dashboardseite zugeordnet werden:
* Wechseln Sie in den Bereich Dashboardseiten.
* Öffnen Sie die gewünschte Dashboardseite.
* Fügen Sie bei Bedarf ein neues Panel hinzu.
* Wählen Sie im Panel die Option Widget hinzufügen.
* Wählen Sie das zuvor erstellte Wetterwarnung-Widget aus und speichern Sie die Änderungen.

![image](https://github.com/user-attachments/assets/0bd77225-7b4a-4db3-910d-ecce0ced0d84)

## Anzeigeeinstellungen
Die optische Anpassung erfolgt nicht im Widget selbst, sondern global über die Farbgestaltung:

Adminbereich → Farbgestaltung → Component → Komponente Wetterwarnungen

**Folgende Elemente können individuell angepasst werden:**
* Hintergrundfarbe
* Überschriftfarbe
* Anweisungstext-Farbe
* Beschreibungstext-Farbe
* Datumstext-Farbe
* Button-Hintergrundfarbe
* Button-Iconfarbe

Damit lässt sich das Wetterwarnungs-Widget an das jeweilige Corporate Design anpassen, ohne dass die eigentlichen Warnungsdaten verändert werden.



![image](https://github.com/user-attachments/assets/0bd77225-7b4a-4db3-910d-ecce0ced0d84)