# Day 00 – Setup, learning repo and first script

**Date:** Sun 29 Nov 2026 · **Phase:** Setup · **Time spent:** ~3 h · **Confidence (1–5):** 4

## 3 things I learned (written from memory)
1. `>` overwrites a file and `>>` appends to it. Both create the file if it doesn't exist.
2. A script needs execute permission to run. `-rw-r--r--` has no `x`; `chmod +x` (or `chmod 755`) fixes it.
3. `grep -v` shows the lines that do NOT match, which is useful for filtering noise out of logs.

## What I built
```bash
mkdir -p ~/practice/day0/{logs,scripts}
echo "ERROR db timeout" >> logs/app.log
grep -c ERROR logs/app.log
chmod +x scripts/hello.sh && ./scripts/hello.sh
```
- Set up GitHub SSH authentication (ed25519 key pair)
- Created and pushed this repo
- Files: `labs/day-00/hello.sh`

## What broke and how I fixed it
- **Typed `>?` instead of `>>`.** A file named `?` appeared, because `>` sent the output to a new file called `?`. Fixed with `rm '?'`, then redid it with `>>`.
- **`./hello.sh` gave "Permission denied".** The file had no execute bit. Fixed with `chmod +x`.
- **Laptop memory at 84%.** The WSL VM (Hyper-V Host Compute Service) can use up to 50% of RAM and keeps file cache. Fix in progress: cap it with `.wslconfig`.
- **Ubuntu clock showed UTC.** Fix: `sudo timedatectl set-timezone Asia/Kolkata`.
