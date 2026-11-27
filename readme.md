# Szomolya Cipher Postcards

My transcriptions and decipherments of **45 Hungarian postcards** from the Szomolya series, mainly dating to 1915–1916. Nearly all of the correspondence is from Árpád to Margitka.

**Originals:** 
- [DECODE — 45 records matching “Mezőkövesd”](https://de-crypt.org/decrypt-web/RecordsList?cmd=search&search=Mez%C5%91k%C3%B6vesd&searchtype=) 
- [Crypto Postcards](https://www.cryptopostcards.com/#series=szomolya) (Tobias Schrödel, owner of the postcards; “Szomolya” series).

## Cipher and recovered alphabet

The postcards use a monoalphabetic substitution cipher: Hungarian letters are replaced by digits, often with punctuation. The position of punctuation matters (`1:` ≠ `:1`; `1·` ≠ `·1`). Here `·` denotes a raised handwritten dot. Hungarian multigraphs such as **GY** and **SZ** are encoded as individual units. The tricky part: Not all letters from the hungarian alphabet are used.

| Cipher | Letter | Cipher | Letter |
|---|---|---|---|
| `1:` | E | `8,` | T |
| `1.` | A | `0` | Ó |
| `8` | M | `3,` | R |
| `3` | D | `6,` | N |
| `7` | K | `5,` | L |
| `7,` | S | `1·` | Á |
| `1` | I | `2.` | É |
| `5` | H | `3.` | V |
| `4.` | GY | `7.` | SZ |
| `1,` | B | `4,` | G |
| `0,` | Ö | `9` | P |
| `·1` | U | `4` | F |
| `6` | J | `9,` | Z |
| `2,` | CS | `6.` | NY |
| `5.` | LY | `2` | C |
| `:1` | Ü |  |  |

## Example — [Szomolya 22 / DECODE 3333](postcards/szomolya-22.md)

**Ciphertext (first four lines):**

```text
2.31:7,81.3,4,18,71·8!
2.3,8,1:7,18,1:5,1:7 504. 3,09,1·8,05,
807,8,71.98,1.8 1:4.5,1.908, 81:5.1,1:6,
1.9,8,13,61. 504. 13,8,6,1:78,1:7 1:4.
[...]
```

**Hungarian decipherment (same passage):**

```text
ÉDESMARGITKÁM!
ÉRTESITELEKHÓGYRÓZÁTÓL
MÓSTKAPTAMEGYLAPÓTMELYBEN
AZTIRJAHÓGYIRTNEKTEKEGY
[...]
```

Translation: “My dear Margitka! I am writing to let you know that I have just received a postcard from Róza. In it, she writes that she sent you a letter …” [the complete transcription, decipherment and English and German translations are archived here](postcards/szomolya-22.md).

## Article and citation

A separate article will describe the cryptanalysis and technical methodology. **Article link: to be added upon publication.**

[DECODE database](https://de-crypt.org/decrypt-web/RecordsList): Héder & Megyesi, *The DECODE Database of Historical Ciphers and Keys: Version 2*, HistoCrypt 2022.
