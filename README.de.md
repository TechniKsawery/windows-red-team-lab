# 🔴 Red Team Labs — Offensive-Security-Übungen auf eigener Hardware

🇩🇪 Deutsch · 🇬🇧 [English](README.md) · 🇵🇱 [Polski](README.pl.md)

> **Hinweis:** Alle Übungen wurden ausschließlich auf eigener Hardware zu Bildungszwecken und zum Aufbau des Portfolios durchgeführt. Keine Handlung richtete sich gegen fremde Systeme.

## Über dieses Projekt

Eine Sammlung praktischer Übungen zur offensiven Sicherheit (Red Team), eigenständig als praktische Ergänzung zum theoretischen Lernen durchgeführt. Ziel war es, reale Angriffs- und Verteidigungstechniken zu verstehen — nicht nur aus Büchern, sondern durch eigene Erfahrung.

---

## Lab 01 — Datenwiederherstellung und Analyse der Windows-Authentifizierung

### Umgebung

| Komponente | Beschreibung |
|---|---|
| Angriffssystem | Kali Linux Live USB (keine Installation, läuft vollständig im RAM) |
| Ziel 1 | Windows-7-Laptop — Übung zur Datenwiederherstellung |
| Ziel 2 | Windows-11-Laptop, Intel Core i5, NVMe, TPM 2.0 — Sicherheitsanalyse |

---

### Phase 1: Wiederherstellung gelöschter Dateien (File Carving)

**Ziel:** Feststellen, ob gelöschte Videodateien von einem NTFS-Laufwerk ohne OS-Zugriff wiederhergestellt werden können.

**Warum Kali Live USB?** Das Booten von einem externen Datenträger erlaubt die Arbeit mit dem Ziellaufwerk, ohne dessen Inhalt zu verändern. Das OS läuft vollständig im RAM — auf der Zielhardware bleibt keine Spur.

```bash
# Verfügbare Laufwerke und Partitionen identifizieren
sudo fdisk -l
# Ausgabe: /dev/sda1 — NTFS-Partition (Windows)

# Schreibgeschützt einhängen — entscheidend, um Zieldaten nicht zu verändern
sudo mkdir /mnt/win
sudo mount -o ro /dev/sda1 /mnt/win
# Das Flag -o ro (read-only) verhindert versehentliche Schreibvorgänge auf dem Ziellaufwerk
```

**PhotoRec** ist ein Werkzeug zur Dateiwiederherstellung, das auf Signaturebene arbeitet (File Carving). Statt die Partitionstabelle zu lesen (die nach dem Löschen einer Datei bereinigt ist), scannt es rohe Sektoren nach bekannten Dateiformat-Headern (JPEG, MOV, MP4 usw.).

```bash
sudo photorec /dev/sda
# TUI-Oberfläche: Partition wählen → Dateisystemtyp → Ausgabeverzeichnis
```

**Ergebnisse und Schlussfolgerungen:**
- Hunderte Dateifragmente wiederhergestellt — Beleg dafür, dass „gelöschte" Daten physisch weiterhin existieren
- Größte Datei: ~743 MB (.mov) — wegen beschädigtem Header nicht abspielbar
- **Zentrale Lehre:** Das bloße Löschen einer Datei entfernt die Daten nicht — es markiert Sektoren nur als zum Überschreiben verfügbar. Erst mehrfaches Überschreiben (z. B. `shred`) zerstört Daten wirksam.

---

### Phase 2: Analyse des Authentifizierungsmechanismus — Extraktion von NTLM-Hashes

**Ziel:** Verstehen, wie Windows Passwörter speichert und ob eine Offline-Wiederherstellung möglich ist.

**Technischer Hintergrund:** Windows speichert Passwort-Hashes in der SAM-Datei (Security Account Manager). Diese Datei wird vom laufenden Betriebssystem gesperrt — ist aber von einem externen OS aus zugänglich.

```bash
# Datenträger mit SAM- und SYSTEM-Dateikopien identifizieren
sudo fdisk -l
# /dev/sdc1 — FAT32, 7.5GB (Arbeits-USB-Stick)

sudo mkdir /mnt/pendrive
sudo mount /dev/sdc1 /mnt/pendrive

# In Arbeitsverzeichnis kopieren
mkdir ~/hashes_analysis
cp /mnt/pendrive/backup/SAM ~/hashes_analysis/
cp /mnt/pendrive/backup/SYSTEM ~/hashes_analysis/
# Hinweis: SAM allein genügt nicht — der Schlüssel liegt in der SYSTEM-Datei
```

**Warum wird die SYSTEM-Datei benötigt?** Die SAM-Datei ist mit einem Schlüssel verschlüsselt, der im SYSTEM-Registry-Hive gespeichert ist. Ohne ihn kann samdump2 die Hashes nicht entschlüsseln.

```bash
cd ~/hashes_analysis
samdump2 SYSTEM SAM > hashes.txt
cat hashes.txt
```

**Extraktions-Ausgabe:**
```
*disabled* Administrator:500:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
*disabled* Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
target_user:1001:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
```

**Hash-Analyse — John the Ripper:**

```bash
# Versuch, die Hashes per Wörterbuch und Brute Force zu knacken
john --format=NT hashes.txt

# Ergebnisse anzeigen
john --show --format=NT hashes.txt
# Ergebnis: 3 password hashes cracked, 0 left
```

**Zentrale Erkenntnis:** Der Hash `31d6cfe0d16ae931b73c59d7e0c089c0` ist der **bekannte NTLM-Hash eines leeren Passworts**. John the Ripper „knackte" ihn sofort, weil es ein weithin bekannter Wert ist — das Konto hat schlicht kein lokales Passwort gesetzt.

---

### Phase 3: Das Konto nutzt Windows Hello — Warum eine PIN sicherer ist, als man denkt

Das war die interessanteste Entdeckung der gesamten Übung.

**Das Rätsel:** Das Konto hat einen leeren NTLM-Hash, dennoch funktionierte die Windows-Anmeldung nur per PIN und Fingerabdruck. Wie?

**Antwort:** Windows Hello verlagert die Authentifizierung von der Software- in die Hardware-Welt:

| Methode | Speicherort | Offline-Angriff möglich? |
|---|---|---|
| Lokales Passwort | SAM (Datei auf der Platte) | ✅ Ja |
| Windows Hello PIN | TPM 2.0 (Hardware-Chip) | ❌ Nein |
| Fingerabdruck | TPM 2.0 (Hardware-Chip) | ❌ Nein |

**TPM (Trusted Platform Module)** ist ein dedizierter Krypto-Chip auf dem Mainboard. Die PIN wird verschlüsselt im TPM gespeichert — sie liegt nicht auf der Platte und kann nicht per Software extrahiert werden. Die PIN-Prüfung erfolgt in Hardware, mit einem eingebauten Fehlversuchszähler.

---

### Phase 4: BitLocker- und TPM-Reconnaissance

**Ziel:** Prüfen, ob das Laufwerk verschlüsselt ist (BitLocker), ohne sich an Windows anzumelden.

**Aus BIOS/UEFI ausgelesene TPM-Konfiguration:**
```
TPM Specification Version: 2.0
TPM Device: Available
TPM State: Enabled
```

**BitLocker-Test — Versuch, die Partition einzuhängen:**
```bash
sudo mount /dev/nvme0n1p3 /mnt/win
# Ergebnis: mount: unknown filesystem type 'BitLocker'
```

Dieser Fehler bestätigt, dass BitLocker aktiv ist. Linux kann eine verschlüsselte Partition ohne den Schlüssel nicht lesen.

**Sicherheitsprofil des Systems:**

| Sicherheitsmerkmal | Status | Bedeutung |
|---|---|---|
| TPM 2.0 | ✅ Aktiv | BitLocker-Schlüssel und PIN hardwaregeschützt |
| Secure Boot | ✅ Aktiv | Schutz vor Bootloader-Manipulation |
| BitLocker | ✅ Aktiv | Vollständige Festplattenverschlüsselung |
| BIOS-Passwort | ❌ Fehlt | Angriffsvektor — Boot-Reihenfolge änderbar |
| Lokales Windows-Passwort | ❌ Fehlt | Durch Windows Hello/TPM ersetzt |

---

## Fazit und Schlussfolgerungen

### Was erreicht wurde
- ✅ Praktische Dateiwiederherstellung mittels File Carving
- ✅ Offline-Extraktion und -Analyse von NTLM-Hashes
- ✅ Verständnis der Windows-Hello-Architektur und der Rolle des TPM
- ✅ Überprüfung der BitLocker-Aktivität ohne Systemzugriff
- ✅ Vollständige Reconnaissance der BIOS-/TPM-Konfiguration

### Wichtigste Lehren

1. **Leerer NTLM-Hash ≠ schwache Sicherheit** — Windows Hello verlagert die Authentifizierung ins TPM und macht SAM-basierte Angriffe in modernen Konfigurationen nutzlos.

2. **TPM 2.0 + BitLocker ist eine solide Barriere** — öffentlich verfügbare Werkzeuge können diese Kombination ohne Wiederherstellungsschlüssel nicht umgehen.

3. **Reconnaissance ohne Veränderung ist möglich** — ein Live USB erlaubt das Sammeln umfangreicher Informationen über das Zielsystem, ohne Spuren zu hinterlassen oder eine Systemsperre zu riskieren.

4. **Ein fehlendes BIOS-Passwort ist eine reale Schwachstelle** — ein Angreifer mit physischem Zugang kann die Boot-Reihenfolge ändern. In Produktivumgebungen sollte das BIOS passwortgeschützt sein.

---

## Verwendete Werkzeuge

| Werkzeug | Zweck | Link |
|---|---|---|
| Kali Linux | Distribution für Penetrationstests | [kali.org](https://www.kali.org) |
| PhotoRec | File Carving, Datenwiederherstellung | in testdisk enthalten |
| samdump2 | Extraktion von NTLM-Hashes | Paket samdump2 |
| John the Ripper | Hash-Analyse und -Cracking | [openwall.com](https://www.openwall.com/john/) |
| fdisk / mount | Partitionsverwaltung | Linux-Bordmittel |

---

*Alle Übungen zu Bildungszwecken auf eigener Hardware durchgeführt.*
