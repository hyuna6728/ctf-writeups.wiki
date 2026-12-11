<html>
<body>
<!--StartFragment--><div><div></div><div><div><p><span>OK SIA 😭 Here's </span><span><span><strong>what each Kali tool actually does, when you should use it, and how to open it.</strong></span></span></p><h2><span><strong>1. Reverse engineering (RE)</strong></span></h2><div><div>
Tool | What it does | Command
-- | -- | --
Ghidra | Converts compiled executables into readable C-like pseudocode | ghidra
GDB | Examines a program while it's running | gdb ./program
JADX | Converts Android APK files into Java-like code | jadx-gui app.apk
Apktool | Examines Android application resources | apktool d app.apk
Strings | Finds readable text inside binaries | strings chall
Objdump | Displays assembly instructions | objdump -d chall
Readelf | Displays Linux executable structure | readelf -h chall
NM | Displays available function and symbol names | nm chall

</div></div><h2><span><strong>If a tool isn't installed</strong></span></h2><div><pre dir="ltr"><code>command -v toolname
apt search toolname
sudo apt install package-name</code></pre></div><p><span>All these tools have Linux-compatible versions. Some require a graphical interface, and package availability depends on your Kali VM. Install only what the organisers permit.</span></p><p><span><span><strong>You don't need to memorise every command. Just remember which tool corresponds to which file type.</strong></span></span><span> That alone will help you get started on many challenges.</span></p></div></div></div><div></div><!--EndFragment-->
</body>
</html>OK SIA 😭 Here's **what each Kali tool actually does, when you should use it, and how to open it.**

## **1. Reverse engineering (RE)**

| Tool    | What it does                                                  | Command             |
| ------- | ------------------------------------------------------------- | ------------------- |
| Ghidra  | Converts compiled executables into readable C-like pseudocode | `ghidra`            |
| GDB     | Examines a program while it's running                         | `gdb ./program`     |
| JADX    | Converts Android APK files into Java-like code                | `jadx-gui app.apk`  |
| Apktool | Examines Android application resources                        | `apktool d app.apk` |
| Strings | Finds readable text inside binaries                           | `strings chall`     |
| Objdump | Displays assembly instructions                                | `objdump -d chall`  |
| Readelf | Displays Linux executable structure                           | `readelf -h chall`  |
| NM      | Displays available function and symbol names                  | `nm chall`          |

**When given an executable:** Start with `file` and `strings`, then open Ghidra to understand its logic.

## **2. Digital forensics**

| Tool         | What it does                                           | Command                          |
| ------------ | ------------------------------------------------------ | -------------------------------- |
| ExifTool     | Finds metadata, comments, dates and author information | `exiftool image.jpg`             |
| Binwalk      | Identifies files embedded inside other files           | `binwalk mystery.bin`            |
| Foremost     | Recovers files based on known file signatures          | `foremost -h`                    |
| XXD          | Displays raw hexadecimal bytes                         | `xxd mystery.bin`                |
| File         | Identifies the actual file format                      | `file mystery`                   |
| Sleuth Kit   | Examines disk images and filesystems                   | `mmls disk.img`                  |
| Volatility 3 | Examines captured RAM and running-process artefacts    | `vol -f memory.raw windows.info` |
| Autopsy      | Graphical forensic investigation tool                  | `autopsy`                        |
| SQLite       | Reads database files                                   | `sqlite3 -readonly data.db`      |

**When given a random file:** Start with `file`, `strings`, `exiftool`, `xxd` and Binwalk.

## **3. Steganography**

Steganography means hiding information inside images, audio or other files.

| Tool        | What it does                                                     | Command                                    |
| ----------- | ---------------------------------------------------------------- | ------------------------------------------ |
| Steghide    | Examines steganographic containers in supported images and audio | `steghide info image.jpg`                  |
| Zsteg       | Analyses hidden data in PNG/BMP image bit planes                 | `zsteg image.png`                          |
| StegSolve   | Visually inspects image colour channels and bit planes           | Launch its Java application if installed   |
| GIMP        | Edits images and examines layers and channels                    | `gimp image.png`                           |
| PNGCheck    | Checks PNG structure and chunks                                  | `pngcheck -v image.png`                    |
| ImageMagick | Manipulates colours, brightness and image channels               | `identify -verbose image.png`              |
| ZBar        | Reads QR codes and barcodes                                      | `zbarimg image.png`                        |
| Audacity    | Displays audio waveforms and spectrograms                        | `audacity audio.wav`                       |
| SoX         | Processes audio and generates spectrograms                       | `sox audio.wav -n spectrogram -o spec.png` |
| FFprobe     | Displays audio and video metadata                                | `ffprobe video.mp4`                        |

### **What a spectrogram does**

[[Learning about Sound with Audacity – Physics Lens](https://images.openai.com/static-rsc-4/a0BTbzfE9ERMRi1YiRzfmzUWgt4Mb6oBXej9wdMlZguyw0BPex9DLR2UUgoUiZe2qwICk7XQxHszlfM4P1YbhcHR1hvjnouN2CqtW6wMnFw5RXz1LZYgG87Rz96-00Y87ERseuJPX9u64d9Pi34ruMumrmejsfqgDZnf_SPtwf8?purpose=inline)](https://images.openai.com/static-rsc-4/a0BTbzfE9ERMRi1YiRzfmzUWgt4Mb6oBXej9wdMlZguyw0BPex9DLR2UUgoUiZe2qwICk7XQxHszlfM4P1YbhcHR1hvjnouN2CqtW6wMnFw5RXz1LZYgG87Rz96-00Y87ERseuJPX9u64d9Pi34ruMumrmejsfqgDZnf_SPtwf8?purpose=inline)

**Waveform**

Shows sound amplitude over time.

[[BEARCAT CTF 2026 WRITEUPS. Flag Format: BCCTF{} | by Fr1cTioN | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/pv4kL8F6ne5_eLiS006y185ByhC1EY70q5wCCecC98hh8f8Cby1g8nX7z4zRV1wgzDY9sj4kqe0Mg7rVeIyncODf8J8J9df-YF98Cp9pVJNJyovmY7tV8J31jj_dIqijFnvLaaZg7hLJEWqvzKVShstXoauEIlCW_9o80cr1VI4?purpose=inline)](https://images.openai.com/static-rsc-4/pv4kL8F6ne5_eLiS006y185ByhC1EY70q5wCCecC98hh8f8Cby1g8nX7z4zRV1wgzDY9sj4kqe0Mg7rVeIyncODf8J8J9df-YF98Cp9pVJNJyovmY7tV8J31jj_dIqijFnvLaaZg7hLJEWqvzKVShstXoauEIlCW_9o80cr1VI4?purpose=inline)

**Spectrogram**

Shows sound frequencies over time. Some puzzles hide words or pictures here.

## **4. Network forensics**

| Tool      | What it does                                             | Command                  |
| --------- | -------------------------------------------------------- | ------------------------ |
| Wireshark | Graphically examines network packet captures             | `wireshark capture.pcap` |
| TShark    | Terminal version of Wireshark                            | `tshark -r capture.pcap` |
| Capinfos  | Displays packet capture statistics                       | `capinfos capture.pcap`  |
| Netcat    | Connects to a provided network service                   | `nc hostname port`       |
| SSH       | Connects to a remote terminal using supplied credentials | `ssh user@hostname`      |
| Dig       | Looks up DNS records                                     | `dig example.com`        |

**When given a&#x20;**`.pcap`**&#x20;or&#x20;**`.pcapng`**:** Open Wireshark.

## **5. Web security**

| Tool             | What it does                                                   | Command                      |
| ---------------- | -------------------------------------------------------------- | ---------------------------- |
| Burp Suite       | Inspects HTTP requests and responses in authorised labs        | `burpsuite`                  |
| Firefox DevTools | Examines HTML, JavaScript, network traffic and browser storage | `F12`                        |
| Curl             | Makes HTTP requests through the terminal                       | `curl http://localhost:8000` |
| Wget             | Downloads files                                                | `wget URL`                   |
| jq               | Reads and filters JSON data                                    | `jq . data.json`             |

Burp Suite is essentially a tool for examining communication between a browser and a website.

## **6. Cryptography**

| Tool      | What it does                                         | Command              |
| --------- | ---------------------------------------------------- | -------------------- |
| CyberChef | Encoding, decoding and data transformations          | Browser application  |
| OpenSSL   | Cryptography, certificate and public-key inspection  | `openssl help`       |
| Python    | Custom mathematical calculations and data processing | `python3`            |
| SageMath  | Advanced algebra and number theory                   | `sage`               |
| SymPy     | Mathematical and symbolic calculations               | Python library       |
| Base64    | Encodes and decodes Base64                           | `base64 -d file.txt` |
| MD5Sum    | Calculates MD5 hashes                                | `md5sum file.txt`    |
| SHA256Sum | Calculates SHA256 hashes                             | `sha256sum file.txt` |

## **7. Binary exploitation (PWN)**

| Tool     | What it does                                      |
| -------- | ------------------------------------------------- |
| GDB      | Examines program execution and memory             |
| Pwndbg   | Makes GDB's debugging output easier to understand |
| GEF      | Another enhanced GDB interface                    |
| Checksec | Identifies executable security protections        |
| Pwntools | Python library for binary-security exercises      |
| Ghidra   | Helps understand compiled program logic           |
| Strace   | Displays system calls                             |
| Ltrace   | Displays library function calls                   |

## **8. Document forensics**

| Tool      | What it does                              | Command                      |
| --------- | ----------------------------------------- | ---------------------------- |
| PDFInfo   | Displays PDF information                  | `pdfinfo file.pdf`           |
| PDFToText | Extracts PDF text                         | `pdftotext file.pdf out.txt` |
| PDFImages | Examines embedded PDF images              | `pdfimages -list file.pdf`   |
| QPDF      | Examines PDF structure                    | `qpdf --check file.pdf`      |
| Unzip     | Examines ZIP-based documents such as DOCX | `unzip -l file.docx`         |

# **MOST IMPORTANT — What tool do I use?**

Save this table somewhere easy to access.

| Given challenge       | First tool       | Next tool        |
| --------------------- | ---------------- | ---------------- |
| Unknown file          | `file`           | `strings`, `xxd` |
| ELF executable        | Ghidra           | GDB              |
| EXE executable        | Ghidra           | `strings`        |
| APK                   | JADX             | Apktool          |
| PNG                   | ExifTool         | Zsteg            |
| JPG                   | ExifTool         | Steghide         |
| BMP                   | ExifTool         | Zsteg            |
| WAV                   | Audacity         | SoX              |
| MP3                   | Audacity         | FFprobe          |
| PCAP                  | Wireshark        | TShark           |
| Disk image            | Sleuth Kit       | Autopsy          |
| Memory dump           | Volatility 3     | —                |
| Website               | Firefox DevTools | Burp Suite       |
| RSA numbers           | Python           | SageMath         |
| Encoded text          | CyberChef        | Python           |
| QR code               | ZBar             | GIMP             |
| PDF                   | PDFInfo          | PDFToText        |
| Database              | SQLite           | —                |
| ZIP archive           | Unzip            | 7z               |
| Remote puzzle service | Netcat           | —                |
| SSH credentials       | SSH              | —                |

## **If a tool isn't installed**

```
command -v toolname
apt search toolname
sudo apt install package-name
```

All these tools have Linux-compatible versions. Some require a graphical interface, and package availability depends on your Kali VM. Install only what the organisers permit.

**You don't need to memorise every command. Just remember which tool corresponds to which file type.** That alone will help you get started on many challenges.