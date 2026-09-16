Das Modul ermöglicht das Veröffentlichen von Bau- und Verkehrsprojekten ohne Anbindung an eine Datenplattform.
# Übersicht
## Funktionen
* Lokale Datenhaltung ohne externe Datenplatform
* Kartenpins als Einzelpin oder Linie
* Redaktion der einzelnen Projekte
* Öffentliche und nicht-öffentliche Projekte
* Einfügen von Bildern

<img width="1662" alt="Bau und Verkehr" src="https://github.com/user-attachments/assets/1642edab-4db1-4f0b-b219-1916c328c273" />

# Einrichtung
Das Modul besteht aus zwei Teilen, einem Datenplattformtyp zur Anbindung der lokalen Datenbank und einigen Erweiterungen für das Kartenwidget.

## SQL-Datenplattform anlegen
Damit die Daten für die Bau- und Verkehrsprojekte lokal und ohne Datenplattform gespeichert werden können, ist es nötig, dass Widgets auf die Datenbank des Dashboards zugreifen können. 
Dazu muss die Verbindung zur Dashboard-Datenbank als neue Datenplattform vom Typ "SQL" angelegt werden. Für die Bauprojekte muss der SQL-View "project_view" angegeben werden.

<img width="1918" alt="2026-02-03 13_30_57-Greenshot" src="https://github.com/user-attachments/assets/d35fb87f-39c2-41a3-9e0d-7247597763d6" />

Dadurch wird die Dashboard-Datenbank als Datenplattform im Kartenwidget auswählbar.


## Kartenwidget anlegen und konfigurieren
Das Modul basiert auf dem Kartenwidget und wird ergänzt durch zusätzliche Funktionen.
Dies bedeutet, dass man im ersten Schritt ein Kartenwidget wie gewohnt konfiguriert.

<img width="1918" alt="2026-02-03 13_31_44-Greenshot" src="https://github.com/user-attachments/assets/52c8b0b4-9ed0-40d2-afef-202723f020bc" />

Wichtig ist, dass folgende drei Widgets als Sidebar-Komponenten hinzufügt.

* Komponente: "Information" vom Typ "Projekt"
* Komponente: "Button" vom Typ "Edit Button"
* Komponente: "Button" vom Typ "Delete Button"

<img width="1918" alt="2026-02-03 13_33_09-Greenshot" src="https://github.com/user-attachments/assets/9b8eaf86-0a8e-4180-90c5-ac8ba21c5d21" />

Als Datenplattform muss eine Datenquelle vom Typ SQL mit dem SQL View "project_view" ausgewählt werden. In der Regel werden die Datenplattformen vom Administrator vorab angelegt.

Auszuwählen ist:

* Collections: project_view
* Sources: tables
* Attribute: Alle

<img width="1918" alt="2026-02-03 13_33_57-Greenshot" src="https://github.com/user-attachments/assets/b8e3f8ec-d77a-4749-b90f-8c0e8705f3d6" />

Auf Wunsch kann auch ein Filter auf die Attribute "category" und "status" eingestellt werden.

<img width="1918" alt="2026-02-03 13_35_01-Greenshot" src="https://github.com/user-attachments/assets/1c355c48-ab6d-41b4-888b-e92db71c2479" />

## Fullscreen-Kartendashboard anlegen

Die Projekte-Karte muss in ein Dashboard vom Typ "Projektkarte" eingefügt werden. Dieses kann dann anschließend in das Menü eingefügt werden.

<img width="619" height="737" alt="image" src="https://github.com/user-attachments/assets/7b51cb8e-f87e-45f3-924a-ecabbeb05ccc" />


# Redaktion von Projekten

Für die Redaktion von Projekten auf der Karte benötigt man die Keycloak-Rolle "scs-project-admin". 

Ist man eingeloggt und besitzt diese Rolle sieht man im Dashboard zusätzlich den Button "Pin hinzufügen"

Die Erfassung erfolgt in zwei Schritten.

## Schritt 1: Position oder Strecke erfassen

Die Position kann über die Adresssuche oder die Bestimmung über die Karte erfolgen. Wichtig ist, dass man nachdem man den Pin platziert hat auf "Position übernehmen" klickt.

<img width="828" height="925" alt="image" src="https://github.com/user-attachments/assets/f3b7ae66-36bd-4635-bb84-f8af844b76bc" />

Bei einer Strecke kann man mehrere Punkte bestimmen und muss zum Abschließen auf "Weiter" drücken.

<img width="851" height="564" alt="image" src="https://github.com/user-attachments/assets/e4adca43-0744-45b9-83c3-d5daf46ae766" />


## Schritt 2: Erfassung der Projektdaten und Upload von Bildern

Im zweiten Schritt werden die Projektdaten erfasst. Pflichtfelder sind mit einem * gekennzeichnet.

Bilder welche man anhängen möchte, kann man von der Festplatte auswählen und hochladen. Während des Hochladens werden die Bilder auf eine maximale Auflösung von 2048 Pixeln an der längeren Seite skaliert und in JPEG umgewandelt. 

<img width="930" height="917" alt="image" src="https://github.com/user-attachments/assets/a99597cd-7745-4cca-86cd-4c26f132096e" />


# Hinweis

Zwischen Speichern und Aktualisieren der Karte kann dazu kommen, dass die Karte nicht synchron ist. Dies passiert vor allem, wenn man als Redakteur eingeloggt ist. Auch kann es ein paar Minuten dauern, bis der Pin auf der öffentlichen Karte erscheint.


