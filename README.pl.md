# 🔴 Red Team Labs — Ćwiczenia Ofensywne na Własnym Sprzęcie

🇵🇱 Polski · 🇬🇧 [English](README.md) · 🇩🇪 [Deutsch](README.de.md)

> **Zastrzeżenie:** Wszystkie ćwiczenia zostały przeprowadzone wyłącznie na własnym sprzęcie, w celach edukacyjnych i do budowy portfolio. Żadne działania nie były skierowane przeciwko cudzym systemom.

## O projekcie

Zestaw praktycznych ćwiczeń z zakresu ofensywnego bezpieczeństwa (red team), wykonanych samodzielnie jako uzupełnienie nauki teoretycznej. Celem było zrozumienie realnych technik ataku i obrony — nie tylko z książek, ale przez własne doświadczenie.

---

## Lab 01 — Odzyskiwanie Danych i Analiza Uwierzytelniania Windows

### Środowisko

| Element | Opis |
|---|---|
| System atakujący | Kali Linux Live USB (bez instalacji, wszystko w RAM) |
| Cel 1 | Laptop z Windows 7 — ćwiczenie odzyskiwania danych |
| Cel 2 | Laptop z Windows 11, Intel Core i5, NVMe, TPM 2.0 — analiza zabezpieczeń |

---

### Etap 1: Odzyskiwanie usuniętych plików (File Carving)

**Co chciałem osiągnąć:** Sprawdzić czy możliwe jest odzyskanie usuniętych plików wideo z dysku NTFS bez dostępu do systemu operacyjnego.

**Dlaczego Live USB Kali?** Uruchomienie z zewnętrznego nośnika pozwala na pracę z dyskiem docelowym bez modyfikowania jego zawartości. System działa całkowicie w RAM — żaden ślad nie zostaje na atakowanym sprzęcie.

```bash
# Identyfikacja dostępnych dysków i partycji
sudo fdisk -l
# Wynik: /dev/sda1 — partycja NTFS (Windows)

# Montowanie w trybie tylko do odczytu — kluczowe żeby nie modyfikować danych
sudo mkdir /mnt/win
sudo mount -o ro /dev/sda1 /mnt/win
# Flaga -o ro (read-only) zapobiega przypadkowym zapisom na dysku docelowym
```

**PhotoRec** to narzędzie do odzyskiwania plików działające na poziomie sygnatury (file carving). Zamiast czytać tablicę partycji (która po usunięciu pliku jest wyczyszczona), skanuje surowe sektory dysku szukając znanych nagłówków formatów plików (JPEG, MOV, MP4 itd.).

```bash
sudo photorec /dev/sda
# Interfejs TUI: wybór partycji → typ systemu plików → katalog wyjściowy
```

**Wyniki i wnioski:**
- Odzyskano setki fragmentów plików — dowód że dane "usunięte" nadal fizycznie istnieją
- Największy plik: ~743 MB (.mov) — nieodtwarzalny z powodu uszkodzonego nagłówka
- **Kluczowa lekcja:** Zwykłe usunięcie pliku nie kasuje danych — tylko oznacza sektory jako dostępne do nadpisania. Dopiero wielokrotny nadpis (np. `shred`) skutecznie niszczy dane.

---

### Etap 2: Analiza Mechanizmu Uwierzytelniania — Ekstrakcja Hashy NTLM

**Co chciałem osiągnąć:** Zrozumieć jak Windows przechowuje hasła i czy możliwe jest ich odzyskanie offline.

**Tło techniczne:** Windows przechowuje skróty (hashe) haseł w pliku SAM (Security Account Manager). Plik ten jest zablokowany przez system operacyjny podczas jego działania — ale dostępny z zewnętrznego OS.

```bash
# Identyfikacja nośnika z kopiami plików SAM i SYSTEM
sudo fdisk -l
# /dev/sdc1 — FAT32, 7.5GB (pendrive roboczy)

sudo mkdir /mnt/pendrive
sudo mount /dev/sdc1 /mnt/pendrive

# Kopiowanie do katalogu roboczego
mkdir ~/hashes_analysis
cp /mnt/pendrive/backup/SAM ~/hashes_analysis/
cp /mnt/pendrive/backup/SYSTEM ~/hashes_analysis/
# Uwaga: sam plik SAM nie wystarczy — klucz szyfrujący jest w pliku SYSTEM
```

**Dlaczego potrzebny jest plik SYSTEM?** Plik SAM jest zaszyfrowany kluczem przechowywanym w gałęzi rejestru SYSTEM. Bez niego samdump2 nie może odszyfrować hashy.

```bash
cd ~/hashes_analysis
samdump2 SYSTEM SAM > hashes.txt
cat hashes.txt
```

**Wynik ekstrakcji:**
```
*disabled* Administrator:500:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
*disabled* Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
target_user:1001:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
```

**Analiza hashy — John the Ripper:**

```bash
# Próba złamania hashy słownikiem i brute force
john --format=NT hashes.txt

# Wyświetlenie wyników
john --show --format=NT hashes.txt
# Wynik: 3 password hashes cracked, 0 left
```

**Kluczowe odkrycie:** Hash `31d6cfe0d16ae931b73c59d7e0c089c0` to **znany hash pustego hasła NTLM**. John the Ripper "złamał" go natychmiast bo to dobrze znana wartość — konto po prostu nie ma ustawionego hasła lokalnego.

---

### Etap 3: Konto używa Windows Hello — Dlaczego PIN jest bezpieczniejszy niż myślisz

To było najciekawsze odkrycie całego ćwiczenia.

**Problem:** Konto ma pusty hash NTLM, ale logowanie przez Windows działało tylko przez PIN i odcisk palca. Jak to możliwe?

**Odpowiedź:** Windows Hello przenosi uwierzytelnianie ze świata software'owego do hardware'owego:

| Metoda | Gdzie przechowywane | Offline attack? |
|---|---|---|
| Hasło lokalne | SAM (plik na dysku) | ✅ Możliwy |
| Windows Hello PIN | TPM 2.0 (chip sprzętowy) | ❌ Niemożliwy |
| Odcisk palca | TPM 2.0 (chip sprzętowy) | ❌ Niemożliwy |

**TPM (Trusted Platform Module)** to dedykowany chip kryptograficzny wbudowany w płytę główną. PIN jest zaszyfrowany i przechowywany wewnątrz TPM — nie ma go na dysku, nie można go wyekstrahować przez oprogramowanie. Weryfikacja PIN odbywa się sprzętowo, z wbudowanym licznikiem błędnych prób.

---

### Etap 4: Rekonesans BitLocker i TPM

**Co chciałem osiągnąć:** Zweryfikować czy dysk jest szyfrowany (BitLocker) bez logowania do systemu.

**Odczyt konfiguracji TPM z BIOS/UEFI:**
```
TPM Specification Version: 2.0
TPM Device: Available
TPM State: Enabled
```

**Test BitLockera — próba montowania partycji:**
```bash
sudo mount /dev/nvme0n1p3 /mnt/win
# Wynik: mount: unknown filesystem type 'BitLocker'
```

Ten błąd to potwierdzenie że BitLocker jest aktywny. Linux nie potrafi odczytać zaszyfrowanej partycji bez klucza.

**Profil bezpieczeństwa systemu:**

| Zabezpieczenie | Status | Znaczenie |
|---|---|---|
| TPM 2.0 | ✅ Aktywny | Klucz BitLockera i PIN chronione sprzętowo |
| Secure Boot | ✅ Aktywny | Ochrona przed modyfikacją bootloadera |
| BitLocker | ✅ Aktywny | Pełne szyfrowanie dysku |
| Hasło BIOS | ❌ Brak | Wektor wejścia — zmiana kolejności boot |
| Hasło lokalne Windows | ❌ Brak | Zastąpione przez Windows Hello/TPM |

---

## Podsumowanie i Wnioski

### Co osiągnąłem
- ✅ Praktyczne odzyskiwanie plików metodą file carving
- ✅ Ekstrakcja i analiza hashy NTLM offline
- ✅ Zrozumienie architektury Windows Hello i roli TPM
- ✅ Weryfikacja aktywności BitLockera bez dostępu do systemu
- ✅ Pełny rekonesans konfiguracji BIOS/TPM

### Najważniejsze lekcje

1. **Puste hasło NTLM ≠ słabe zabezpieczenie** — Windows Hello przenosi auth do TPM, czyniąc ataki na SAM bezużytecznymi w nowoczesnych konfiguracjach.

2. **TPM 2.0 + BitLocker to solidna bariera** — publicznie dostępne narzędzia nie pozwalają na obejście tej kombinacji bez klucza odzyskiwania.

3. **Rekonesans bez modyfikacji jest możliwy** — Live USB pozwala zebrać dużo informacji o systemie docelowym bez pozostawiania śladów i bez ryzyka zablokowania systemu.

4. **Brak hasła BIOS to realna luka** — atakujący z fizycznym dostępem może zmienić kolejność bootowania. W środowisku produkcyjnym BIOS powinien być chroniony hasłem.

---

## Narzędzia

| Narzędzie | Zastosowanie | Link |
|---|---|---|
| Kali Linux | Dystrybucja do testów penetracyjnych | [kali.org](https://www.kali.org) |
| PhotoRec | File carving, odzyskiwanie danych | wbudowany w testdisk |
| samdump2 | Ekstrakcja hashy NTLM | pakiet samdump2 |
| John the Ripper | Analiza i łamanie hashy | [openwall.com](https://www.openwall.com/john/) |
| fdisk / mount | Zarządzanie partycjami | wbudowane w Linux |

---
