# Day 1: Files, paths, viewing files

- Level 0 (readme): Logged in over SSH on port 2220, then used `ls` and `cat readme`.
- Level 1 (file named -): `cat -` waits for keyboard input, so I gave it a path: `cat ./-`
- Level 2 (spaces in the name): Escaped the spaces with `\` and used the full path, because the name starts with `--`.
- Level 3 (hidden file): Plain `ls` showed nothing. `ls -lah` showed the file, because names starting with a dot are hidden.
- Level 4 (human-readable file): `file ./*` checked all 10 files at once. Only one was plain "ASCII text".
- Level 5 (find by size): `find . -type f -size 1033c` found one file across 20 folders. `c` means bytes.

**What I got wrong:** I wrote `2>&1 > app.log`, so errors went to the screen and not the file. I also ran `find` on my laptop after the SSH connection dropped.

**What I learned from it:** Redirections run left to right, so it's `> app.log 2>&1`. Check the prompt before pressing Enter.

