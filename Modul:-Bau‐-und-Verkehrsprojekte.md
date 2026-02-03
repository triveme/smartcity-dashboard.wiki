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
<img width="1918" alt="2026-02-03 13_33_09-Greenshot" src="https://github.com/user-attachments/assets/9b8eaf86-0a8e-4180-90c5-ac8ba21c5d21" />
<img width="1918" alt="2026-02-03 13_33_57-Greenshot" src="https://github.com/user-attachments/assets/b8e3f8ec-d77a-4749-b90f-8c0e8705f3d6" />
<img width="1918" alt="2026-02-03 13_35_01-Greenshot" src="https://github.com/user-attachments/assets/1c355c48-ab6d-41b4-888b-e92db71c2479" />

## Fullscreen-Kartendashboard anlegen

# Redaktion von Projekten