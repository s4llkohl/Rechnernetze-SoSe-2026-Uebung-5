## Aufgabe 1: SSH Setup

Ich habe mich mit folgendem Befehl auf dem Server angemeldet.

## Aufgabe 2: SSH Login mit Schlüsselpaar

Ich habe lokal ein SSH-Schlüsselpaar erstellt:

```bash
ssh-keygen -t ed25519 -f ./rn_uebung5_key -C "rechnernetze-uebung5"
```

Danach habe ich den öffentlichen Schlüssel auf den Server kopiert:

```bash
ssh-copy-id -i ./rn_uebung5_key.pub s4likoeb@2026s.ag-syssoft.org
```

Anschließend habe ich den Login mit dem privaten Schlüssel getestet:

```bash
ssh -i ./rn_uebung5_key s4likoeb@2026s.ag-syssoft.org
```

Nach der Einrichtung musste ich beim Login kein Server-Passwort mehr eingeben.
Stattdessen wird geprüft, ob mein privater Schlüssel zum öffentlichen Schlüssel auf dem Server passt. 
Das ist sicherer, weil der private Schlüssel lokal bleibt und nicht übertragen wird.

## Aufgabe 3: SSH Basics und Nutzerberechtigungen

### a)

```bash
mkdir ~/1 ~/2
```

### b)

```bash
scp -i ./rn_uebung5_key kleineDatei.txt s4likoeb@2026s.ag-syssoft.org:~/1/
```

### c)

```bash
cd ~/2
nano script.sh
chmod 777 script.sh
./script.sh
```

Inhalt von `script.sh`:

```bash
#!/bin/bash
echo "einzelne Zeichenkette"
```

### d)

```bash
chmod 751 script.sh
ls -l script.sh
```

Ausgabe:

```text
-rwxr-x--x 1 s4likoeb s4likoeb 41 Jun 24 11:23 script.sh
```

`rwx` gilt für den Besitzer, `r-x` für die Gruppe und `--x` für andere Nutzer.
Dabei steht `r` für read/lesen, `w` für write/schreiben und `x` für execute/ausführen.

## Aufgabe 4: Dateidownload per SSH

Ich habe die Fachprüfungsordnung direkt auf dem Server mit `wget` heruntergeladen und im Home-Verzeichnis als `FPO2020.pdf` gespeichert:

```bash
cd ~
wget -O FPO2020.pdf https://www.uni-trier.de/fileadmin/fb4/INF/BA_MA/FPO_BSc_1F-HF-NF_Informatik_2020-07-27.pdf
file FPO2020.pdf
```

Mit `file FPO2020.pdf` habe ich überprüft, dass es sich um ein PDF-Dokument handelt.

## Aufgabe 5: SSH Portweiterleitung

Ich habe lokal eine SSH-Verbindung mit lokaler Portweiterleitung gestartet:

```bash
ssh -i ./rn_uebung5_key -L 8080:localhost:3000 s4likoeb@2026s.ag-syssoft.org
```

Danach war der Webserver im Browser unter `http://localhost:8080` erreichbar.

Die Option `-L 8080:localhost:3000` bedeutet, dass mein lokaler Port `8080` über den SSH-Tunnel auf `localhost:3000` aus Sicht des Servers weitergeleitet wird. 
Der Datenfluss ist also: Browser → `localhost:8080` → SSH-Tunnel → Server → `localhost:3000` → zurück zum Browser.
