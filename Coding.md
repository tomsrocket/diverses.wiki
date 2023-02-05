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
* Somewhere between thoas, find "Edit in settings.json" and click on it.
* Add the following
```
    "python.linting.pycodestyleEnabled": true,
    "python.linting.pylintEnabled": true,
```