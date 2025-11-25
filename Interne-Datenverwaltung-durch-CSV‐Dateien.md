Wenn keine Datenplattform zur Verfügung steht, ist es möglich eine interne Datenquelle anzulegen, welche durch CSV Dateien mit Daten versorgt werden kann.

# Anwenderdokumentation
## Admin-Seite aufrufen
Als Administrator anmelden (Menü oben rechts)

<img width="281" height="99" alt="Login" src="https://github.com/user-attachments/assets/b11cafba-14ac-4d95-9341-751868cd463f" />

Zur Admin-Seite wechseln (Menü oben rechts)

<img width="358" height="72" alt="02 Adminseite" src="https://github.com/user-attachments/assets/d684bfe3-e3be-4748-ae64-392601eb67fe" />


## Interne Datenquelle für Mandaten registrieren 

Seite der Datenanbindungen aufrufen 

<img width="258" height="537" alt="03 Datenanbindung" src="https://github.com/user-attachments/assets/d8f366a4-b91d-4f03-9f4f-aa148ee646a0" />


Neue Datenplattform anlegen über „Neu erstellen“ (oben rechts) 

<img width="698" height="236" alt="04 Datenplattform" src="https://github.com/user-attachments/assets/f7058b2f-7645-4d0c-bad3-a0a1006b4add" />


Name der Datenplattform vergeben und als „Type“ **Intern** auswählen 

<img width="698" height="129" alt="05 Datenplatform 2" src="https://github.com/user-attachments/assets/a7ed577b-4600-4931-bc90-c621c72a335a" />


Zugehörige Gruppen („Collections“) angeben, CSV-Datei können Gruppen zugeordnet werden, um innerhalb einer Datenquelle verschieden Gruppen zu unterscheiden. Mehrere Collections können per Komma separiert werden. 

<img width="698" height="102" alt="06 Datenplattform 3" src="https://github.com/user-attachments/assets/fb1cdf98-574f-497a-84e0-3b95c9daaeb1" />


## CSV-Datei hochladen 

Zur „Internen Datenverwaltung“ wechseln (Menüleiste links) 

<img width="251" height="573" alt="07 CSV hochladen 1" src="https://github.com/user-attachments/assets/4adf0467-8501-4a51-ace9-35230e8062b5" />

Hier wird einer Liste aller bereits in System für diesen Mandaten abliegenden CSV-Dateien angezeigt 

Neue CSV hochladen über „Neu erstellen“ (oben rechts) 

<img width="605" height="132" alt="08 CSV hochladen 2" src="https://github.com/user-attachments/assets/28e680a3-55cf-4542-891e-08534c23da8d" />


Auf „Datei auswählen“ klicken um eine CSV Datei vom Computer auszuwählen 

<img width="605" height="167" alt="09 CSV hochladen 3" src="https://github.com/user-attachments/assets/21d45ce2-ef06-4c61-925b-f034b880da34" />


Gruppen-Name unter „Collection“ angeben, die Collection dient zur Vorfilterung bei Auswahl der Daten-Quelle in einem Widget 

<img width="605" height="141" alt="10 CSV hochladen 4" src="https://github.com/user-attachments/assets/21789157-c5ae-4838-9e0c-fa6a3f907777" />


Index Daten-Spalte, Anzahl Zeit-Reihen und Index Daten-Zeile festlegen wie im CSV-Konzept beschrieben 

<img width="605" height="164" alt="11 CSV hochladen 5" src="https://github.com/user-attachments/assets/fb85a4f2-4f10-4845-aff8-c0cca6245c89" />


„Speichern“ drücken um die Datei endgültig hochzuladen 


Die neue hochgeladene Datei erscheint in der Liste der „Internen Datenverwaltung“ 

<img width="605" height="187" alt="13 CSv hochladen 6" src="https://github.com/user-attachments/assets/fb78a205-ea88-4c7f-880c-ed958d0935de" />


Hier kann die Datei auch wieder gelöscht werden 

<img width="605" height="181" alt="14 CSv hochladen 6" src="https://github.com/user-attachments/assets/fbb94625-3415-43b8-a760-091a9f6aa4d7" />


Mit einem Klick auf die Zeile navigiert die App wieder in den Bearbeitungsmodus und die CSV Datei kann aktualisiert werden 

Zunächst alte Datei entfernen 

<img width="605" height="160" alt="15 CSv hochladen" src="https://github.com/user-attachments/assets/08430dde-43c2-4b77-bceb-2d3d1d40e4d8" />


Neue CSV Datei auswählen wieder über „Datei auswählen“ und „Speichern“ drücken um eine Aktualisierung durchzuführen 

<img width="605" height="185" alt="16 CSv hochladen" src="https://github.com/user-attachments/assets/c906dc54-08d9-4f86-8cc7-fcc1bf1a674a" />


## CSV-Daten in einem Widget nutzen 

Neues Widget anlegen

<img width="698" height="212" alt="16 Widget" src="https://github.com/user-attachments/assets/42f7f507-4f54-49ad-a3da-1127f73319ca" />


Widget „Allgemeine Information“ ausfüllen 

<img width="698" height="224" alt="17 Widget" src="https://github.com/user-attachments/assets/d47afca4-ade7-415d-8a6b-783e951bce0b" />


Widget „Tab Konfiguration“ ausfüllen 

<img width="698" height="284" alt="18 Widget" src="https://github.com/user-attachments/assets/e62199ef-acb6-49bb-b82f-9f69e8e884e1" />

Widget „Query Konfiguration“ ausfüllen: 

Zuvor definierte interne Datenanbindung als Datenquelle auswählen 

<img width="698" height="138" alt="19 Widget" src="https://github.com/user-attachments/assets/0901d288-fbc9-4be4-824f-5cb8d50c670b" />


Zuvor hinterlegte Collection auswählen 

<img width="698" height="103" alt="20 Widget" src="https://github.com/user-attachments/assets/c9c9937c-fb83-4b10-bc45-047fa1106320" />


Zuvor hochgeladene CSV-Datei als „Sources“ auswählen 

<img width="698" height="109" alt="21 Widget" src="https://github.com/user-attachments/assets/10d43321-fab0-4e5a-8d2b-23f0e4fb87db" />


In dem Auswahlfeld „Datenreihen“ alle gewünschten Datenreihen aus der CSV-Datei auswählen (Zeilen aus der CSV) 

<img width="698" height="263" alt="22 Widget" src="https://github.com/user-attachments/assets/061d8371-68e9-4d2c-8dec-a064329d1993" />


In dem Auswahlfeld „Attribute“ die gewünschten Attribute aus der CSV-Datei auswählen (Spalten aus der CSV), zur Anzeige der Labels aus der CSV hier das Attribut **„name“** mit auswählen 

<img width="698" height="259" alt="23 Widget" src="https://github.com/user-attachments/assets/a2dba969-2146-4b38-8c2a-08ce40804caa" />


Passenden Zeitbereich auswählen 

<img width="698" height="188" alt="24 Widget" src="https://github.com/user-attachments/assets/7841b56d-80da-490c-858a-e3282ea9acf2" />


## Widget platzieren und anzeigen 

Gewünschte Dashboard-Seite auswählen und zuvor erstelltes Widget platzieren und speichern 

<img width="698" height="425" alt="25 Widget" src="https://github.com/user-attachments/assets/7fccfd8e-f751-4c72-92c4-48a3423fc10b" />


Dashboardseite im Anzeigemodus aufrufen: 

<img width="698" height="254" alt="26 Widget" src="https://github.com/user-attachments/assets/ed4fc570-466a-4dcb-baad-52c11a3098b1" />

 
 
 
 