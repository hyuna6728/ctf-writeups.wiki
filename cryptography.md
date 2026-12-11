

| What you see                 | Search keyword  |
| ---------------------------- | --------------- |
| `aGVsbG8=`                   | BASE64          |
| `NBSWY3DP`                   | BASE32          |
| `68656c6c6f`                 | HEX             |
| `104 101 108`                | ASCII           |
| `01001000`                   | BINARY          |
| `%20%41%42`                  | URL ENCODING    |
| Dots and dashes              | MORSE           |
| Shifted alphabet             | CAESAR          |
| Reversed alphabet            | ATBASH          |
| Repeating alphabet key       | VIGENERE        |
| Rearranged letters           | TRANSPOSITION   |
| `^` operator                 | XOR             |
| `p, q, n, e, d, c`           | RSA             |
| `g, p, A, B`                 | DIFFIE HELLMAN  |
| `iv, key, ciphertext`        | AES CBC         |
| `nonce, counter`             | AES CTR         |
| `nonce, tag`                 | AES GCM         |
| Repeating ciphertext blocks  | ECB             |
| 32 hexadecimal characters    | MD5             |
| 40 hexadecimal characters    | SHA1            |
| 64 hexadecimal characters    | SHA256          |
| 128 hexadecimal characters   | SHA512          |
| `random.seed()`              | PRNG            |
| `y² = x³ + ax + b`           | ECC             |
| `r, s, k`                    | ECDSA           |
| Matrices, basis vectors      | LATTICE         |
| Polynomial shares            | SHAMIR          |
| Three dot-separated segments | JWT             |
| `.pem`, `.crt`, `.pub`       | PEM CERTIFICATE |
| `\x41\x42\x43`               | BYTES           |

.

# **1. Python essentials**

## **PYTHON BYTES STRING INTEGER CONVERSION**

```
# String to bytess = "hello"b = s.encode()# Bytes to stringprint(b.decode())# Bytes to hexprint(b.hex())# Hex to bytesprint(bytes.fromhex("68656c6c6f"))# Character to integerprint(ord("A"))  # 65# Integer to characterprint(chr(65))   # A# Bytes to big integern = int.from_bytes(b, "big")print(n)# Big integer to bytesprint(n.to_bytes((n.bit_length()+7)//8, "big"))# Reverse stringprint(s[::-1])# Reverse bytesprint(b[::-1])
```

## **PYTHON OPERATORS**

| Operator | Meaning                 |
| -------- | ----------------------- |
| `**`     | Exponentiation          |
| `^`      | XOR                     |
| `%`      | Modulo                  |
| `//`     | Integer division        |
| `/`      | Floating-point division |
| `&`      | Bitwise AND             |
| `\\|`    | Bitwise OR              |
| `~`      | Bitwise NOT             |
| `<<`     | Left shift              |
| `>>`     | Right shift             |

**Never confuse&#x20;**`^`**&#x20;with exponentiation.**

## **PYTHON COMMON ERRORS**

| Error                 | Meaning                                      |
| --------------------- | -------------------------------------------- |
| `UnicodeDecodeError`  | Bytes might not represent valid text         |
| `Incorrect padding`   | Encoding padding may be missing or invalid   |
| `ValueError`          | Invalid conversion or mathematical operation |
| `OverflowError`       | Number exceeds supported conversion size     |
| `ModuleNotFoundError` | Python library isn't installed               |
| `TypeError`           | Incorrect data type                          |

# **2. Encoding**

## **BASE64 BASE32 BASE85 HEX**

```
import base64print(base64.b64decode("aGVsbG8="))print(base64.b32decode("NBSWY3DP"))print(base64.b64encode(b"hello"))print(base64.b85encode(b"hello"))print(base64.a85encode(b"hello"))print(bytes.fromhex("68656c6c6f"))
```

### **BASE64 URLSAFE PADDING**

URL-safe Base64 uses `-` and `_` instead of `+` and `/`.

```
import base64s = "aGVsbG8"s += "=" * (-len(s) % 4)print(base64.urlsafe_b64decode(s))
```

## **ASCII DECIMAL OCTAL BINARY**

```
# Decimal ASCIInums = [104, 101, 108, 108, 111]print("".join(chr(x) for x in nums))# Binary ASCIIs = "01101000 01101001"print("".join(chr(int(x, 2)) for x in s.split()))# Octalprint(chr(int("141", 8)))# Hexprint(chr(int("41", 16)))
```

## **URL ENCODING PERCENT ENCODING**

```
from urllib.parse import unquoteprint(unquote("hello%20world"))
```

## **HTML ENTITIES**

```
import htmlprint(html.unescape("&#72;&#105;"))
```

## **UNICODE ESCAPES**

```
s = r"\u0048\u0069"print(s.encode().decode("unicode_escape"))
```

## **ASCII REFERENCE**

| Character   | Decimal | Hex |
| ----------- | ------- | --- |
| Space       | 32      | 20  |
| 0           | 48      | 30  |
| 9           | 57      | 39  |
| A           | 65      | 41  |
| Z           | 90      | 5A  |
| a           | 97      | 61  |
| z           | 122     | 7A  |
| Left brace  | 123     | 7B  |
| Right brace | 125     | 7D  |
| `_`         | 95      | 5F  |

# **3. Classical ciphers**

## **CAESAR ROT ROT13 SHIFT**

Encryption:

\\[ C=(P+k)\bmod26 \\]

Decryption:

\\[ P=(C-k)\bmod26 \\]

```
def caesar(text, shift):    result = ""    for c in text:        if "a" <= c <= "z":            result += chr((ord(c)-97+shift)%26+97)        elif "A" <= c <= "Z":            result += chr((ord(c)-65+shift)%26+65)        else:            result += c    return resultprint(caesar("HELLO", 3))print(caesar("KHOOR", -3))
```

ROT13:

```
import codecsprint(codecs.decode("uryyb", "rot_13"))
```

## **ATBASH**

```
ABCDEFGHIJKLMNOPQRSTUVWXYZ
ZYXWVUTSRQPONMLKJIHGFEDCBA
```

```
import stringtable = str.maketrans(    string.ascii_uppercase,    string.ascii_uppercase[::-1])print("SVOOL".translate(table))
```

## **VIGENERE REPEATING KEY**

Example:

```
Plaintext: ATTACKATDAWN
Key:       LEMONLEMONLE
Cipher:    LXFOPVEFRNHR
```

Formulas:

\\[ C_i=(P_i+K_i)\bmod26 \\]

\\[ P_i=(C_i-K_i)\bmod26 \\]

A=0, B=1, C=2, ..., Z=25.

## **AFFINE CIPHER**

\\[ E(x)=(ax+b)\bmod26 \\]

\\[ D(x)=a^{-1}(x-b)\bmod26 \\]

The multiplicative key \\(a\\) must be coprime with 26.

## **SUBSTITUTION FREQUENCY ANALYSIS**

English letter frequency approximation:

```
ETAOINSHRDLCUMWFGYPBVKJXQZ
```

```
from collections import Countertext = "HELLO WORLD"print(Counter(text).most_common())
```

Common English letter pairs: TH, HE, IN, ER, AN, RE.

Common triples: THE, AND, ING.

## **TRANSPOSITION RAIL FENCE COLUMNAR**

Transposition rearranges letters without changing their identities.

Rail Fence arranges letters in a zigzag.

Columnar transposition writes text into rows and reads columns in a specified order.

## **POLYBIUS SQUARE**

Typically combines I and J.

|   | 1 | 2 | 3 | 4   | 5 |
| - | - | - | - | --- | - |
| 1 | A | B | C | D   | E |
| 2 | F | G | H | I/J | K |
| 3 | L | M | N | O   | P |
| 4 | Q | R | S | T   | U |
| 5 | V | W | X | Y   | Z |

Example: `23 15 31 31 34` represents HELLO.

## **BACON CIPHER**

Represent letters using groups of five A/B symbols.

Some variants use 24 letters, combining I/J and U/V. Others use 26 letters.

## **MORSE CODE**

```
A .-     B -...   C -.-.   D -..
E .      F ..-.   G --.    H ....
I ..     J .---   K -.-    L .-..
M --     N -.     O ---    P .--.
Q --.-   R .-.    S ...    T -
U ..-    V ...-   W .--    X -..-
Y -.--   Z --..

0 -----  1 .----  2 ..---  3 ...--
4 ....-  5 .....  6 -....  7 --...
8 ---..  9 ----.
```

## **OTHER CLASSICAL CIPHERS**

| Keyword     | Description                                     |
| ----------- | ----------------------------------------------- |
| Playfair    | Encrypts pairs of letters using a grid          |
| Hill cipher | Uses matrix multiplication modulo 26            |
| Beaufort    | Vigenère-related substitution                   |
| Autokey     | Uses message text to extend the key             |
| Pigpen      | Geometric symbols represent letters             |
| Book cipher | References words or letters in a document       |
| Bifid       | Combines Polybius coordinates and transposition |
| ADFGX       | Coordinate substitution and transposition       |
| Enigma      | Rotor-based historical encryption               |

# **4. XOR**

## **XOR FUNDAMENTALS**

```
0 XOR 0 = 0
0 XOR 1 = 1
1 XOR 0 = 1
1 XOR 1 = 0
```

\\[ A\oplus B\oplus B=A \\]

\\[ A\oplus A=0 \\]

\\[ A\oplus0=A \\]

## **XOR PYTHON EXAMPLE**

```
print(10 ^ 7)  # 13print(13 ^ 7)  # 10
```

XOR two equal-length byte strings:

```
def xor(a, b):    return bytes(x ^ y for x, y in zip(a, b))message = b"hello"key = b"12345"encrypted = xor(message, key)decrypted = xor(encrypted, key)print(decrypted)
```

Note: `zip()` stops at the shortest input.

## **XOR ONE TIME PAD OTP**

A one-time pad requires a truly random secret key as long as the plaintext, used exactly once.

Reusing a pad destroys its intended security guarantees.

# **5. Number theory and mathematics**

## **MODULO MODULAR ARITHMETIC**

```
17 % 5      # 229 % 26     # 3-3 % 26     # 23
```

Congruence:

\\[ a\equiv b\pmod n \\]

Means a and b have the same remainder modulo n.

## **GCD COPRIME LCM**

```
from math import gcd, lcmprint(gcd(12, 18))  # 6print(lcm(12, 18))  # 36
```

Coprime means GCD = 1.

## **MODULAR INVERSE INVMOD**

```
print(pow(3, -1, 11))  # 4
```

Because:

\\[ 3(4)=12\equiv1\pmod{11} \\]

An inverse exists only when:

\\[ \gcd(a,n)=1 \\]

Python's three-argument `pow()` supports modular inverses from Python 3.8 onward.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.python.org\&sz=32)

Python 3.15.3 documentation



## **MODULAR EXPONENTIATION POWMOD**

```
print(pow(5, 3, 13))  # 8
```

Use `pow(a,b,n)` instead of computing `a**b % n` for large exponents.

## **EXTENDED EUCLIDEAN ALGORITHM**

Finds integers x and y satisfying:

\\[ ax+by=\gcd(a,b) \\]

Used in modular inverses, number theory and public-key cryptography.

## **EULER TOTIENT PHI**

For prime p:

\\[ \phi(p)=p-1 \\]

For two distinct primes p and q:

\\[ \phi(pq)=(p-1)(q-1) \\]

For prime powers:

\\[ \phi(p^k)=p^{k-1}(p-1) \\]

## **FERMAT LITTLE THEOREM**

For prime p and a not divisible by p:

\\[ a^{p-1}\equiv1\pmod p \\]

## **EULER THEOREM**

For coprime a and n:

\\[ a^{\phi(n)}\equiv1\pmod n \\]

## **CHINESE REMAINDER THEOREM CRT**

Combines congruences with pairwise coprime moduli.

Example:

\\[ x\equiv2\pmod3 \\]

\\[ x\equiv3\pmod5 \\]

Solution:

\\[ x\equiv8\pmod{15} \\]

## **INTEGER ROOT SQUARE ROOT**

```
from math import isqrtprint(isqrt(81))   # 9print(isqrt(90))   # 9n = 81print(isqrt(n)**2 == n)
```

Avoid ordinary floating-point square roots for very large cryptographic integers.

## **DISCRETE LOGARITHM DLP**

Given:

\\[ h=g^x\bmod p \\]

The discrete logarithm problem asks for x.

This mathematical difficulty underlies Diffie–Hellman and related cryptosystems.

# **6. RSA**

## **RSA VARIABLES**

| Symbol | Meaning            |
| ------ | ------------------ |
| p      | First prime        |
| q      | Second prime       |
| n      | Modulus            |
| e      | Public exponent    |
| d      | Private exponent   |
| m      | Plaintext integer  |
| c      | Ciphertext integer |
| phi    | Euler totient      |

## **RSA FORMULAS**

\\[ n=pq \\]

\\[ \phi=(p-1)(q-1) \\]

\\[ d=e^{-1}\bmod\phi \\]

\\[ c=m^e\bmod n \\]

\\[ m=c^d\bmod n \\]

## **RSA COMPLETE TOY EXAMPLE**

```
# Educational example using tiny primesp = 61q = 53e = 17n = p * qphi = (p - 1) * (q - 1)d = pow(e, -1, phi)m = 65c = pow(m, e, n)recovered = pow(c, d, n)print("Public key:", n, e)print("Private exponent:", d)print("Ciphertext:", c)print("Plaintext:", recovered)
```

Expected output:

```
Public key: 3233 17
Private exponent: 2753
Ciphertext: 2790
Plaintext: 65
```

## **RSA ADVANCED CONCEPT INDEX**

| Keyword              | Mathematical or security concept              |
| -------------------- | --------------------------------------------- |
| Small modulus        | Integer factorisation difficulty              |
| Close primes         | Difference-of-squares factorisation           |
| Fermat factorisation | Representation as a difference of squares     |
| Shared prime         | Independent key generation failure            |
| Common modulus       | Problems with reusing RSA moduli              |
| Low exponent         | Importance of secure padding                  |
| Håstad broadcast     | Systems of modular equations                  |
| Wiener               | Continued fractions and private exponent size |
| Coppersmith          | Small roots of modular polynomials            |
| Partial key exposure | Security impact of leaking key information    |
| Multiprime RSA       | RSA modulus with more than two primes         |
| OAEP                 | Randomised RSA encryption padding             |
| PSS                  | RSA signature padding                         |
| Textbook RSA         | Mathematical RSA without secure padding       |

Remember: textbook RSA is educational. Real applications require secure padding, large properly generated keys and established cryptographic libraries.

# **7. AES and symmetric encryption**

## **AES KEY LENGTH BLOCK SIZE**

| Property       | Value    |
| -------------- | -------- |
| Block size     | 16 bytes |
| AES-128 key    | 16 bytes |
| AES-192 key    | 24 bytes |
| AES-256 key    | 32 bytes |
| AES-128 rounds | 10       |
| AES-192 rounds | 12       |
| AES-256 rounds | 14       |

## **AES MODES**

| Mode | Full name             | Important property                            |
| ---- | --------------------- | --------------------------------------------- |
| ECB  | Electronic Codebook   | Identical blocks produce identical ciphertext |
| CBC  | Cipher Block Chaining | Previous ciphertext influences next block     |
| CTR  | Counter               | Generates a keystream using counters          |
| OFB  | Output Feedback       | Stream-like operation                         |
| CFB  | Cipher Feedback       | Uses encrypted feedback                       |
| GCM  | Galois/Counter Mode   | Authenticated encryption                      |
| CCM  | Counter with CBC-MAC  | Authenticated encryption                      |

## **AES ECB CBC CTR GCM FORMULAS**

ECB:

\\[ C_i=E_K(P_i) \\]

CBC:

\\[ C_i=E_K(P_i\oplus C\_{i-1}) \\]

CTR:

\\[ C_i=P_i\oplus E_K(\text{counter}\_i) \\]

GCM combines counter-mode encryption with authentication.

## **PKCS7 PADDING**

If the block size is 16 and the message is 5 bytes, append 11 bytes each containing `0x0b`.

```
def pad(data, block_size=16):    n = block_size - len(data) % block_size    return data + bytes([n]) * nprint(pad(b"hello").hex())
```

Valid PKCS#7 padding always adds at least one byte.

## **AES INTERNAL OPERATIONS**

- SubBytes — nonlinear substitution.
- ShiftRows — rearranges rows.
- MixColumns — mixes column values.
- AddRoundKey — combines state and round key.
- Key schedule — derives round keys.

## **SYMMETRIC CRYPTOGRAPHY ADVANCED CONCEPTS**

| Keyword                    | Concept                                             |
| -------------------------- | --------------------------------------------------- |
| Padding oracle             | Error behaviour revealing information about padding |
| Bit flipping               | Malleability in unauthenticated encryption          |
| Nonce reuse                | Repeating a value required to be unique             |
| Known plaintext            | Some original message content is known              |
| Chosen plaintext           | Messages can be selected for encryption             |
| Chosen ciphertext          | Ciphertexts can be selected for decryption          |
| Differential cryptanalysis | Studies differences between inputs and outputs      |
| Linear cryptanalysis       | Studies statistical linear approximations           |

Authenticated encryption such as AES-GCM helps protect against unauthorised ciphertext modification when used correctly.

# **8. Hashes**

## **HASH IDENTIFICATION**

| Algorithm | Bits | Hex length |
| --------- | ---- | ---------- |
| MD5       | 128  | 32         |
| SHA1      | 160  | 40         |
| SHA224    | 224  | 56         |
| SHA256    | 256  | 64         |
| SHA384    | 384  | 96         |
| SHA512    | 512  | 128        |
| SHA3-256  | 256  | 64         |
| CRC32     | 32   | 8          |

CRC32 is a checksum, not a secure cryptographic hash.

## **HASHLIB PYTHON**

```
import hashlibdata = b"hello"print(hashlib.md5(data).hexdigest())print(hashlib.sha1(data).hexdigest())print(hashlib.sha256(data).hexdigest())print(hashlib.sha512(data).hexdigest())print(hashlib.sha3_256(data).hexdigest())
```

## **HASH SECURITY PROPERTIES**

| Keyword          | Meaning                                                                  |
| ---------------- | ------------------------------------------------------------------------ |
| Preimage         | Find an input corresponding to a digest                                  |
| Second preimage  | Find another input matching a given input's digest                       |
| Collision        | Two different inputs produce the same digest                             |
| Birthday bound   | Collision search scales roughly as \\(2^{n/2}\\) for an ideal n-bit hash |
| Avalanche effect | Small input change substantially changes output                          |
| Length extension | Property affecting certain hash constructions                            |

## **HMAC**

Hash-based Message Authentication Code.

```
import hmacimport hashlibtag = hmac.new(    b"example-key",    b"hello",    hashlib.sha256).hexdigest()print(tag)
```

Provides keyed message integrity and authentication, not confidentiality.

## **PASSWORD HASHING KDF**

| Algorithm | Purpose                                  |
| --------- | ---------------------------------------- |
| Argon2id  | Modern memory-hard password hashing      |
| bcrypt    | Password hashing                         |
| scrypt    | Memory-hard key derivation               |
| PBKDF2    | Iterative key derivation                 |
| HKDF      | Deriving keys from input keying material |

Salt: unique random value, typically stored alongside password hashes.

Pepper: secret value stored separately.

# **9. Diffie–Hellman**

## **DH KEY EXCHANGE FORMULA**

Public parameters: prime p and generator g.

Alice chooses private a:

\\[ A=g^a\bmod p \\]

Bob chooses private b:

\\[ B=g^b\bmod p \\]

Shared secret:

\\[ S=B^a\bmod p=A^b\bmod p \\]

## **DH TOY PYTHON EXAMPLE**

```
p = 23g = 5a = 6b = 15A = pow(g, a, p)B = pow(g, b, p)secret_a = pow(B, a, p)secret_b = pow(A, b, p)print(A, B)print(secret_a, secret_b)
```

Both shared secrets equal 2.

## **DIFFIE HELLMAN ADVANCED KEYWORDS**

| Keyword        | Concept                                                |
| -------------- | ------------------------------------------------------ |
| DLP            | Discrete logarithm problem                             |
| CDH            | Computational Diffie–Hellman problem                   |
| DDH            | Decisional Diffie–Hellman problem                      |
| Group order    | Number of elements in the group                        |
| Generator      | Element that generates a group or subgroup             |
| Pohlig–Hellman | Discrete logarithms in groups with smooth orders       |
| BSGS           | Time-memory tradeoff for discrete logarithms           |
| Pollard rho    | Randomised group-search technique                      |
| Authentication | Ensures exchange participants are who they claim to be |

# **10. Elliptic curves ECC ECDSA ECDH**

Curve equation:

\\[ y^2=x^3+ax+b\pmod p \\]

Point notation:

```
P = (x, y)
Q = (x2, y2)
G = generator point
O = point at infinity
```

## **ECC FUNDAMENTALS**

| Keyword               | Meaning                                   |
| --------------------- | ----------------------------------------- |
| Point addition        | Group operation on curve points           |
| Point doubling        | Adding a point to itself                  |
| Scalar multiplication | Repeated addition of a point              |
| Point at infinity     | Identity element                          |
| Generator G           | Base point                                |
| Private key d         | Secret scalar                             |
| Public key Q          | dG                                        |
| ECDLP                 | Elliptic curve discrete logarithm problem |

## **ECDH**

Alice's public point:

\\[ A=aG \\]

Bob's public point:

\\[ B=bG \\]

Shared point:

\\[ aB=bA=abG \\]

## **ECDSA SIGNATURES**

ECDSA is a digital signature scheme.

Common variables:

- `d`: private signing key.
- `k`: per-signature secret nonce.
- `z`: message hash representative.
- `r, s`: signature components.

ECDSA depends critically on securely generated signing nonces.

## **ADVANCED ECC INDEX**

| Keyword          | Meaning                                        |
| ---------------- | ---------------------------------------------- |
| Curve order      | Number of points on the curve                  |
| Cofactor         | Ratio of curve order to subgroup order         |
| Invalid curve    | Missing validation of curve points             |
| Anomalous curve  | Curve whose point count equals field size      |
| Smart's theorem  | Mathematical result involving anomalous curves |
| Pairing          | Map involving elliptic curve groups            |
| Montgomery curve | Alternative curve representation               |
| Edwards curve    | Alternative curve representation               |
| Curve25519       | Curve used in modern cryptography              |
| X25519           | Key agreement                                  |
| Ed25519          | Digital signatures                             |

# **11. Randomness PRNG RNG**

## **PYTHON RANDOM VS SECRETS**

```
import randomimport secrets# Simulationprint(random.randint(0, 100))# Security-sensitive randomnessprint(secrets.randbelow(100))print(secrets.token_hex(16))
```

## **RANDOMNESS KEYWORDS**

| Keyword          | Meaning                                           |
| ---------------- | ------------------------------------------------- |
| Seed             | Initialisation input                              |
| State            | Internal information determining generator output |
| Entropy          | Measure of unpredictability                       |
| Mersenne Twister | General-purpose PRNG used by Python random        |
| MT19937          | Particular Mersenne Twister implementation        |
| LCG              | Linear congruential generator                     |
| CSPRNG           | Cryptographically secure PRNG                     |
| Nonce            | Value intended for one-time use                   |
| IV               | Initialisation vector                             |

## **LCG FORMULA**

\\[ X\_{i+1}=(aX_i+c)\bmod m \\]

LCGs are useful for studying deterministic sequences but are unsuitable for generating cryptographic secrets.

# **12. JWT JSON WEB TOKEN**

A typical signed JWT has three parts:

```
HEADER.PAYLOAD.SIGNATURE
```

Header and payload normally use Base64URL encoding.

Encoding does not make the payload secret.

| Algorithm | Meaning                           |
| --------- | --------------------------------- |
| HS256     | HMAC with SHA256                  |
| HS512     | HMAC with SHA512                  |
| RS256     | RSA signature with SHA256         |
| ES256     | ECDSA signature with SHA256       |
| EdDSA     | Edwards-curve signature algorithm |

Common claims:

| Claim | Meaning          |
| ----- | ---------------- |
| sub   | Subject          |
| iss   | Issuer           |
| aud   | Audience         |
| exp   | Expiration       |
| nbf   | Not before       |
| iat   | Issued at        |
| jti   | Token identifier |

Important: decoding a JWT is not the same as verifying its signature. A secure application must verify the signature, allowed algorithm and relevant claims.

# **13. Shamir secret sharing**

## **SHAMIR POLYNOMIAL INTERPOLATION**

A secret is represented as the constant term of a polynomial.

Example:

\\[ f(x)=7+3x+2x^2\pmod{17} \\]

The secret is 7.

Shares are points on this polynomial.

A degree-2 polynomial requires three distinct points for reconstruction.

## **LAGRANGE INTERPOLATION**

\\[ f(x)=\sum_i y_iL_i(x) \\]

Where:

\\[ L_i(x)=\prod\_{j\ne i}\frac{x-x_j}{x_i-x_j} \\]

In finite fields, division is performed using modular inverses.

# **14. Lattices and advanced mathematics**

## **LATTICE LLL SVP CVP**

A lattice consists of integer combinations of basis vectors.

| Keyword               | Meaning                                                |
| --------------------- | ------------------------------------------------------ |
| Basis                 | Vectors generating a lattice                           |
| LLL                   | Lenstra–Lenstra–Lovász basis reduction                 |
| BKZ                   | Blockwise lattice reduction                            |
| SVP                   | Shortest Vector Problem                                |
| CVP                   | Closest Vector Problem                                 |
| LWE                   | Learning With Errors                                   |
| Ring-LWE              | Polynomial-ring version of LWE                         |
| SIS                   | Short Integer Solution problem                         |
| Hidden Number Problem | Recovering hidden values from mathematical constraints |
| Coppersmith           | Small roots of modular polynomials                     |

## **FINITE FIELD GF**

`GF(p)` denotes a finite field containing p elements when p is prime.

`GF(2^8)` is important in AES.

Finite field arithmetic is different from ordinary integer arithmetic.

## **POLYNOMIAL RING**

Expressions involving powers of an unknown variable with coefficients in a specified ring.

Important concepts:

- Polynomial multiplication.
- Modular polynomials.
- Polynomial roots.
- Irreducible polynomials.
- Polynomial interpolation.

# **15. Other cryptography algorithms**

| Algorithm         | Type                              |
| ----------------- | --------------------------------- |
| DES               | Legacy symmetric block cipher     |
| 3DES              | Legacy symmetric encryption       |
| RC4               | Legacy stream cipher              |
| ChaCha20          | Modern stream cipher              |
| Poly1305          | Message authentication            |
| ChaCha20-Poly1305 | Authenticated encryption          |
| Blowfish          | Symmetric block cipher            |
| Twofish           | Symmetric block cipher            |
| ElGamal           | Public-key cryptosystem           |
| RSA               | Public-key cryptosystem           |
| Paillier          | Additively homomorphic encryption |
| DSA               | Digital signatures                |
| ECDSA             | Elliptic curve signatures         |
| ML-KEM            | Post-quantum key encapsulation    |
| ML-DSA            | Post-quantum digital signatures   |

## **ADVANCED CRYPTOGRAPHY CONCEPTS**

| Keyword                       | Meaning                                                         |
| ----------------------------- | --------------------------------------------------------------- |
| Zero knowledge                | Prove knowledge without revealing the secret                    |
| Homomorphic encryption        | Compute over encrypted information                              |
| Secure multiparty computation | Joint computation without exposing private inputs               |
| Commitment scheme             | Commit to a value and reveal it later                           |
| Blind signatures              | Sign a message without seeing its original contents             |
| Threshold cryptography        | Distribute operations among multiple participants               |
| Isogeny                       | Structure-preserving map between elliptic curves                |
| Side channel                  | Unintended information leakage through implementation behaviour |
| Post-quantum                  | Cryptography designed to resist quantum attacks                 |

# **16. Kali Linux quick reference**

## **FILE INSPECTION**

```
file challenge.txt

cat challenge.txt

head challenge.txt

tail challenge.txt

wc -c challenge.txt

xxd challenge.bin

strings challenge.bin

hexdump -C challenge.bin
```

## **ENCODING COMMANDS**

```
echo -n 'hello' | base64

echo 'aGVsbG8=' | base64 -d

echo '68656c6c6f' | xxd -r -p

echo 'uryyb' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

## **HASH COMMANDS**

```
md5sum challenge.txt

sha1sum challenge.txt

sha256sum challenge.txt

sha512sum challenge.txt
```

## **PYTHON TERMINAL**

```
python3
```

Run a script:

```
python3 solve.py
```

One-line calculation:

```
python3 -c "print(pow(3,-1,11))"
```

Check installed Python libraries:

```
python3 -m pip list
```

# **17. Cryptography libraries**

| Library        | Use                                   |
| -------------- | ------------------------------------- |
| `math`         | GCD, LCM, integer square roots        |
| `base64`       | Encoding and decoding                 |
| `binascii`     | Binary conversions                    |
| `hashlib`      | Hashing                               |
| `hmac`         | Message authentication                |
| `secrets`      | Secure randomness                     |
| `collections`  | Frequency counting                    |
| `itertools`    | Iterator operations                   |
| `struct`       | Binary data packing                   |
| `sympy`        | Symbolic mathematics                  |
| `Crypto`       | PyCryptodome cryptographic algorithms |
| `cryptography` | Cryptographic operations              |
| `gmpy2`        | Large integer arithmetic              |
| SageMath       | Advanced mathematical computation     |

The first ten are included in Python's standard library.

Don't assume third-party packages are installed in the competition VM.

# **18. General mathematical Python template**

```
from math import gcd, lcm, isqrtfrom collections import Counterimport base64import hashlibimport binasciidef bytes_to_int(data):    return int.from_bytes(data, "big")def int_to_bytes(n):    return n.to_bytes(        max(1, (n.bit_length()+7)//8),        "big"    )def modular_inverse(a, n):    return pow(a, -1, n)def modular_power(a, b, n):    return pow(a, b, n)def xor_bytes(a, b):    return bytes(x ^ y for x, y in zip(a, b))def is_square(n):    return n >= 0 and isqrt(n)**2 == n
```

# **19. Practice resources**

https://www.google.com/s2/favicons?domain=https://cryptohack.org\&sz=32)

Courses



| Resource                                                                                  | Purpose                         |
| ----------------------------------------------------------------------------------------- | ------------------------------- |
| [CryptoHack](https://cryptohack.org/courses/?utm_source=chatgpt.com)                      | Structured cryptography courses |
| [Python documentation](https://docs.python.org/3/?utm_source=chatgpt.com)                 | Python syntax and libraries     |
| [SageMath documentation](https://doc.sagemath.org/?utm_source=chatgpt.com)                | Advanced mathematics            |
| [PyCryptodome documentation](https://pycryptodome.readthedocs.io/?utm_source=chatgpt.com) | Cryptographic APIs              |
