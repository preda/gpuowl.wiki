GpuOwl can generate and verify PRP-Proofs that are persisted in a file. To enable proof generation/verification by other software beyond GpuOwl, here is the spec of the proof file format.

|Proof file|
|----------|
|Header (one line of ASCII text)|
|Residues (binary)|

## The Header
The header is one line of ASCII text ended with a single *newline* (\n) character. Example header:
```
PRProof 1 2000003 7 0x40634d5034c43e53
```
The header consists of a series of values separated by whitespaces:
|Field|Value|Comment|
|---|:---:|---|
|File signature|PRProof|
|Format version| 1 |
|Exponent|2000003|The exponent E of the Mersenne candidate 2<sup>E</sup>-1|
|Proof power "N"|7|How *deep* is the proof|
|Proof hash|0x40634d5034c43e53|The final hash value of the proof|

## The residues
The *header* ends with a single \n character, and is followed immediately by N+1 (where N is the proof power) binary residues without separators.

A *residue* is a value modulo the Mersenne candidate 2<sup>E</sup>-1. As such, a residue has exactly E bits. A residue is stored as a sequence of 32-bit little-endian *words*, with the least significant word first. The number of words of a residue is (E-1)/32+1, and is stored on ((E-1)/32+1)*4 bytes. 

The first residue is called *B* and is the PRP residue at iteration *topK*. The next N residues are called *middles*, denoted M[0]...M[N-1]. More details about the meaning of these residues is found in [[Proof Verification|Proof Verification]].

The proof covers the iteration range up to iteration *topK* -- it allows to verify the correctness of the residue at topK (B). The implicit value *topK* is equal to (E/1024 + 1)*1024, i.e. topK is the lowest multiple of 1024 that is larger than E.
