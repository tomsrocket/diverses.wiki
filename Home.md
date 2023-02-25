# Ubuntu

## Festplattenplatz aufräumen

`/var/lib/snapd/` belegt viel Speicherplatz? Sehr gute Anleitung ist hier: https://www.debugpoint.com/clean-up-snap/

Man kann alles mit dem Tool `snap` machen. Liste aller Snaps anzeigen: 
```
snap list --all
```

Folgendes Skript räumt auf: 
```bash 
#!/bin/bash
 #Removes old revisions of snaps
 #CLOSE ALL SNAPS BEFORE RUNNING THIS
 set -eu
 LANG=en_US.UTF-8 snap list --all | awk '/disabled/{print $1, $3}' |
     while read snapname revision; do
         snap remove "$snapname" --revision="$revision"
     done
```

Save the above script as .sh in a directory (for example clean_snap.sh), give it executable permission and run.
```bash
chmod +x clean_snap.sh
sudo ./clean_snap.sh 
```

# Hardware

## Royal Kludge RK68 Keyboard Shortcuts
* Toggle "FN Lock" => Right Shift, FN, left Strg

