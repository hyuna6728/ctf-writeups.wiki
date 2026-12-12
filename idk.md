
```
ls -lah
pwd
file *
strings mystery
xxd -l 128 mystery
stat mystery
exiftool mystery
sha256sum mystery
```

| Given file     | First tool           |
| -------------- | -------------------- |
| Unknown        | `file`               |
| PNG/BMP        | `pngcheck`, ExifTool |
| JPG            | ExifTool             |
| Audio          | Audacity, SoX        |
| PCAP           | Wireshark            |
| ELF            | Ghidra               |
| APK            | JADX                 |
| Disk image     | Sleuth Kit           |
| Memory image   | Volatility           |
| PDF            | `pdftotext`          |
| Database       | SQLite               |
| Encoded text   | Python, CyberChef    |
| Website        | Firefox DevTools     |
| RSA parameters | Python               |

# **2. CRYPTOGRAPHY**

## **Recognise the cipher**

| Clue                         | Possible cipher          |
| ---------------------------- | ------------------------ |
| `p,q,n,e,c`                  | RSA                      |
| `g,p,A,B`                    | Diffie–Hellman           |
| `^`                          | XOR                      |
| `iv,key`                     | Symmetric encryption     |
| `nonce,tag`                  | Authenticated encryption |
| `r,s,k`                      | Digital signatures       |
| `random.seed`                | PRNG                     |
| Repeated letters             | Classical substitution   |
| Letters rearranged           | Transposition            |
| Three dot-separated sections | JWT                      |

## **Python mathematical commands**

```
from math import gcd, isqrt, lcmpow(5, 3, 13)     # Modular exponentpow(3, -1, 11)    # Modular inversegcd(12, 18)       # GCDisqrt(81)         # Integer square rootint("ff", 16)int("1010", 2)chr(65)ord("A")
```

## **RSA formulas**

```
n = p * qphi = (p - 1) * (q - 1)d = pow(e, -1, phi)
```

Textbook RSA decryption with a known private exponent:

```
m = pow(c, d, n)
```

Integer to bytes:

```
m.to_bytes((m.bit_length()+7)//8, "big")
```

## **Encoding**

```
echo 'aGVsbG8=' | base64 -d
echo '68656c6c6f' | xxd -r -p
echo 'uryyb' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

```
import base64base64.b64decode("aGVsbG8=")base64.b32decode("NBSWY3DP")bytes.fromhex("68656c6c6f")
```

# **3. FORENSICS**

## **General files**

```
file mystery
strings -n 5 mystery
xxd mystery
exiftool -a -u -g1 mystery
binwalk mystery
```

If Binwalk isn't available, check `binwalk3`.

## **File headers**

| File   | Hex signature      |
| ------ | ------------------ |
| PNG    | `89504E470D0A1A0A` |
| JPG    | `FFD8FF`           |
| ZIP    | `504B0304`         |
| PDF    | `25504446`         |
| ELF    | `7F454C46`         |
| GIF    | `47494638`         |
| GZIP   | `1F8B`             |
| EXE    | `4D5A`             |
| PCAPNG | `0A0D0D0A`         |

## **Disk images**

```
file disk.img
mmls disk.img
```

Tools:

- `mmls` — partition layout
- `fsstat` — filesystem details
- `fls` — file listing
- `istat` — inode metadata
- `icat` — file contents by inode

## **Memory images**

```
vol --help
vol -f memory.raw windows.info
vol -f memory.raw windows.pslist
vol -f memory.raw windows.pstree
```

Volatility runs on Kali even when the captured memory comes from Windows.

## **PCAP**

```
wireshark capture.pcap
capinfos capture.pcap
tshark -r capture.pcap
```

Useful Wireshark filters:

```
http
dns
tcp
udp
icmp
tls
http.request
http.response
```

Useful menus: Statistics → Conversations, Endpoints, Protocol Hierarchy.

# **4. STEGANOGRAPHY**

## **Images**

```
exiftool image.png
strings image.png
pngcheck -v image.png
binwalk image.png
identify -verbose image.png
```

Other tools:

| Tool        | Purpose                     |
| ----------- | --------------------------- |
| Zsteg       | PNG/BMP bit-plane analysis  |
| Steghide    | Steganographic containers   |
| StegSolve   | Visual bit-plane inspection |
| GIMP        | Layers and colour channels  |
| ImageMagick | Image transformation        |
| ZBar        | QR codes                    |

```
zbarimg image.png
steghide info image.jpg
```

## **Audio**

```
audacity audio.wav
ffprobe audio.wav
soxi audio.wav
sox audio.wav -n spectrogram -o spec.png
sox audio.wav reversed.wav reverse
```

Spectrograms show frequency over time. Look for unusual visual patterns.

# **5. WEB**

## **Firefox DevTools**

Press `F12`.

| Tab       | Purpose                     |
| --------- | --------------------------- |
| Inspector | HTML                        |
| Console   | JavaScript                  |
| Network   | Requests and responses      |
| Storage   | Cookies and browser storage |
| Debugger  | JavaScript source           |

## **Console basics**

```
document.title
document.body.innerText
document.documentElement.outerHTML
window.location.href
atob("aGVsbG8=")
decodeURIComponent("hello%20world")
String.fromCharCode(65,66,67)
```

## **Curl reference**

Local practice server examples:

```
curl http://localhost:8000
curl -i http://localhost:8000
curl -I http://localhost:8000
curl -L http://localhost:8000
curl -v http://localhost:8000
```

| Flag | Meaning          |
| ---- | ---------------- |
| `-i` | Headers and body |
| `-I` | HEAD request     |
| `-L` | Follow redirects |
| `-H` | Set header       |
| `-d` | Request data     |
| `-X` | Request method   |
| `-o` | Save output      |

## **DIST source code**

```
unzip -l dist.zip
unzip dist.zip -d extracted
cd extracted
find . -maxdepth 3 -type f
```

| Filename           | Meaning                   |
| ------------------ | ------------------------- |
| `app.py`           | Python backend            |
| `server.js`        | JavaScript backend        |
| `index.php`        | PHP                       |
| `Dockerfile`       | Environment configuration |
| `package.json`     | Node dependencies         |
| `requirements.txt` | Python dependencies       |
| `static/`          | Frontend resources        |
| `templates/`       | HTML templates            |

## **Vulnerability recognition**

| Keyword           | Meaning                               |
| ----------------- | ------------------------------------- |
| SQLi              | Unsafe SQL query construction         |
| XSS               | Untrusted browser script execution    |
| CSRF              | Unwanted authenticated requests       |
| SSRF              | Unintended server-side requests       |
| IDOR              | Missing object-level permissions      |
| SSTI              | Unsafe template evaluation            |
| LFI               | Unsafe local file inclusion           |
| XXE               | Unsafe XML external entities          |
| Path traversal    | Improper filesystem path restrictions |
| Command injection | Unsafe OS command construction        |
| Race condition    | Concurrent operation error            |

# **6. REVERSE ENGINEERING**

```
file chall
strings chall
nm chall
readelf -h chall
objdump -d -M intel chall
ghidra
```

Ghidra workflow:

```
New Project
→ Non-Shared Project
→ Import File
→ Open
→ Analyze
→ Symbol Tree
→ Functions
→ main
→ Decompiler
```

## **Ghidra terminology**

| Term         | Meaning                 |
| ------------ | ----------------------- |
| `FUN_`       | Unnamed function        |
| `DAT_`       | Data address            |
| `param_1`    | First parameter         |
| `local_28`   | Local variable          |
| `undefined4` | Unknown four-byte type  |
| `undefined8` | Unknown eight-byte type |
| `0x20`       | Decimal 32              |

## **C functions**

| Function | Meaning                   |
| -------- | ------------------------- |
| strcmp   | String comparison         |
| strncmp  | Limited string comparison |
| memcmp   | Byte comparison           |
| strlen   | String length             |
| memcpy   | Copy bytes                |
| scanf    | Read input                |
| printf   | Formatted output          |
| atoi     | String to integer         |

**strcmp and memcmp return 0 when equal.**

# **7. BINARY EXPLOITATION / PWN**

## **Understand protections**

| Protection | Purpose                                    |
| ---------- | ------------------------------------------ |
| NX         | Prevent execution in non-executable memory |
| Canary     | Detect stack corruption                    |
| PIE        | Relocatable executable                     |
| ASLR       | Randomised memory locations                |
| RELRO      | Protect relocation-related data            |

## **Assembly**

| Instruction | Meaning                 |
| ----------- | ----------------------- |
| MOV         | Copy                    |
| LEA         | Calculate address       |
| CMP         | Compare                 |
| TEST        | Bitwise test            |
| JE/JZ       | Jump if equal/zero      |
| JNE/JNZ     | Jump if unequal/nonzero |
| JMP         | Jump                    |
| CALL        | Call function           |
| RET         | Return                  |
| XOR         | Exclusive OR            |
| PUSH        | Push onto stack         |
| POP         | Pop from stack          |

## **GDB basics**

For safe local practice executables:

```
break main
run
next
step
info registers
info locals
print variable
disassemble main
backtrace
continue
quit
```

## **Vulnerability concepts**

| Keyword          | Meaning                                         |
| ---------------- | ----------------------------------------------- |
| Buffer overflow  | Writing beyond buffer capacity                  |
| Format string    | Unsafe format argument                          |
| UAF              | Accessing freed memory                          |
| Double free      | Freeing memory twice                            |
| Integer overflow | Exceeding numeric range                         |
| Off-by-one       | Incorrect boundary by one                       |
| ROP              | Reusing existing instruction sequences          |
| Ret2win          | Unintended control flow to an existing function |

# **8. OSINT**

For public challenge material, focus on landmarks, signs, architecture and geographical clues.

| Tool            | Purpose                  |
| --------------- | ------------------------ |
| Google Lens     | Reverse image search     |
| TinEye          | Reverse image search     |
| Google Maps     | Location information     |
| OpenStreetMap   | Map features             |
| SunCalc         | Sun and shadow direction |
| Wayback Machine | Archived public pages    |
| ExifTool        | Image metadata           |

# **9. MISCELLANEOUS**

```
cat -A file.txt
xxd file.txt
od -c file.txt
rev file.txt
sort file.txt
sort file.txt | uniq -c
```

| Appearance           | Possible interpretation |
| -------------------- | ----------------------- |
| `+-<>[].,`           | Brainfuck               |
| Dots and dashes      | Morse                   |
| Groups of A/B        | Bacon                   |
| Invisible characters | Unicode                 |
| Groups of eight bits | Binary ASCII            |
| Alpha Bravo Charlie  | NATO alphabet           |
| `%XX`                | URL encoding            |
| `=XX`                | Quoted-printable        |
| 10-digit number      | Unix timestamp          |

# **10. PYTHON QUICK REFERENCE**

```
# Read filedata = open("file.txt").read()# Read bytesdata = open("file.bin", "rb").read()# Reversedata[::-1]# Split linesdata.splitlines()# Remove spacesdata.replace(" ", "")# Convert list to text"".join(chr(n) for n in [65,66,67])# Frequency countingfrom collections import Counterprint(Counter(data).most_common(10))# Regeximport reprint(re.findall(r"\d+", data))
```

# **11. INSTALLATION AND TROUBLESHOOTING**

```
command -v toolname
apt search toolname
sudo apt update
sudo apt install package-name
toolname --help
man toolname
```

Python environment:

```
python3 -m venv ~/ctfenv
source ~/ctfenv/bin/activate
pip install package-name
```
