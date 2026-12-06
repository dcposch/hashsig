# hashsig.org

A guide to stateless signatures built from hashes and block ciphers, for Bitcoin and Ethereum engineers.

| Scheme | What to know |
| --- | --- |
| [SLH-DSA](https://doi.org/10.6028/NIST.FIPS.205) | NIST standardized this SPHINCS+ variant. A verifier follows hash chains and Merkle paths. |
| [leanSPHINCS](https://sphincs.art/) | A research design that trades signature size against signing work and the number of signatures a key can safely issue. |
| [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md) | A Bitcoin proposal. Its stateless path tunes SLH-DSA parameters to reduce signature size and verification cost. |
| [FAEST](https://faest.info/) | A NIST candidate. The signer proves knowledge of a secret satisfying an AES relation. |
| [NAEST](https://delvingbitcoin.org/t/3139) | Nested AES lets a watch-only wallet derive fresh addresses. A second proposed construction supports stealth payments. |
| [BAEST](https://github.com/dcposch/baest) | A Bitcoin experiment with SHA256 and AES. It moves part of signing before the transaction is known. |

*Stateful footnote.* [XMSS](https://www.rfc-editor.org/rfc/rfc8391) and [stateful SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md#on-managing-state) require a fresh leaf for each signature.
Restoring yesterday’s wallet can reuse a leaf and enable a forgery.
That makes them risky defaults for account keys shared across devices or restored from backup.
