### Http Server starten

```bash
python3 -m http.server 8000
```

### Dateien/Verzeichnisse beobachten und bei Änderung Python Befehl ausführen
```bash
# "-e" = Dateitypen: "jina2" und "py"
# "--watch" = Verzechnisse "PybibStat" und "template"
# "--execute" = Alles danach ist der auszuführende Befehl
nodemon -e jinja2,py --watch PyBibStat --watch template --exec python3 bla.py --blubb=jo
```

### Python linting and Code Style in VsCode aktivieren:

* Go to `File > Preferences > Settings > Exensions > Python`
* Look at the lots of options on the right side.
* Somewhere between them, find "Edit in settings.json" and click on it.
* Add the following
```
    "python.linting.pycodestyleEnabled": true,
    "python.linting.pylintEnabled": true,
```

## Bash commands

### Datei zu UTF8 konvertieren

```bash
iconv -f ISO-8859-1 -t UTF-8//TRANSLIT inputfile.csv -o outputfile.csv
```

### PDF aus JPG Bildern erstellen

```bash 
# Erst die Bilder verkleinern
mogrify -quality 20 *.jpg

# Dann eine PDF Datei draus machen
img2pdf *.jpg --output combined.pdf

# heic Bilder konvertieren (mit super low jpg quality, ansonsten einfach -quality 20 weglassen)
mogrify -monitor -quality 20 -format jpg *.heic
```

PDF Datei verkleinern
```bash
ps2pdf -dPDFSETTINGS=/ebook input.pdf output.pdf
```
Dateien aus Unterverzeichnissen rekursiv kopieren
```bash
find . -type f -iname "*.mp4" -print -exec cp -t /pfad/zum/zielverzeichnis {} +
```
## Data Viz

* https://vega.github.io/
* https://marimo.io/
* https://plotly.com/
* https://observablehq.com/