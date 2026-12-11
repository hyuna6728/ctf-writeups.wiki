
`ls`, `find`, `file`, `grep`, `openssl`, `ssh` and `nc` 


# **1. LINUX — Installing and managing tools**

## **APT INSTALL UPDATE SEARCH**


```
# Update package lists
sudo apt update

# Install a package
sudo apt install <package-name>

# Search for a package
apt search <package-name>

# View package information
apt show <package-name>

# Check installed packages
apt list --installed

# Check whether a tool exists
which python3
command -v openssl

# Check tool version
python3 --version
openssl version
```

## **PIP PYTHON VENV**

Install Python libraries inside a virtual environment:

```
python3 -m venv myenv
source myenv/bin/activate

pip install sympy
pip install pycryptodome
pip install pillow

pip list

deactivate
```

If `venv` is unavailable:

```
sudo apt install python3-venv
```

If you get an `externally-managed-environment` error, use a virtual environment instead of overriding Kali's system Python protections.

## **HELP MANUAL DOCUMENTATION**

```
toolname --help
toolname -h
man toolname
```

Inside a manual page:

| Key        | Action         |
| ---------- | -------------- |
| `/keyword` | Search         |
| `n`        | Next match     |
| `N`        | Previous match |
| `q`        | Quit           |
| Space      | Next page      |

# **2. LINUX — File navigation and management**

## **LS CD PWD**

```
ls                  # List files
ls -l               # Detailed list
ls -a               # Include hidden files
ls -lah             # Detailed, hidden, readable sizes
ls -R               # Recursively list directories
ls -lt              # Sort by modification time
ls -lS              # Sort by file size

pwd                 # Current directory
cd Downloads        # Enter Downloads
cd ..               # Go up one directory
cd ~                # Home directory
cd -                # Previous directory
```

## **MKDIR TOUCH CP MV RM**

```
mkdir practice
mkdir -p practice/images

touch notes.txt

cp notes.txt backup.txt
cp -r practice practice_backup

mv notes.txt newname.txt
mv newname.txt practice/

rm -i backup.txt
```

`rm` permanently removes files. Work on copies of challenge evidence rather than deleting or modifying originals.

## **FIND — Search for files**

```
# Find all files in current directory
find . -type f

# Find directories
find . -type d

# Find by filename
find . -name "notes.txt"

# Case-insensitive filename search
find . -iname "*.png"

# Find text files
find . -type f -name "*.txt"

# Find files larger than 1 MB
find . -type f -size +1M

# Find empty files
find . -type f -empty

# Find recently modified files
find . -type f -mtime -1
```

Important options:

| Option      | Meaning                   |
| ----------- | ------------------------- |
| `-name`     | Filename                  |
| `-iname`    | Case-insensitive filename |
| `-type f`   | Files only                |
| `-type d`   | Directories only          |
| `-size`     | File size                 |
| `-mtime`    | Modification time         |
| `-maxdepth` | Maximum search depth      |

## **FILE — Identify actual file type**

```
file mystery
file image.png
file *
file -b mystery
file --mime-type mystery
```

File extensions can be misleading. `file` examines file contents and signatures instead of relying entirely on the extension.

# **3. LINUX — Reading and searching text**

## **CAT LESS HEAD TAIL**

```
cat notes.txt
cat -n notes.txt

less largefile.txt

head notes.txt
head -n 20 notes.txt

tail notes.txt
tail -n 20 notes.txt
```

Inside `less`, press `/` to search, `n` for the next match and `q` to exit.

## **GREP — Search file contents**

```
grep "hello" notes.txt

grep -i "hello" notes.txt

grep -n "hello" notes.txt

grep -r "hello" ./practice

grep -v "hello" notes.txt

grep -c "hello" notes.txt

grep -E "apple|orange" notes.txt

grep -A 3 "hello" notes.txt

grep -B 3 "hello" notes.txt

grep -C 3 "hello" notes.txt
```

| Option | Meaning                      |
| ------ | ---------------------------- |
| `-i`   | Ignore case                  |
| `-n`   | Show line numbers            |
| `-r`   | Recursive search             |
| `-v`   | Invert match                 |
| `-c`   | Count matching lines         |
| `-o`   | Show matching portion only   |
| `-E`   | Extended regular expressions |
| `-A`   | Lines after match            |
| `-B`   | Lines before match           |
| `-C`   | Context around match         |

## **SED — Stream editor**

```
# Replace first occurrence per line
sed 's/apple/orange/' notes.txt

# Replace every occurrence
sed 's/apple/orange/g' notes.txt

# Display lines 5 to 10
sed -n '5,10p' notes.txt

# Remove empty lines from output
sed '/^$/d' notes.txt

# Remove carriage returns
sed 's/\r$//' notes.txt
```

By default, `sed` prints modified output without changing the original file.

## **AWK — Process columns**

```
awk '{print $1}' notes.txt

awk '{print $2}' notes.txt

awk -F ',' '{print $1}' data.csv

awk '{print NR, $0}' notes.txt
```

`$1` is the first field, `$2` is the second field and `$0` is the entire line.

## **CUT SORT UNIQ TR WC REV**

```
# Extract first comma-separated column
cut -d ',' -f 1 data.csv

# Sort alphabetically
sort notes.txt

# Sort numerically
sort -n numbers.txt

# Remove duplicate lines
sort notes.txt | uniq

# Count repeated lines
sort notes.txt | uniq -c

# Uppercase to lowercase
echo HELLO | tr 'A-Z' 'a-z'

# Remove spaces
echo "h e l l o" | tr -d ' '

# Count lines
wc -l notes.txt

# Count bytes
wc -c notes.txt

# Reverse each line
echo "olleh" | rev

# Compare files
diff original.txt copy.txt
```

## **REGEX — Regular expressions**

| Pattern       | Meaning                    |
| ------------- | -------------------------- |
| `.`           | Any single character       |
| `*`           | Zero or more               |
| `+`           | One or more                |
| `?`           | Zero or one                |
| `^`           | Beginning of line          |
| `$`           | End of line                |
| `[0-9]`       | Any digit                  |
| `[a-z]`       | Lowercase letter           |
| `[A-Za-z]`    | Any English letter         |
| `[0-9a-fA-F]` | Hexadecimal character      |
| `[^0-9]`      | Anything except a digit    |
| `a{3}`        | Exactly three a characters |

```
grep -E '[0-9]+' notes.txt
grep -E '^[A-Z]' notes.txt
grep -E '\{[^}]+\}' notes.txt
```

## **PIPE REDIRECTION**

```
command1 | command2

ls > files.txt

echo "hello" >> notes.txt

grep "hello" notes.txt > results.txt

command1 && command2
```

| Symbol | Meaning                               |
| ------ | ------------------------------------- |
| `\\|`  | Send output to next command           |
| `>`    | Write output, overwriting destination |
| `>>`   | Append output                         |
| `2>`   | Redirect errors                       |
| `&&`   | Run next command if previous succeeds |
| `;`    | Run commands sequentially             |

# **4. LINUX — Archives and compression**

## **TAR**

```
# List archive contents
tar -tf archive.tar

# Extract TAR
tar -xf archive.tar

# Extract TAR.GZ
tar -xzf archive.tar.gz

# Extract TAR.BZ2
tar -xjf archive.tar.bz2

# Extract TAR.XZ
tar -xJf archive.tar.xz

# Create compressed archive
tar -czf archive.tar.gz practice/
```

Remember:

- `x` = extract
- `c` = create
- `t` = list
- `v` = verbose
- `f` = filename
- `z` = gzip
- `j` = bzip2
- `J` = xz

## **ZIP UNZIP 7Z RAR**

```
# List ZIP contents
unzip -l archive.zip

# Extract ZIP
unzip archive.zip -d extracted/

# Create ZIP
zip -r archive.zip practice/

# List 7z archive
7z l archive.7z

# Extract archive
7z x archive.7z

# Extract RAR
unrar x archive.rar
```

## **GZIP BZIP2 XZ**

```
gzip -dk file.gz

bzip2 -dk file.bz2

xz -dk file.xz

zcat file.gz
```

`-k` keeps the original compressed file.

## **ARCHIVE INSTALLATION**

```
sudo apt install zip unzip p7zip-full
```

For packages unavailable on your Kali version, use `apt search` to find their current package names.

Inspect unknown archives before extracting and use a dedicated working directory.

# **5. CRYPTOGRAPHY — Terminal tools**

## **BASE64**

```
# Encode text
printf 'hello' | base64

# Decode text
printf 'aGVsbG8=' | base64 -d

# Decode file
base64 -d encoded.txt

# Save decoded bytes
base64 -d encoded.txt > decoded.bin

# Encode file
base64 image.png > encoded.txt
```

## **BASE32**

```
printf 'hello' | base32

printf 'NBSWY3DP' | base32 -d
```

## **XXD — Hexadecimal inspection and conversion**

```
xxd mystery.bin

xxd -l 64 mystery.bin

xxd -s 32 -l 16 mystery.bin

xxd -p mystery.bin

printf '68656c6c6f' | xxd -r -p

xxd -b mystery.bin
```

| Option | Meaning                            |
| ------ | ---------------------------------- |
| `-p`   | Plain hexadecimal                  |
| `-r`   | Reverse hexadecimal representation |
| `-l`   | Number of bytes to display         |
| `-s`   | Starting offset                    |
| `-b`   | Binary representation              |
| `-c`   | Bytes per line                     |

## **HASH — MD5SUM SHA256SUM SHA1SUM**

```
md5sum sample.txt

sha1sum sample.txt

sha256sum sample.txt

sha512sum sample.txt

sha256sum sample.txt > checksum.txt

sha256sum -c checksum.txt

printf 'hello' | md5sum
```

Use `printf` or `echo -n` when hashing exact text. Ordinary `echo` usually adds a newline, which changes the hash.

## **OPENSSL — Cryptographic toolkit**

```
openssl version

openssl help

openssl list -cipher-algorithms

openssl list -digest-algorithms
```

Calculate hashes:

```
openssl dgst -md5 sample.txt

openssl dgst -sha256 sample.txt

openssl dgst -sha512 sample.txt
```

Inspect a provided public key:

```
openssl pkey -pubin -in public.pem -text -noout
```

Inspect a certificate:

```
openssl x509 -in certificate.pem -text -noout
```

Inspect certificate validity:

```
openssl x509 -in certificate.pem -noout -dates
```

Generate an educational random value:

```
openssl rand -hex 16
```

## **CRYPTO TOOL DIRECTORY**

| Tool         | Purpose                                         |
| ------------ | ----------------------------------------------- |
| CyberChef    | Encoding, decoding and data transformations     |
| dCode        | Classical cipher exploration                    |
| OpenSSL      | Cryptography, certificates and keys             |
| Python       | Mathematical calculations and data manipulation |
| SageMath     | Advanced number theory and algebra              |
| SymPy        | Symbolic mathematics                            |
| PyCryptodome | Cryptographic programming                       |
| gmpy2        | Large-integer arithmetic                        |

Resources:

[CyberChef](https://gchq.github.io/CyberChef/?utm_source=chatgpt.com)

[dCode](https://www.dcode.fr/?utm_source=chatgpt.com)

[CryptoHack](https://cryptohack.org/?utm_source=chatgpt.com)

# **6. DIGITAL FORENSICS — File analysis**

## **STRINGS**

Displays printable character sequences inside binary files.

```
strings mystery.bin

strings -n 8 mystery.bin

strings -t x mystery.bin

strings -e l mystery.bin

strings mystery.bin | less
```

| Option | Meaning                                 |
| ------ | --------------------------------------- |
| `-n 8` | Minimum eight characters                |
| `-t x` | Display hexadecimal offsets             |
| `-e l` | 16-bit little-endian character encoding |
| `-e b` | 16-bit big-endian character encoding    |

## **EXIFTOOL — Metadata analysis**

Installation:

```
sudo apt install libimage-exiftool-perl
```

Usage:

```
exiftool image.jpg

exiftool document.pdf

exiftool -a -u -g1 image.jpg

exiftool -FileType -ImageWidth -ImageHeight image.jpg

exiftool -Comment image.jpg
```

Useful metadata:

- Author and creator.
- Creation and modification dates.
- Software information.
- Image dimensions.
- Comments and descriptions.
- Camera information.
- Embedded thumbnails.

Only inspect files supplied for the challenge or that you're authorised to examine.

## **BINWALK — Embedded file identification**

Binwalk identifies embedded data and file signatures in binary files. Kali lists both its older and newer versions, so check which is installed.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.kali.org\&sz=32)

Kali Linux Tools+1



```
binwalk --help

binwalk mystery.bin
```

For Binwalk 3:

```
binwalk3 --help

binwalk3 mystery.bin
```

Package availability:

```
apt search binwalk
```

## **STAT — File information**

```
stat image.png

stat sample.txt
```

Displays file size, permissions, ownership and timestamps.

## **HEXDUMP — Inspect raw bytes**

```
hexdump -C mystery.bin

hexdump -C -n 128 mystery.bin
```

## **MAGIC BYTES FILE SIGNATURES**

| **File type**      | **Starting hex bytes**  |
| ------------------ | ----------------------- |
| PNG                | 89 50 4E 47 0D 0A 1A 0A |
| JPEG               | FF D8 FF                |
| GIF                | 47 49 46 38             |
| PDF                | 25 50 44 46             |
| ZIP                | 50 4B 03 04             |
| GZIP               | 1F 8B                   |
| 7-Zip              | 37 7A BC AF 27 1C       |
| RAR                | 52 61 72 21             |
| ELF                | 7F 45 4C 46             |
| Windows EXE        | 4D 5A                   |
| WAV / RIFF         | 52 49 46 46             |
| SQLite             | 53 51 4C 69 74 65       |
| BMP                | 42 4D                   |
| PCAP (one variant) | D4 C3 B2 A1             |
| PCAPNG             | 0A 0D 0D 0A             |

## **FILE CARVING AND RECOVERY TOOLS**

| Tool       | Purpose                             |
| ---------- | ----------------------------------- |
| Foremost   | Recover files based on signatures   |
| Scalpel    | Configurable file carving           |
| PhotoRec   | Recover files from storage images   |
| TestDisk   | Partition and filesystem recovery   |
| Autopsy    | Graphical digital forensic analysis |
| Sleuth Kit | Filesystem and disk-image analysis  |
| ewf-tools  | Work with forensic EWF images       |

For recovery exercises, always work on a copy of the supplied disk image and write recovered files to a separate directory.

# **7. DIGITAL FORENSICS — Disk images**

## **SLEUTH KIT**

Installation:

```
sudo apt install sleuthkit
```

Inspect a supplied disk image:

```
file disk.img

mmls disk.img
```

`mmls` displays the partition layout.

```
fsstat filesystem.img

fls filesystem.img
```

These examples assume a standalone filesystem image. Whole-disk images may require the correct partition offset.

| Tool    | Purpose                     |
| ------- | --------------------------- |
| mmls    | Partition layout            |
| fsstat  | Filesystem information      |
| fls     | File and directory listing  |
| istat   | Inode information           |
| icat    | Read file contents by inode |
| Autopsy | GUI forensic examination    |

## **SQLITE DATABASE**

Installation:

```
sudo apt install sqlite3
```

Open a supplied database read-only:

```
sqlite3 -readonly sample.db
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

Replace `example` with the relevant table name.

## **MEMORY FORENSICS — VOLATILITY 3**

Volatility 3 analyses captured memory images.

Common analysis categories include:

| Plugin           | Purpose                          |
| ---------------- | -------------------------------- |
| windows.info     | Operating system information     |
| windows.pslist   | Process list                     |
| windows.pstree   | Process hierarchy                |
| windows.dlllist  | Loaded libraries                 |
| windows.cmdline  | Process command-line information |
| windows.filescan | File objects                     |
| windows.netscan  | Network-related artefacts        |

Use the help command to check installed plugins:

```
vol --help
```

The executable may have a different name depending on installation.

# **8. STEGANOGRAPHY — Images and audio**

## **IMAGE STEGANOGRAPHY TOOL INDEX**

| Tool        | Purpose                            |
| ----------- | ---------------------------------- |
| ExifTool    | Metadata                           |
| Strings     | Printable embedded text            |
| Binwalk     | Embedded file signatures           |
| StegSolve   | Colour planes and image inspection |
| zsteg       | PNG/BMP steganography analysis     |
| Steghide    | Steganographic containers          |
| ImageMagick | Image processing                   |
| pngcheck    | PNG structure validation           |
| GIMP        | Image layers and channels          |
| QRencode    | Create QR codes                    |
| ZBar        | Read QR codes and barcodes         |

## **IMAGEMAGICK**

```
sudo apt install imagemagick
```

Inspect an image:

```
identify image.png

identify -verbose image.png
```

Separate colour channels into new files:

```
convert image.png -channel R -separate red.png

convert image.png -channel G -separate green.png

convert image.png -channel B -separate blue.png
```

Convert an image to grayscale:

```
convert image.png -colorspace Gray gray.png
```

ImageMagick 7 may use `magick` instead of `convert`.

## **PNGCHECK**

```
sudo apt install pngcheck

pngcheck -v image.png
```

PNG chunk reference:

| Chunk | Purpose            |
| ----- | ------------------ |
| IHDR  | Image header       |
| IDAT  | Image data         |
| IEND  | End of image       |
| tEXt  | Text metadata      |
| zTXt  | Compressed text    |
| iTXt  | International text |
| PLTE  | Colour palette     |

## **QR CODE — ZBARIMG**

```
sudo apt install zbar-tools

zbarimg qrcode.png
```

## **AUDIO FORENSICS**

| Tool             | Purpose                             |
| ---------------- | ----------------------------------- |
| Audacity         | Waveform and spectrogram inspection |
| Sonic Visualiser | Audio frequency analysis            |
| FFmpeg           | Audio/video conversion              |
| SoX              | Sound processing                    |
| FFprobe          | Media metadata                      |

```
sudo apt install audacity ffmpeg sox
```

Inspect audio:

```
ffprobe audio.wav

soxi audio.wav
```

Create a spectrogram:

```
sox audio.wav -n spectrogram -o spectrogram.png
```

[Como usar o software de gravação Audacidade | Um guia abrangente](https://images.openai.com/static-rsc-4/KfoOwJMUsh34YiByLgqp-QXt4XHF59q77uh6LTmeYfHx0k6u7ZIi8CSqLjWs1hFJLoAEmmvyRvLvqjD8-kwgjm19TbyJ5ar_kD7JfcrM2fDBhDZc8D4JpaC_i2lB2aNWeO5DpIWOFJ-8dM78ylWFSQyAekOO0rT2YW5RdQIHqXc?purpose=inline)

**Waveform**

Amplitude against time.

[Magnet Virtual Summit'24 | Kairos' Blog](https://images.openai.com/static-rsc-4/kifwrXYCnCK7hNFOigeIIAMA80ulbQy5KW4Wzm089qn4OgUNpdkJYSOE94oFT_HMif-s4Ccpm4LVGLVitrjm4kv8sugUVqhFf1iqpflRK2rXyrZ7eY0Cc2zOn8h_y4FAsockxdBGCuACdjlHrVhKd-AjbwxFi7oyrwt6ReSoY_s?purpose=inline)

**Spectrogram**

Frequency against time.

In Audacity, open an audio file and change the track display from Waveform to Spectrogram to visualise frequency patterns.

# **9. NETWORK FORENSICS — PCAP Wireshark**

## **WIRESHARK TSHARK**

```
sudo apt install wireshark tshark
```

Open a provided capture:

```
wireshark capture.pcapng
```

Read packet summaries:

```
tshark -r capture.pcapng
```

Display capture statistics:

```
capinfos capture.pcapng
```

## **WIRESHARK DISPLAY FILTERS**

| Filter                        | Displays            |
| ----------------------------- | ------------------- |
| `http`                        | HTTP packets        |
| `dns`                         | DNS packets         |
| `tcp`                         | TCP packets         |
| `udp`                         | UDP packets         |
| `icmp`                        | ICMP packets        |
| `tls`                         | TLS packets         |
| `arp`                         | ARP packets         |
| `tcp.port == 80`              | TCP port 80         |
| `dns.flags.response == 0`     | DNS queries         |
| `http.request`                | HTTP requests       |
| `http.response`               | HTTP responses      |
| `tcp.analysis.retransmission` | TCP retransmissions |

Apply display filters to the offline capture file.

```
tshark -r capture.pcapng -Y dns

tshark -r capture.pcapng -Y http

tshark -r capture.pcapng -q -z io,phs
```

## **NETWORK PORT REFERENCE**

| Port  | Protocol/service |
| ----- | ---------------- |
| 20/21 | FTP              |
| 22    | SSH              |
| 23    | Telnet           |
| 25    | SMTP             |
| 53    | DNS              |
| 67/68 | DHCP             |
| 80    | HTTP             |
| 110   | POP3             |
| 123   | NTP              |
| 143   | IMAP             |
| 161   | SNMP             |
| 389   | LDAP             |
| 443   | HTTPS            |
| 445   | SMB              |
| 993   | IMAPS            |
| 3306  | MySQL            |
| 3389  | RDP              |
| 5432  | PostgreSQL       |
| 8080  | Alternative HTTP |

# **10. NETWORKING — SSH NETCAT terminal connections**

These were specifically mentioned in your screening instructions.

## **SSH — Secure Shell**

```
ssh username@hostname
```

Connect using a specified port:

```
ssh -p 2222 username@hostname
```

Connect using a supplied identity file:

```
ssh -i supplied_key username@hostname
```

Exit a session:

```
exit
```

Use only the server and credentials provided by the organisers. Verify unexpected host-key warnings rather than disabling verification.

## **NC — NETCAT**

Netcat establishes simple TCP connections and reads or writes data through them.

Check installation:

```
nc -h
```

Install the OpenBSD version if needed:

```
sudo apt install netcat-openbsd
```

For a competition-provided challenge service:

```
nc hostname port
```

A connection might display an interactive mathematical puzzle, menu or text prompt. Follow the provided instructions.

Press `Ctrl+C` to terminate the connection.

## **SCP — Secure file transfer**

```
scp notes.txt username@hostname:~/
```

Only transfer files where permitted by the competition.

## **LOCAL NETWORK INFORMATION**

```
ip addr

ip route

hostname

hostname -I

ss -tuln
```

| Tool       | Purpose                    |
| ---------- | -------------------------- |
| `ip addr`  | Local interface addresses  |
| `ip route` | Routing information        |
| `ss`       | Local socket information   |
| `ping`     | Basic connectivity         |
| `dig`      | DNS information            |
| `nslookup` | DNS queries                |
| `ssh`      | Secure remote shell        |
| `nc`       | Simple network connections |

# **11. WEB SECURITY — HTTP, HTML and JSON tools**

## **CURL**

Curl is a command-line HTTP client.

Examples using a local development website:

```
curl http://localhost:8000

curl -I http://localhost:8000

curl -i http://localhost:8000

curl -L http://localhost:8000

curl -o page.html http://localhost:8000
```

| Option | Purpose                         |
| ------ | ------------------------------- |
| `-I`   | Response headers only           |
| `-i`   | Include response headers        |
| `-L`   | Follow redirects                |
| `-o`   | Save response to file           |
| `-v`   | Detailed connection information |
| `-s`   | Silent output                   |

## **HTTP METHODS**

| Method  | Purpose                                  |
| ------- | ---------------------------------------- |
| GET     | Retrieve resource                        |
| POST    | Submit data                              |
| PUT     | Replace resource                         |
| PATCH   | Partially update resource                |
| DELETE  | Delete resource                          |
| HEAD    | Retrieve headers                         |
| OPTIONS | Discover supported communication options |

## **HTTP STATUS CODES**

| Code | Meaning                 |
| ---- | ----------------------- |
| 200  | OK                      |
| 201  | Created                 |
| 204  | No Content              |
| 301  | Permanent redirect      |
| 302  | Found                   |
| 303  | See Other               |
| 307  | Temporary redirect      |
| 308  | Permanent redirect      |
| 400  | Bad Request             |
| 401  | Authentication required |
| 403  | Forbidden               |
| 404  | Not Found               |
| 405  | Method Not Allowed      |
| 429  | Too Many Requests       |
| 500  | Internal Server Error   |
| 502  | Bad Gateway             |
| 503  | Service Unavailable     |

## **BROWSER DEVELOPER TOOLS**

Open using `F12` or `Ctrl+Shift+I`.

[Browser Developer Tools | NUS Hackers Wiki](https://images.openai.com/static-rsc-4/pve7rMro7iXjX_erpuF3fXng7muSab7xtbmvFCKvNOvo6aGNYbHNH1XtVWOaLndv_jwcciqFUN56bcPHJIgwLQ_9x4RaNI8Js8Ja6o3AtPETIKzqQffnZpHmW7bx36k-VxIAwMq2B21YsVUOrENQ-FknKwPVAMJIwsYWkAKWcq8?purpose=inline)

| Tab       | Purpose                           |
| --------- | --------------------------------- |
| Inspector | HTML and DOM structure            |
| Console   | JavaScript messages and errors    |
| Network   | HTTP requests and responses       |
| Storage   | Cookies and local browser storage |
| Debugger  | JavaScript source                 |
| Sources   | Loaded code and resources         |

## **JQ — JSON**

```
sudo apt install jq
```

```
jq . data.json

jq '.name' data.json

jq '.items[]' data.json

jq -r '.message' data.json

jq 'keys' data.json
```

Python alternative:

```
python3 -m json.tool data.json
```

## **WEB SECURITY CONCEPTS**

| Keyword        | Meaning                                      |
| -------------- | -------------------------------------------- |
| SQL Injection  | Unsafe handling of database query input      |
| XSS            | Untrusted data interpreted as browser script |
| CSRF           | Unwanted authenticated requests              |
| SSRF           | Server making unintended requests            |
| IDOR           | Missing object-level access controls         |
| LFI            | Unsafe local file inclusion                  |
| RFI            | Unsafe remote file inclusion                 |
| SSTI           | Untrusted template expressions               |
| XXE            | Unsafe XML external entity processing        |
| Path traversal | Unsafe handling of filesystem paths          |
| JWT            | Token containing claims                      |
| CORS           | Browser cross-origin access policy           |
| CSP            | Browser content security policy              |
| Session        | State associated with a user's interaction   |
| Cookie         | Browser-stored HTTP state                    |

Tools to recognise:

| Tool                 | Purpose                                 |
| -------------------- | --------------------------------------- |
| Burp Suite Community | Inspect HTTP traffic in authorised labs |
| OWASP ZAP            | Web application security testing        |
| Postman              | API request development                 |
| Curl                 | Terminal HTTP requests                  |
| Firefox DevTools     | Browser-side analysis                   |
| jq                   | JSON processing                         |
| CyberChef            | Data transformations                    |

# **12. REVERSE ENGINEERING — RE tools**

## **REVERSE ENGINEERING TOOL INDEX**

| Tool       | File or application type        |
| ---------- | ------------------------------- |
| Ghidra     | Native executable decompilation |
| IDA Free   | Disassembly and analysis        |
| Cutter     | Graphical binary analysis       |
| Radare2    | Binary inspection               |
| GDB        | Native executable debugging     |
| objdump    | Binary disassembly              |
| readelf    | ELF information                 |
| nm         | Symbol tables                   |
| JADX       | Android APK/DEX decompilation   |
| Apktool    | Android application resources   |
| ILSpy      | .NET assemblies                 |
| dnSpyEx    | .NET analysis                   |
| JD-GUI     | Java bytecode                   |
| Python dis | Python bytecode                 |

## **GHIDRA**

```
sudo apt install ghidra
```

Launch:

```
ghidra
```

[The work | DSC](https://images.openai.com/static-rsc-4/D2Ehq9tclyQM8QC9rkmFQ0e08v2LBLO8VdvE6LyQolfwSqG7-DCcuJ-rYFJoOHdtMo2FWajc3HCDq2VH21NmxdsKlf8Cgk1zRVbocnjMnN8h785H6woFpwSLUvYGuoKEd4xeDpL5gvYWZyTG_F3za4CEGQYsGrgc0C1lLqEXd5I?purpose=inline)

For a supplied educational executable:

1. Create a new non-shared project.
2. Import the executable.
3. Open CodeBrowser.
4. Allow automatic analysis.
5. Inspect the Functions list.
6. Select a function to view disassembly and decompiled pseudocode.

Common interface sections:

| Panel           | Purpose                        |
| --------------- | ------------------------------ |
| Symbol Tree     | Functions, imports and exports |
| Listing         | Assembly instructions          |
| Decompiler      | C-like pseudocode              |
| Defined Strings | Recognised strings             |
| Function Graph  | Control flow                   |

Decompiler output is reconstructed pseudocode, not necessarily the original source code.

## **READELF — ELF inspection**

```
readelf -h program

readelf -S program

readelf -l program

readelf -s program
```

| Option | Meaning         |
| ------ | --------------- |
| `-h`   | ELF header      |
| `-S`   | Section headers |
| `-l`   | Program headers |
| `-s`   | Symbol table    |
| `-d`   | Dynamic section |

## **OBJDUMP**

```
objdump -f program

objdump -h program

objdump -d program

objdump -d -M intel program
```

## **NM**

```
nm program

nm -D program
```

Inspect symbol names when available. A stripped executable may contain few ordinary symbols.

## **GDB — Debugger**

For a harmless executable you compiled yourself:

```
gdb ./hello
```

Inside GDB:

```
help
list
break main
run
next
step
print variable
backtrace
continue
quit
```

| Command      | Meaning                  |
| ------------ | ------------------------ |
| `break main` | Set breakpoint at main   |
| `run`        | Start program            |
| `next`       | Execute next source line |
| `step`       | Step into function       |
| `print`      | Display expression       |
| `backtrace`  | Display call stack       |
| `continue`   | Resume execution         |
| `quit`       | Exit debugger            |

Do not execute unknown binaries directly on your host computer.

## **ASSEMBLY REFERENCE — x86-64**

| Instruction | Meaning                    |
| ----------- | -------------------------- |
| MOV         | Copy data                  |
| LEA         | Calculate address          |
| ADD         | Addition                   |
| SUB         | Subtraction                |
| XOR         | Exclusive OR               |
| AND         | Bitwise AND                |
| OR          | Bitwise OR                 |
| CMP         | Compare                    |
| TEST        | Bitwise test               |
| JMP         | Unconditional jump         |
| JE / JZ     | Jump if equal/zero         |
| JNE / JNZ   | Jump if not equal/not zero |
| CALL        | Call function              |
| RET         | Return                     |
| PUSH        | Push onto stack            |
| POP         | Pop from stack             |
| NOP         | No operation               |
| SHL         | Left shift                 |
| SHR         | Logical right shift        |

Common registers:

| Register | Typical purpose               |
| -------- | ----------------------------- |
| RAX      | General purpose, return value |
| RBX      | General purpose               |
| RCX      | General purpose               |
| RDX      | General purpose               |
| RSP      | Stack pointer                 |
| RBP      | Frame/base pointer            |
| RIP      | Instruction pointer           |
| RFLAGS   | Processor flags               |

## **ANDROID APK**

```
file application.apk

unzip -l application.apk

jadx-gui application.apk
```

APK files are ZIP-based application packages. JADX can reconstruct Java-like source from DEX bytecode.

# **13. PWN — Binary analysis fundamentals**

## **BINARY ANALYSIS TOOLS**

| Tool     | Purpose                                       |
| -------- | --------------------------------------------- |
| GDB      | Inspect program execution                     |
| GEF      | GDB interface and analysis enhancement        |
| pwndbg   | Debugging visualisation                       |
| pwntools | Python tools for binary challenge development |
| Checksec | Inspect executable protections                |
| Ghidra   | Static binary analysis                        |
| readelf  | ELF structure                                 |
| objdump  | Disassembly                                   |

## **BINARY PROTECTIONS**

| Protection   | Purpose                                          |
| ------------ | ------------------------------------------------ |
| NX           | Prevent execution in non-executable memory       |
| ASLR         | Randomise memory layout                          |
| PIE          | Allow executable relocation                      |
| Stack canary | Detect certain stack corruption                  |
| RELRO        | Protect relocation-related data                  |
| Fortify      | Additional checks for selected library functions |

## **MEMORY LAYOUT**

## **ENDIANNESS**

Little-endian stores the least significant byte first.

Big-endian stores the most significant byte first.

```
import structn = 0x12345678print(struct.pack("<I", n).hex())print(struct.pack(">I", n).hex())
```

Output:

```
78563412
12345678
```

## **BINARY CONCEPTS**

| Keyword            | Meaning                                        |
| ------------------ | ---------------------------------------------- |
| Buffer overflow    | Writing outside an allocated buffer            |
| Integer overflow   | Arithmetic exceeds representable range         |
| Use after free     | Accessing previously released memory           |
| Double free        | Releasing an allocation twice                  |
| Format string bug  | Untrusted data used as formatting instructions |
| Segmentation fault | Invalid memory access                          |
| Heap               | Dynamically allocated memory                   |
| Stack              | Function-call and local storage region         |
| Calling convention | Rules for function arguments and returns       |
| GOT                | Global Offset Table                            |
| PLT                | Procedure Linkage Table                        |

# **14. OSINT — Public information analysis**

Use only public challenge material and avoid collecting private information about real people.

| Tool            | Purpose                                |
| --------------- | -------------------------------------- |
| Google Lens     | Reverse image identification           |
| TinEye          | Reverse image searching                |
| Google Maps     | Geographical context                   |
| Google Earth    | Satellite imagery                      |
| OpenStreetMap   | Map features                           |
| ExifTool        | Supplied image metadata                |
| Wayback Machine | Archived public webpages               |
| SunCalc         | Sun position and shadow interpretation |

## **COORDINATE FORMATS**

Decimal degrees:

```
Latitude: 1.3521
Longitude: 103.8198
```

Degrees, minutes, seconds:

\\[ DD=D+\frac{M}{60}+\frac{S}{3600} \\]

South and west coordinates are negative.

## **GEOGRAPHICAL CLUES**

| Clue                   | What it can indicate       |
| ---------------------- | -------------------------- |
| Road markings          | Country or road system     |
| Language               | Region                     |
| Architecture           | Regional building patterns |
| Public transport signs | City or network            |
| Mountain shapes        | Terrain                    |
| Public landmarks       | Possible location          |
| Vegetation             | Climate                    |
| Street names           | Local area                 |

Corroborate multiple clues rather than relying on just one.

# **15. MISC — Python, Git and other useful tools**

## **PYTHON FILE OPERATIONS**

```
# Read textwith open("notes.txt", "r") as f:    text = f.read()print(text)# Read raw byteswith open("sample.bin", "rb") as f:    data = f.read()print(data.hex())# Write a new output filewith open("output.bin", "wb") as f:    f.write(data)
```

## **PYTHON REGEX**

```
import retext = "Item 123 costs 45 dollars"print(re.findall(r"\d+", text))
```

## **PYTHON JSON**

```
import jsonwith open("data.json") as f:    data = json.load(f)print(data)
```

## **GIT**

```
git status

git log

git log --oneline

git show HEAD

git diff

git branch

git remote -v
```

To inspect the history of a supplied Git repository:

```
git log --all --oneline

git log --stat
```

## **NANO VIM — Text editors**

```
nano notes.txt

vim notes.txt
```

Nano shortcuts:

| Shortcut | Action   |
| -------- | -------- |
| Ctrl+O   | Save     |
| Ctrl+X   | Exit     |
| Ctrl+W   | Search   |
| Ctrl+K   | Cut line |
| Ctrl+U   | Paste    |

Vim shortcuts:

| Command | Action              |
| ------- | ------------------- |
| `i`     | Insert mode         |
| Esc     | Normal mode         |
| `:w`    | Save                |
| `:q`    | Exit                |
| `:wq`   | Save and exit       |
| `:q!`   | Exit without saving |
| `/text` | Search              |

## **PDF DOCUMENT ANALYSIS**

```
sudo apt install poppler-utils
```

```
pdfinfo document.pdf

pdftotext document.pdf output.txt

pdfimages -list document.pdf
```

## **DISK SPACE SYSTEM INFORMATION**

```
df -h

du -sh .

du -h --max-depth=1 .

free -h

uname -a

whoami

id

ps aux
```

## **FILE PERMISSIONS**

```
ls -l notes.txt

chmod 600 notes.txt

chmod 644 notes.txt
```

| Permission  | Value |
| ----------- | ----- |
| Read (r)    | 4     |
| Write (w)   | 2     |
| Execute (x) | 1     |

`600` means owner can read/write; group and others have no permissions.

`644` means owner can read/write; group and others can read.

`755` means owner has all permissions; group and others can read/execute.

# **16. MASTER TOOL INSTALLATION REFERENCE**

Don't install everything before the screening. Check which tools already exist.

| Category            | Package or tool                    |
| ------------------- | ---------------------------------- |
| Basic utilities     | `file`, `coreutils`, `grep`, `sed` |
| Hex inspection      | `xxd`                              |
| Archives            | `zip`, `unzip`, `p7zip-full`       |
| Cryptography        | `openssl`                          |
| Metadata            | `libimage-exiftool-perl`           |
| Binary inspection   | `binutils`                         |
| Image analysis      | `imagemagick`, `pngcheck`          |
| QR codes            | `zbar-tools`                       |
| Audio               | `audacity`, `ffmpeg`, `sox`        |
| Disk forensics      | `sleuthkit`                        |
| Database            | `sqlite3`                          |
| Packet analysis     | `wireshark`, `tshark`              |
| Network connections | `netcat-openbsd`, `openssh-client` |
| HTTP/JSON           | `curl`, `jq`                       |
| Reverse engineering | `ghidra`, `gdb`                    |
| PDF analysis        | `poppler-utils`                    |
| Programming         | `python3`, `python3-venv`          |
| Version control     | `git`                              |

Kali's official tool catalogue contains many additional packages and individual usage documentation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.kali.org\&sz=32)

Kali Linux Tools+1



**Official references:**

- [Kali Linux complete tools catalogue](https://www.kali.org/tools/all-tools/?utm_source=chatgpt.com)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/?utm_source=chatgpt.com)
- [Debian shell command reference](https://wiki.debian.org/ShellCommands?utm_source=chatgpt.com)
- [Python documentation](https://docs.python.org/3/?utm_source=chatgpt.com)

# **17. FINAL CTRL+F — Which tool should I use?**

| Challenge file or clue      | Tool to start with     |
| --------------------------- | ---------------------- |
| Unknown file                | `file`                 |
| Hidden files                | `ls -la`               |
| Many directories            | `find`                 |
| Large text file             | `less`, `grep`         |
| Binary text                 | `strings`              |
| Hexadecimal data            | `xxd`                  |
| Encoded text                | `base64`, CyberChef    |
| ZIP archive                 | `unzip`                |
| TAR archive                 | `tar`                  |
| Image metadata              | `exiftool`             |
| PNG structure               | `pngcheck`             |
| Embedded data               | `binwalk`              |
| Audio                       | Audacity               |
| Frequency patterns          | Spectrogram            |
| QR code                     | `zbarimg`              |
| Disk image                  | Sleuth Kit, Autopsy    |
| Memory dump                 | Volatility             |
| SQLite database             | `sqlite3`              |
| Packet capture              | Wireshark              |
| HTTP response               | Curl, DevTools         |
| JSON                        | `jq`                   |
| ELF executable              | `readelf`, Ghidra      |
| Windows executable          | Ghidra                 |
| Android APK                 | JADX                   |
| Debugging own executable    | GDB                    |
| Certificate                 | OpenSSL                |
| Cryptographic maths         | Python, SageMath       |
| Remote challenge connection | `nc`, `ssh`            |
| PDF document                | `pdfinfo`, `pdftotext` |
| Git repository              | `git log`              |
| File integrity              | `sha256sum`            |

# **18. MOST IMPORTANT COMMANDS **

```
ls -lah
pwd
cd ..
find . -type f
file *
cat notes.txt
less notes.txt
grep -in "text" notes.txt
strings mystery.bin
xxd mystery.bin
exiftool image.png
base64 -d encoded.txt
tar -xf archive.tar
unzip archive.zip
sha256sum sample.txt
openssl help
python3
nc -h
ssh -h
man grep
```
