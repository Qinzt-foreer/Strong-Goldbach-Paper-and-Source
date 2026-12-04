# Strong Goldbach Conjecture — paper and reproducible Lean 4 source

## Contents

- paper/An Unconditional Proof of the Strong Goldbach Conjecture 1+1.pdf — the paper.
- source/sha256sums.txt — SHA-256 checksum of the source archive (asset name as uploaded).
- Release 1.0 asset $zname — clean source package with vendored mathlib and a patched Lean executable.

Source archive SHA-256: $sha

## Build

`
unzip "Goldbach-LEAN4--Buildable-Backup-ZITAI.QIN.JIFENG.ZHOU.zip"
cd goldbach-ch122-en
lake build
`

Lean version: leanprover/lean4:v4.33.1 (see lean-toolchain). If Lake cannot detect the toolchain, copy 	oolchain/lean.exe to <lean-sysroot>\bin\lean.exe.