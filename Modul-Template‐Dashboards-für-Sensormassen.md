# Allgemeine Beschreibung

Dieses Modul besteht aus mehreren Erweiterungen um Dashboards mit Detail-Informationen zu einer Menge von einzelnen aber gleichen Sensoren zu erstellen.
Zum Beispiel existieren eine große Menge an Umweltsensoren. Diese werden über eine Karte übersichtlich dargestellt. Auf der Sidebar in der Karte werden aktuelle Werte jedes einzelnen Sensors bei Auswahl angezeigt. Möchte man zu jedem dieser Sensoren nun ein eigenes Dashboard mit historischen Werten als Liniendiagramme zeigen kann man diese Template-Funktion nutzen.

Aufgerufen werden diese über die Entity ID als URL-Parameter. 

In der Dashboard-Konfiguration werden drei Dinge benötigt:

- Ein Button, welcher von der Karte auf das dynamische Template-Dashboard mit Entity-ID verlinkt
- Ein Dashboard, welches den "Entität URL Param" an die enthaltenen Widgets weitergibt
- Widgets, welche anhand der übergebenen Entity-ID die entsprechenden Daten zeigt.


# Widgets konfigurieren

Hinweis: Nicht alle Widgets sind dafür geeignet und vorbereitet.

Grundsätzlich kann ein Widget für die Templatefunktion wie gewohnt konfiguriert werden. Es müssen nur zwei Optionen beachtet werden.

1. Den Haken bei **"Entität URL Param aktivieren"** setzen. 
<img width="754" src="https://github.com/user-attachments/assets/9062b764-48bf-4810-bf6d-9fa7fb4db56c" />

An dem Vorhandensein des Hakens lässt sich auch erkennen, ob ein Widget dafür geeignet ist.

2. **Alle** Sensoren, für die dieses Dashboard gezeigt werden soll anhaken.
<img width="2021" src="https://github.com/user-attachments/assets/c56d6c54-ace1-4368-8353-ec3220f47a35" />

Dies ist nötig, damit auch alle Daten für alle Sensoren von der Datenplattform geladen werden. Bei der Anzeige wird nur die Daten eines Sensors angezeigt.

# Dashboard anlegen

Ein Dashboard wird auch wie gewohnt angelegt. In den Panels werden die **"Entität URL Param"** Widgets normal hinzugefügt.

Der Typ des Dashbaords muss **"Entität URL Param"** sein.
<img width="1607" src="https://github.com/user-attachments/assets/b819c6ce-024b-43d3-bf8d-cfafdae078af" />

# Button im Sidepanel hinzufügen

Auch eine Vollbild-Karte wird wie gewohnt konfiguriert. 

Um auf das Detail-Dashboard zu verlinken wird zusätzlich ein Button vom Typ **"Jumpoff Entity URL Param"** angelegt.

Wichtig hierbei ist die URL des im letzten Schritt angelegten Dashboards.

<img width="944" src="https://github.com/user-attachments/assets/3c95fff9-615c-4881-b614-0bd83774059c" />





