
# **1. Python scripting cheatsheet**

## **Read files**

```
# Read textdata = open("file.txt").read()# Read binarydata = open("file.bin", "rb").read()# Read individual lineslines = open("file.txt").read().splitlines()# Write binary outputopen("output.bin", "wb").write(data)
```

## **Strings**

```
s = "Hello World"s[::-1]              # Reverses.lower()            # Lowercases.upper()            # Uppercases.strip()            # Remove surrounding whitespaces.split()            # Split by whitespaces.split(",")         # Split by commas.replace("a", "b")  # Replace characterss[0:5]               # First five characterss[::2]               # Every second characters[1::2]              # Every second character from index 1
```

## **Lists and loops**

```
nums = [65, 66, 67]for n in nums:    print(chr(n))for i in range(len(nums)):    print(i, nums[i])print("".join(chr(n) for n in nums))
```

## **Convert data types**

```
int("ff", 16)int("1010", 2)int("77", 8)hex(255)bin(255)oct(255)ord("A")chr(65)bytes([65, 66, 67])list(b"ABC")int.from_bytes(b"ABC", "big")
```

## **Regular expressions — REGEX**

```
import retext = open("file.txt").read()# Find numbersprint(re.findall(r"\d+", text))# Find hexadecimal charactersprint(re.findall(r"[0-9a-fA-F]+", text))# Find text between bracesprint(re.findall(r"\{[^}]+\}", text))# Find email-shaped textprint(re.findall(r"[\w.-]+@[\w.-]+\.\w+", text))
```

## **Frequency analysis**

```
from collections import Counterdata = open("file.txt").read()print(Counter(data))print(Counter(data).most_common(10))
```

## **Mathematical operations**

```
from math import gcd, lcm, isqrtprint(gcd(12, 18))print(lcm(12, 18))print(isqrt(81))print(pow(3, -1, 11))print(pow(5, 3, 13))
```

## **Binary packing and unpacking**

```
import structstruct.pack("<I", 123)struct.pack("<Q", 123)struct.unpack("<I", b"\x01\x00\x00\x00")
```

| Format | Meaning       |
| ------ | ------------- |
| `<`    | Little-endian |
| `>`    | Big-endian    |
| `B`    | 1 byte        |
| `H`    | 2 bytes       |
| `I`    | 4 bytes       |
| `Q`    | 8 bytes       |

# **2. Reverse engineering — understanding C pseudocode**

Ghidra may display variables and functions with strange names. Don't let that intimidate you.

| Ghidra output  | Meaning                      |
| -------------- | ---------------------------- |
| `FUN_00401000` | Unnamed function             |
| `DAT_00402000` | Data at a memory address     |
| `local_28`     | Local variable               |
| `param_1`      | First function parameter     |
| `undefined4`   | Unknown four-byte data type  |
| `undefined8`   | Unknown eight-byte data type |
| `char *`       | Pointer to character data    |
| `&variable`    | Address of variable          |
| `*pointer`     | Value at pointed-to address  |
| `0x20`         | Hexadecimal number 32        |

## **Common C functions**

| Function         | Purpose                    |
| ---------------- | -------------------------- |
| `strcmp(a,b)`    | Compare two strings        |
| `strncmp(a,b,n)` | Compare up to n characters |
| `memcmp(a,b,n)`  | Compare bytes              |
| `strlen(s)`      | String length              |
| `strcpy(a,b)`    | Copy string                |
| `memcpy(a,b,n)`  | Copy bytes                 |
| `puts(s)`        | Print string               |
| `printf()`       | Formatted output           |
| `scanf()`        | Formatted input            |
| `malloc()`       | Allocate memory            |
| `free()`         | Release memory             |
| `atoi()`         | Convert string to integer  |
| `fopen()`        | Open file                  |
| `fread()`        | Read file                  |
| `fwrite()`       | Write file                 |

**IMPORTANT:** `strcmp()` and `memcmp()` return **0 when the compared values are equal**.

## **C to Python translation**

C:

```
for (i = 0; i < 10; i++) {
    printf("%d", i);
}
```

Python:

```
for i in range(10):    print(i)
```

C:

```
if (strcmp(input, "hello") == 0) {
    puts("Correct");
}
```

Python:

```
if input == "hello":    print("Correct")
```

## **Common hexadecimal values**

| Hex      | Decimal |
| -------- | ------- |
| `0x8`    | 8       |
| `0x10`   | 16      |
| `0x20`   | 32      |
| `0x40`   | 64      |
| `0x80`   | 128     |
| `0xff`   | 255     |
| `0x100`  | 256     |
| `0x400`  | 1024    |
| `0x1000` | 4096    |

# **3. Miscellaneous CTF puzzles**

## **Brainfuck**

Recognise strings containing these eight characters:

```
+ - < > [ ] . ,
```

| Symbol | Operation              |
| ------ | ---------------------- |
| `+`    | Increment current cell |
| `-`    | Decrement current cell |
| `>`    | Move pointer right     |
| `<`    | Move pointer left      |
| `.`    | Output character       |
| `,`    | Read input             |
| `[`    | Start loop             |
| `]`    | End loop               |

Other esoteric languages include Ook, Whitespace, Befunge, Malbolge and Piet.

## **Unusual encodings**

| Encoding           | Recognition clue                                    |
| ------------------ | --------------------------------------------------- |
| Base58             | Alphanumeric, excludes several ambiguous characters |
| Base85             | Dense printable punctuation                         |
| Base32             | Often uppercase A–Z and digits 2–7                  |
| Braille            | Raised-dot patterns                                 |
| Bacon              | Groups of five A/B symbols                          |
| Morse              | Dots and dashes                                     |
| Tap code           | Groups of taps                                      |
| NATO alphabet      | Alpha, Bravo, Charlie                               |
| URL encoding       | `%XX` sequences                                     |
| Quoted-printable   | `=XX` sequences                                     |
| Zero-width Unicode | Apparently invisible characters                     |
| Roman numerals     | I, V, X, L, C, D, M                                 |

## **Inspect invisible characters**

```
cat -A file.txt
xxd file.txt
od -c file.txt
```

Python:

```
text = open("file.txt").read()for c in text:    print(repr(c), hex(ord(c)))
```

Common invisible characters:

| Unicode | Character             |
| ------- | --------------------- |
| U+200B  | Zero-width space      |
| U+200C  | Zero-width non-joiner |
| U+200D  | Zero-width joiner     |
| U+FEFF  | Byte order mark       |
| U+0020  | Space                 |
| U+0009  | Tab                   |

# **4. Web fundamentals**

## **Cookies, sessions and authentication**

| Keyword        | Meaning                                             |
| -------------- | --------------------------------------------------- |
| Cookie         | Small browser-stored value                          |
| Session        | Server-associated user state                        |
| Session ID     | Identifier linking a request to a session           |
| JWT            | Token containing claims                             |
| Authentication | Establishing identity                               |
| Authorisation  | Determining permitted actions                       |
| HttpOnly       | Restricts JavaScript access to cookies              |
| Secure         | Restricts cookie transmission to secure connections |
| SameSite       | Controls certain cross-site cookie transmission     |
| CORS           | Controls cross-origin browser access                |
| CSP            | Restricts permitted webpage resources and scripts   |

## **JavaScript recognition**

```
atob("aGVsbG8=")
btoa("hello")

String.fromCharCode(65, 66, 67)

"hello".split("").reverse().join("")

parseInt("ff", 16)
```

| Function               | Purpose                |
| ---------------------- | ---------------------- |
| `atob()`               | Base64 decode          |
| `btoa()`               | Base64 encode          |
| `charCodeAt()`         | Character code         |
| `fromCharCode()`       | Code to character      |
| `JSON.parse()`         | Parse JSON             |
| `JSON.stringify()`     | Convert object to JSON |
| `decodeURIComponent()` | URL decode             |

## **PHP recognition**

| Function          | Purpose                |
| ----------------- | ---------------------- |
| `base64_decode()` | Base64 decoding        |
| `hex2bin()`       | Hexadecimal conversion |
| `bin2hex()`       | Bytes to hexadecimal   |
| `strrev()`        | Reverse string         |
| `md5()`           | MD5 hashing            |
| `sha1()`          | SHA-1 hashing          |
| `strlen()`        | String length          |
| `substr()`        | Extract substring      |
| `json_decode()`   | Parse JSON             |

# **5. SQL — database analysis**

Use these on supplied challenge databases or your own local database.

```
sudo apt install sqlite3
sqlite3 -readonly challenge.db
```

```
.tables
.schema
.headers on
.mode column
```

Basic queries:

```
SELECT * FROM users;

SELECT name FROM users;

SELECT * FROM users WHERE id = 1;

SELECT * FROM users ORDER BY name;

SELECT COUNT(*) FROM users;

SELECT DISTINCT name FROM users;

SELECT * FROM users LIMIT 10;

SELECT * FROM users WHERE name LIKE '%abc%';
```

## **SQL terminology**

| Keyword  | Meaning                    |
| -------- | -------------------------- |
| SELECT   | Retrieve records           |
| WHERE    | Filter records             |
| ORDER BY | Sort results               |
| GROUP BY | Group results              |
| JOIN     | Combine related tables     |
| UNION    | Combine query results      |
| LIMIT    | Restrict number of results |
| COUNT    | Count records              |
| DISTINCT | Remove duplicate results   |
| NULL     | Missing or unknown value   |

# **6. Bash scripting**

## **Variables**

```
name="hello"
echo "$name"
```

## **Loops**

```
for i in {1..10}; do
    echo "$i"
done
```

Inspect each text file:

```
for f in *.txt; do
    echo "$f"
    file "$f"
done
```

## **Process file line by line**

```
while IFS= read -r line; do
    echo "$line"
done < data.txt
```

## **Command substitution**

```
result=$(cat file.txt)
echo "$result"
```

## **Useful shortcuts**

| Shortcut | Purpose                |
| -------- | ---------------------- |
| Ctrl+C   | Stop running command   |
| Ctrl+L   | Clear terminal         |
| Ctrl+R   | Search command history |
| Ctrl+A   | Beginning of line      |
| Ctrl+E   | End of line            |
| Ctrl+U   | Delete before cursor   |
| Tab      | Autocomplete           |
| Up arrow | Previous command       |

