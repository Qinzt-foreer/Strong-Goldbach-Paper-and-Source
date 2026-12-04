# Strong Goldbach Conjecture — paper and reproducible Lean 4 source

## Contents

- paper/An Unconditional Proof of the Strong Goldbach Conjecture 1+1.pdf — the paper.
- source/Goldbach-LEAN4--Buildable-Backup-ZITAI QIN & JIFENG ZHOU.zip.sha256 — SHA-256 checksum of the source archive.
- Release asset $zname — clean source package with vendored mathlib and a patched Lean executable.

Source archive SHA-256: $(6D8759D029F362F2A1C42B441F405B7CE9E3FDFA8B1FECBF3938653CEB71DE43  Goldbach-LEAN4--Buildable-Backup-ZITAI QIN & JIFENG ZHOU.zip.Split(' ')[0])

## Build

`
unzip "Goldbach-LEAN4--Buildable-Backup-ZITAI QIN & JIFENG ZHOU.zip"
cd goldbach-ch122-en
lake build
`

Lean version: leanprover/lean4:v4.33.1 (see lean-toolchain). If Lake cannot detect the toolchain, copy 	oolchain/lean.exe to <lean-sysroot>\bin\lean.exe.