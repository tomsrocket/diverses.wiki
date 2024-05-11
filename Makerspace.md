# Warpzone - Tshirt bedrucken

**Motiv mit dem Cutter ausschneiden** 
- Motiv vorbereiten: Man muss kein zusammenhängendes Motiv haben, da alles auf so einer durchsichtigen Klebefolie ist, von der man die "freien" Flächen abknibbeln kann. Mit Inkscape als SVG speichern, in dem nur die das Motiv drin ist.
- Software Inkcut installieren: https://www.codelv.com/projects/inkcut/docs/installing
- Einstellungen oben im Menü: 
  - Settings -> Job "Default Units" auf "mm" 
  - General -> Driver: "Inkcut Generic Driver", ("Custom" anhaken, "Width" eintragen, braucht man anscheinend nicht, Standardeinstellung Width 76cm passt)
  - Device -> Orientation "Swap X/Y" aktivieren
  - Motiv laden: SVG Datei, die ausschließlich das zu druckende Motiv enthält.
  - Sobald der Plotter per USB angeschlossen ist, auf Reiter "Connection":
     - Type: "Serial Port", Port: "ttyUSB0"
     - Flow control: "RTS/CTS" und "DSR/DTR" aktivieren
     - Auf Reiter "Protocol:" "Language: HPGL" (voreingestellt)
  - Vor dem Druck: Graphic Size -> die gewünschte Breite einstellen
- Man muss am Drucker die Folie einlegen und noch Dinge an den Knöpfen drücken, da weiß niemand so richtig wie das geht.. Auf jeden Fall die Stärke auf 18 stellen, dann bekommt man es nachher gut abgeknibbelt.
- In Inkcut auf: Device -> "Send to Device" klicken, damit der Druck startet!
- Dann wird das Motiv vom Plotter ausgeschnitten. Wenn fertig, Die Folie möglichst sparsam rund um das Motiv rechtecking (oder wie auch immer) ausschneiden. 
- Ruhigen Ort suchen und alles was man nicht auf dem Stoff haben möchte, von der Folie abknibbeln.

**Stoff bedrucken**
- Bedienung des Thermo-Dings:
  - Das Thermo-Teil anschalten und auf 160°C einstellen. 
  - Stoff reinlegen. Sollte komplett glatt aufliegen.  
  - Zeit einstellen. 100-120 Sekunden, dann hält das am besten. 
  - Wenn die Temperatur erreicht ist, dann den Hebel runterdrücken. Richtig feste, bis der einrastet. Warten. Wenn die Zeit um ist, piept es. Wieder hochklappen, ausschalten, TShirt entnehmen. Folie vorsichtig abziehen. Fertig!

Wenn ein Fehler kommt, dann liegt's vielleicht daran, dass das Device nicht beschreibbar ist. Dann am besten das mal ausprobieren: `sudo chmod 777 /dev/ttyUSB0`
 