
rZK

# resonanceZK

**Zero\-knowledge proofs for private state across changing representations\.**

HyperMorphic ResonanceZK is a single\-file research prototype by **shaun Paul**\. It lets a verifier check that a hidden asset serial and quantity agree across multiple representations, even as their radix, prime field, and bit layout change\.

The demo moves one private asset through three simulated chains and back to the first\. The round trip rotates the public bit frame by seven positions\. The asset’s serial and quantity stay the same, and the verifier can audit the full transfer history\.

## Quick start

Use Python 3\.10 or newer, libsodium 1\.0\.18 or newer with Ristretto255 support, and the Python `cryptography` package\. On Debian or Ubuntu, run these commands from the directory containing [ResonanceZK\.py](ResonanceZK.py)\.

```bash
sudo apt install libsodium-dev python3-venv
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "cryptography>=41"
```

```bash
python ResonanceZK.py demo
python ResonanceZK.py test
python ResonanceZK.py bench --rounds 7
```

`demo` runs the three\-chain transfer and audit\. `test` checks the representation algebra and route planner, exercises 38 rejection cases, and verifies that only one of three concurrent spends can settle\. `bench` compares fixed, conventional adaptive, and rZK modes\.

## How it works

|Simulated chain|Digit radix|Application field order|
|---------------|----------:|----------------------:|
|A              |16         |31                     |
|B              |256        |769                    |
|C              |65,536     |65,537                 |

1. **Encode\.** The wallet rotates each private 32\-bit word by the current frame, splits it into digits, and maps each digit into the chosen prime field\. The decoder inverts this map and recovers the original words\.
2. **Prove\.** The wallet commits to the representation digits with Pedersen commitments in a shared Ristretto255 proof group\. One set of commitments to hidden bits links all views\. A joint Schnorr\-style proof checks the digit relations and knowledge of the current owner’s key\.
3. **Settle\.** The verifier checks the signed source note, the destination\-bound proof, and the live and spent sets\. The simulator consumes the source note, signs the destination note, and records a hash\-linked history\.

The planner selects geometries from public workload requirements\. It minimizes the number of committed digits plus a fixed charge per geometry switch\. The public frame records the accumulated rotations along the route\.

## Research result

For the implemented digit map $d \\mapsto ad \\bmod p$, let $u\_j = &#40;2^j a&#41; \\bmod p$ for the $k$ input bits\. Under the bounds in the script, the canonical residue is an affine function of those bits over the proof field exactly when $\\sum\_j u\_j < p$\. This condition guarantees that every weighted bit sum is already in the canonical range\. The proof can then check the digit with a linear relation without a private modular reduction\.

[ResonanceZK\.py](ResonanceZK.py) contains the derivation and exhaustive checks for the catalogue\. Historical novelty remains open\.

## Benchmark

Example run with 12 intermediate jobs on Linux x86\-64, Python 3\.12\.16, libsodium 1\.0\.18, and cryptography 50\.0\.0\. Times are medians across seven measured rounds\. Build time includes wallet packet construction\. Verification includes source authentication\.

|Mode                 |Build   |Verify  |Proof   |Full packet|
|---------------------|-------:|-------:|-------:|----------:|
|Fixed workspace      |56.23 ms|61.02 ms|15,040 B|22,001 B   |
|Conventional adaptive|40.95 ms|78.81 ms|11,968 B|15,857 B   |
|ResonanceZK transport|41.73 ms|77.99 ms|11,968 B|15,857 B   |

rZK produced a **20\.4% smaller proof** than the fixed workspace in this run\. The fixed workspace verified faster, with repeated calculations cached in all three modes\. When the wallet retains the original witness, the conventional adaptive encoder can reproduce the same packet byte for byte using the same random inputs\.

## Security model

This is an unaudited prototype for local experiments with simulated assets\. Finality and spend tracking rely on a trusted in\-memory simulator\. The issuer sees the witness at minting, and recipients receive openings through an assumed private handoff\. Public keys, note references, and routes are linkable\. Commitment binding and key security rely on hard discrete logarithms\. The proof uses fresh randomness and Fiat–Shamir in the random\-oracle model\. The Python implementation has timing and memory limitations\.
