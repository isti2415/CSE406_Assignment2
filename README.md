# AES from scratch

Pure-Python AES for CS509 (Cryptography and Network Security). No `pycryptodome`, no `cryptography`, nothing external. The S-box, key schedule, GF(2^8) arithmetic and the four round transformations are all written out by hand. Works for 128/192/256-bit keys.

## What's here

- `AES.ipynb` — the same code split into cells with explanation of the algorithm step by step.

## Setup

```
python3 -m venv venv
source venv/bin/activate        
venv\Scripts\activate # For windows
pip install -r requirements.txt
```

To leave the environment later: `deactivate`.

## Running it

Notebook:

```
jupyter notebook AES.ipynb
```

(or just open it in VS Code / JupyterLab if that's what you use.)

## Checks

The three official FIPS-197 vectors — one per key size — are verified on every run; see `selftest()`. The S-box isn't pasted in as a table. It's generated from the multiplicative inverse in GF(2^8) plus the affine transform, then compared against the standard values so you can see it comes out right.

## On the mode

The multi-block demo uses ECB with PKCS#7 padding because it maps directly onto the block cipher and keeps things readable. ECB shouldn't be used for real data: identical plaintext blocks encrypt to identical ciphertext blocks, so it leaks structure. CBC or CTR fixes that.
