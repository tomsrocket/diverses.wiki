# Ubuntu

## Festplattenplatz aufräumen

Der Ubuntu "Disk Usage Analyzer" ist super, aber zeigt standardmäßig nicht den von Docker-images und -containern belegten Speicherplatz an. Daher:  
```bash
# Starte Disk Usage Analyzer als root
sudo baobab
```
## Von Docker belegten Speicherplatz löschen
```bash
# Images aufräumen
sudo docker image list
sudo docker image remove xyz

# Container aufräumen
sudo docker ps -a
sudo docker rm xyz

# Free up disk space in /var/lib/docker/overlay2: 
docker system prune -a # Vorsicht ist geboten - löscht gestoppte Container
# Free up disk space in /var/lib/docker/volumes: 
docker volume rm $(docker volume ls -qf dangling=true) 
```

## "Snap"s löschen
`/var/lib/snapd/` belegt viel Speicherplatz? Sehr gute Anleitung ist hier: https://www.debugpoint.com/clean-up-snap/

Man kann alles mit dem Tool `snap` machen. Liste aller Snaps anzeigen: 
```bash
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

## Tastatur mit englischem Layout nutzen: 
Use the ENG-INTL keyboard. (¨USA International mit Akzenttasten¨)

It gives you the standard QWERTY keyboard along with an ALT-GR key (right ALT key) and the ability to "combine" certain characters. Certain characters are as follows:
```
    ALT-GR = Right ALT key
    APOSTROPHE = SHIFT + links neben Returntaste
    ä (umlaut) = QUOTATION_MARK (SHIFT + APOSTROPHE) + A
        The same pattern applies for ë, ï, ö, ü, and ÿ.
        Type [ QUOTATION_MARK + SPACE ] or [ ALT-GR + QUOTATION_MARK ] to get a normal quotation mark. 
    ß = ALT-GR + S
    «» (quotes) = ALT-GR + [corresponding bracket]
    € = ALT-GR + 5
```

# Rechner neu aufsetzen

supo apt install..
 * terminator - Ersatz für das Standard-Terminal mit coolem Screen Tiling (STRG+O, STRG+E, ALT+Pfeiltasten)
 * powerline - Powerline braucht man für die Bash auf jeden Fall
 * neovim - Texteditor für die Kommandozeile
 * code - VSCode Code Editor, fast eine vollwertige IDE
 * python3, npm - Programmiersprachen

Außerdem installieren 
 * SCM Breeze - Abkürzungen gs, ga, gco um schneller mit Git auf der Kommandozeile zu arbeiten