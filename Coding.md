Python linting and Code Style in VsCode aktivieren:

* Go to `File > Preferences > Settings > Exensions > Python`
* Look at the lots of options on the right side.
* Somewhere between thoas, find "Edit in settings.json" and click on it.
* Add the following
```
    "python.linting.pycodestyleEnabled": true,
    "python.linting.pylintEnabled": true,
```