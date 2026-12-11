Filesystem types
Filesystem	Common environment
NTFS	Windows
FAT32	USB drives and older systems
exFAT	Removable storage
ext4	Linux
APFS	Modern macOS
HFS+	Older macOS

# **KALI-ONLY FORENSICS & TOOL REFERENCE**

## **1. Essential packages — APT installation**

Check whether tools are already installed before downloading them.

```
command -v exiftool
command -v binwalk
command -v tshark
command -v gdb
```

If missing, install the relevant package individually.

```
sudo apt update
sudo apt install file binutils xxd
sudo apt install zip unzip p7zip-full
sudo apt install libimage-exiftool-perl
sudo apt install binwalk3
sudo apt install foremost
sudo apt install sleuthkit
sudo apt install tshark
sudo apt install pngcheck
sudo apt install steghide
sudo apt install imagemagick
sudo apt install zbar-tools
sudo apt install sox ffmpeg
sudo apt install sqlite3 jq
sudo apt install poppler-utils
sudo apt install gdb
sudo apt install python3-venv
```

Kali currently documents both `binwalk` and the newer `binwalk3`. Check which version you have.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.kali.org\&sz=32)

Kali Linux Tools+1



## **2. Tool installation — searchable reference**

| Tool        | Installation command                      |
| ----------- | ----------------------------------------- |
| ExifTool    | `sudo apt install libimage-exiftool-perl` |
| Binwalk 3   | `sudo apt install binwalk3`               |
| Foremost    | `sudo apt install foremost`               |
| Sleuth Kit  | `sudo apt install sleuthkit`              |
| TShark      | `sudo apt install tshark`                 |
| Steghide    | `sudo apt install steghide`               |
| PNGCheck    | `sudo apt install pngcheck`               |
| ImageMagick | `sudo apt install imagemagick`            |
| ZBar        | `sudo apt install zbar-tools`             |
| FFmpeg      | `sudo apt install ffmpeg`                 |
| SoX         | `sudo apt install sox`                    |
| Ghidra      | `sudo apt install ghidra`                 |
| GDB         | `sudo apt install gdb`                    |
| JADX        | `sudo apt install jadx`                   |
| Apktool     | `sudo apt install apktool`                |
| SQLite      | `sudo apt install sqlite3`                |
| OpenSSL     | `sudo apt install openssl`                |
| Netcat      | `sudo apt install netcat-openbsd`         |
| SSH         | `sudo apt install openssh-client`         |
| Curl        | `sudo apt install curl`                   |
| PDF tools   | `sudo apt install poppler-utils`          |
| JSON tools  | `sudo apt install jq`                     |
| TestDisk    | `sudo apt install testdisk`               |
| QPDF        | `sudo apt install qpdf`                   |
| Git         | `sudo apt install git`                    |

Official catalogue: [Kali Linux tools](https://www.kali.org/tools/all-tools/?utm_source=chatgpt.com).

## **3. Python tools — PIP installation**

If APT doesn't provide a Python tool, use a virtual environment.

```
sudo apt install python3-venv

python3 -m venv ~/ctfenv
source ~/ctfenv/bin/activate

pip install pycryptodome
pip install sympy
pip install pillow
pip install numpy
pip install volatility3
```

Kali removed Volatility from its repositories, so installing Volatility 3 through a Python environment is an alternative.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.kali.org\&sz=32)

Kali Linux Documentation



Whenever you open another terminal:

```
source ~/ctfenv/bin/activate
```

To exit:

```
deactivate
```

# **4. FORENSICS — Unknown file**

Start here whenever you receive a mysterious file.

```
file mystery
stat mystery
ls -lh mystery
strings mystery | less
xxd -l 128 mystery
exiftool mystery
binwalk3 mystery
sha256sum mystery
```

| Tool      | What to look for           |
| --------- | -------------------------- |
| file      | Actual file format         |
| stat      | Timestamps and size        |
| strings   | Readable text              |
| xxd       | File headers and raw bytes |
| exiftool  | Metadata and comments      |
| binwalk3  | Embedded file signatures   |
| sha256sum | File integrity             |

## **5. IMAGE FORENSICS — CLI only**

```
exiftool -a -u -g1 image.png
strings image.png
binwalk3 image.png
pngcheck -v image.png
identify -verbose image.png
```

Separate RGB channels:

```
convert image.png -channel R -separate red.png
convert image.png -channel G -separate green.png
convert image.png -channel B -separate blue.png
```

Invert colours:

```
convert image.png -negate inverted.png
```

Increase brightness and contrast:

```
convert image.png -brightness-contrast 30x50 output.png
```

Read QR codes:

```
zbarimg image.png
```

Inspect a supplied Steghide container:

```
steghide info image.jpg
```

### **ZSTEG — PNG/BMP analysis**

Install using Ruby:

```
sudo apt install ruby ruby-dev
gem install --user-install zsteg
```

If the command isn't found:

```
export PATH="$(ruby -e 'puts Gem.user_dir')/bin:$PATH"
```

Inspect available options:

```
zsteg --help
```

## **6. AUDIO FORENSICS — CLI only**

```
file audio.wav
exiftool audio.wav
ffprobe audio.wav
soxi audio.wav
```

Generate a spectrogram:

```
sox audio.wav -n spectrogram -o spectrogram.png
```

Reverse audio:

```
sox audio.wav reversed.wav reverse
```

Change playback speed:

```
sox audio.wav slower.wav tempo 0.5
```

Convert audio formats:

```
ffmpeg -i audio.mp3 audio.wav
```

Extract audio from video:

```
ffmpeg -i video.mp4 -vn audio.wav
```

## **7. DISK FORENSICS — SLEUTH KIT**

Sleuth Kit runs directly on Kali and supports multiple filesystems, including ext4, FAT and NTFS.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.kali.org\&sz=32)

Kali Linux Tools



```
sudo apt install sleuthkit
```

Inspect an image:

```
file disk.img
mmls disk.img
```

For a standalone filesystem image:

```
fsstat filesystem.img
fls filesystem.img
```

| Tool     | Purpose                |
| -------- | ---------------------- |
| `mmls`   | Display partitions     |
| `fsstat` | Filesystem information |
| `fls`    | File listing           |
| `istat`  | File metadata          |
| `icat`   | Read file by inode     |

Whole-disk images may require a partition offset. Use the tool's manual to confirm how offsets are specified.

```
man fls
man fsstat
```

## **8. NETWORK FORENSICS — No Wireshark GUI needed**

TShark is the terminal version of Wireshark.

```
sudo apt install tshark
```

Inspect supplied packet captures:

```
capinfos capture.pcap
tshark -r capture.pcap
```

Display protocol statistics:

```
tshark -r capture.pcap -q -z io,phs
```

Display conversations:

```
tshark -r capture.pcap -q -z conv,ip
```

Filter by protocol:

```
tshark -r capture.pcap -Y dns
tshark -r capture.pcap -Y http
tshark -r capture.pcap -Y icmp
tshark -r capture.pcap -Y tls
```

Common filters:

| Filter                    | Meaning         |
| ------------------------- | --------------- |
| `dns`                     | DNS traffic     |
| `http.request`            | HTTP requests   |
| `http.response`           | HTTP responses  |
| `tcp`                     | TCP traffic     |
| `udp`                     | UDP traffic     |
| `icmp`                    | ICMP traffic    |
| `arp`                     | ARP traffic     |
| `tcp.port == 80`          | Port 80 traffic |
| `dns.flags.response == 0` | DNS queries     |

## **9. LINUX LOG FORENSICS**

If given a Linux filesystem image or exported logs, look for these paths within the supplied evidence.

| Log                           | Purpose                        |
| ----------------------------- | ------------------------------ |
| `/var/log/auth.log`           | Authentication and sudo events |
| `/var/log/syslog`             | System messages                |
| `/var/log/kern.log`           | Kernel messages                |
| `/var/log/dpkg.log`           | Package installations          |
| `/var/log/apt/history.log`    | APT package history            |
| `/var/log/apache2/access.log` | Apache requests                |
| `/var/log/apache2/error.log`  | Apache errors                  |
| `/var/log/nginx/access.log`   | Nginx requests                 |

Search supplied log files:

```
grep -i "failed" auth.log
grep -i "accepted" auth.log
grep -i "error" syslog
grep -n "sudo" auth.log
```

Read compressed logs:

```
zcat syslog.1.gz
zgrep -i "error" syslog.1.gz
```

Some Linux distributions use the systemd journal instead of traditional text logs.

For your local machine:

```
journalctl --no-pager
journalctl -p err
```

## **10. PDF AND DOCUMENT FORENSICS**

```
sudo apt install poppler-utils qpdf
```

```
pdfinfo document.pdf
pdftotext document.pdf output.txt
pdfimages -list document.pdf
exiftool document.pdf
qpdf --check document.pdf
```

Inspect DOCX, XLSX and PPTX files directly in Kali:

```
unzip -l document.docx
unzip -l spreadsheet.xlsx
unzip -l presentation.pptx
```

You do not need Microsoft Office installed.

## **11. DATABASE FORENSICS**

```
sudo apt install sqlite3
```

```
sqlite3 -readonly database.db
```

Inside SQLite:

```
.tables
.schema
.headers on
.mode column
SELECT * FROM example LIMIT 10;
.quit
```

Replace `example` with an actual table name.

# **12. REVERSE ENGINEERING — TERMINAL ONLY**

If you don't have time to install Ghidra:

```
sudo apt install binutils gdb
```

```
file chall
strings chall
nm chall
readelf -h chall
readelf -S chall
readelf -s chall
objdump -d -M intel chall
```

Save assembly for easier searching:

```
objdump -d -M intel chall > assembly.txt
less assembly.txt
```

Search for a function name:

```
grep -n "main" assembly.txt
```

### **Python bytecode**

Disassemble your own Python source:

```
python3 -m dis practice.py
```

Common bytecode instructions:

| Instruction  | Meaning                  |
| ------------ | ------------------------ |
| LOAD_CONST   | Load constant            |
| LOAD_FAST    | Load local variable      |
| STORE_FAST   | Store local variable     |
| COMPARE_OP   | Compare values           |
| BINARY_OP    | Arithmetic operation     |
| RETURN_VALUE | Return value             |
| POP_JUMP     | Conditional control flow |

# **13. TROUBLESHOOTING — CTRL+F THIS**

## **COMMAND NOT FOUND**

```
command -v toolname
apt search toolname
sudo apt install package-name
```

## **UNABLE TO LOCATE PACKAGE**

```
sudo apt update
apt search package-name
```

The command name and package name might be different.

Example:

```
Command: exiftool
Package: libimage-exiftool-perl
```

## **MODULE NOT FOUND**

```
source ~/ctfenv/bin/activate
pip install package-name
```

## **EXTERNALLY MANAGED ENVIRONMENT**

```
python3 -m venv ~/ctfenv
source ~/ctfenv/bin/activate
pip install package-name
```

## **EXEC FORMAT ERROR**

Check the executable architecture:

```
file program
uname -m
```

For example, an ARM executable cannot normally run natively on an x86-64 machine.

## **NO SPACE LEFT ON DEVICE**

```
df -h
du -h --max-depth=1 .
```

## **TOOL OPTIONS DIFFER**

```
toolname --help
man toolname
```

Some online write-ups use older versions of Kali tools.

# **14. FINAL TOOL LOOKUP**

| Given file        | Start with         |
| ----------------- | ------------------ |
| `.png`            | exiftool, pngcheck |
| `.jpg`            | exiftool, steghide |
| `.bmp`            | zsteg              |
| `.wav`            | sox, ffprobe       |
| `.mp3`            | ffmpeg, sox        |
| `.pcap`           | tshark             |
| `.pcapng`         | tshark             |
| `.img`            | file, mmls         |
| `.raw`            | file, Volatility   |
| `.db`             | sqlite3            |
| `.pdf`            | pdfinfo, pdftotext |
| `.docx`           | unzip              |
| `.xlsx`           | unzip              |
| `.zip`            | unzip              |
| `.7z`             | 7z                 |
| `.tar.gz`         | tar                |
| `.elf`            | readelf, objdump   |
| `.apk`            | jadx, apktool      |
| `.pem`            | openssl            |
| `.json`           | jq                 |
| `.log`            | grep, awk, sed     |
| Unknown extension | file, strings, xxd |
