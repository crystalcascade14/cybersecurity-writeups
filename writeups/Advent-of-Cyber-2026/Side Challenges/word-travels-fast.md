# TryHackMe Advent of Cyber 2026 — Side Quest: Word Travels Fast

A walkthrough for the **Word Travels Fast** side quest: recovering a code hidden inside a video file. The video plays normally and its metadata looks clean, but a program is hidden in its bytes.

> **Note:** In keeping with TryHackMe's rules, this write-up shows the method but not the final answer. Follow the steps and read the code off your own screen.

| | |
|---|---|
| **Challenge** | Word Travels Fast (Advent of Cyber 2026 Side Quest) |
| **Category** | File-format forensics, binary header manipulation, puzzle |
| **Given** | `challenge-1794812965658.mp4` (46-second video) |
| **Tools** | `strings`, `xxd`, `dd`, `file`, `chmod` (Kali Linux) |

## Overview

The Bandit Yeti sends a video and claims the message "is hiding a part," telling us to "look deep within." The video plays normally, and `exiftool` shows nothing unusual. The secret is stored inside the file itself: a small block of extra data appended after the video stream, which media players ignore.

The solve has four parts:

- **Part I** — Find the hidden text appended after the video with `strings`.
- **Part II** — Decode the poem: it tells us to overwrite the first 64 bytes with a supplied ELF header.
- **Part III** — Patch the file with `dd`, turning the video into a runnable Linux program.
- **Part IV** — Solve the Sokoban puzzle the program shows; the final tile row is the code.

## Part I: Find the hidden text

I first ran the file through `exiftool` and found nothing. A good next move is to list the readable text inside it. Download and save the video on your Kali box, and from the directory where the file is, run:

```bash
strings challenge-1794812965658.mp4 | tail -20
```

![strings on the last lines shows only junk](images/word-travels-fast/1.png)

This only shows short, meaningless fragments. The appended block ends with binary code and data, which `strings` shows as junk like `dozEP[`. The interesting text sits a little earlier, at the start of that block.

The fix is to show only longer strings with `-n 20`, which filters out most of the noise:

```bash
strings -n 20 challenge-1794812965658.mp4 | tail -30
```

![Filtering for strings of 20+ characters reveals a poem and a long hex line](images/word-travels-fast/2.png)

Below the normal x264 encoder information there is a hidden poem, followed by a 128-character hex string:

```
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.
```

## Part II: Decode the poem

The poem is a set of instructions:

- **"Strike the head from the reel"** — replace the beginning (header) of the video file.
- **"sixty-four runes overwrite"** — overwrite exactly 64 bytes. The hex line is 128 hex characters, which is exactly 64 bytes.
- **"the elf beneath wakes"** — the hex starts with `7f 45 4c 46`, which is `\x7fELF`, the signature of a Linux executable (ELF file).

A 64-byte ELF header is exactly the size of the header of a 64-bit Linux program. The executable code has already been hidden at the end of the MP4; only the header is missing, and writing it over the first 64 bytes "wakes" the program. The video's own header is sacrificed to do this, so the file becomes a valid ELF in place of a valid MP4 — a header-swap trick rather than a true simultaneous polyglot.

## Part III: Patch the file into an executable

First copy the video to your home folder. I'm working from `/media/sf_Shared`, a VirtualBox shared folder, and those often refuse to run programs even after `chmod +x`. Then convert the hex into raw bytes and write them over the start of a copy of the video:

```bash
cp challenge-1794812965658.mp4 ~/ && cd ~
echo -n "7f454c4602010100000000000000000002003e0001000000163ed60000000000\
de3d960000000000000000000000000000000000400038000100000000000000" | xxd -r -p > header.bin
cp challenge-1794812965658.mp4 elf
dd if=header.bin of=elf bs=1 count=64 conv=notrunc
file elf
chmod +x elf
./elf
```

- `xxd -r -p` turns the hex text back into 64 raw bytes.
- `dd … conv=notrunc` writes those bytes at the very start of the file without cutting off the rest.
- `file elf` confirms the patch worked: it now reports an **ELF 64-bit executable**.

![Building header.bin, patching the copy with dd, and confirming the ELF](images/word-travels-fast/3.png)

## Part IV: Solve the Sokoban puzzle

Running `./elf` (in a terminal of at least 80×32 characters) opens a colourful terminal game titled **RANSOMMIT** (Mt. Ransommit):

![The game at its starting position](images/word-travels-fast/4.png)

The rules are shown on screen. **How to play:**

- You are the `@`. Move with `W`/`A`/`S`/`D` or the arrow keys.
- Push a crate by walking into it. You push one crate at a time — you can't push two at once.
- Crates can only go up into the tile row from the open row directly beneath it.
- `u` undoes a move, `r` resets the level, `q` quits.

![Partway through: crates pushed up one row](images/word-travels-fast/5.png)

Solving it by hand takes about 120 moves, and it is easy to trap a crate against a wall. If that happens, reset with `r`.

![After pressing r, the board is back to its starting layout](images/word-travels-fast/6.png)

### The only solution

Searching every reachable position (a breadth-first search over the puzzle states) shows there is exactly one valid finish:

- Crate **A** on tile **D**
- Crate **B** on tile **F**
- Crate **C** on tile **I**
- Crate **D** on tile **J** (J has a wall below it, so D goes up elsewhere and is pushed right along the top row)

The game reads one key at a time, so pasting a whole move string does not work. The following command types the solution in automatically, one key every 0.05 seconds:

```bash
M=wdwsaaasaawwdwwddsddwddsdsdsaaaaaaddwwddaaaaswwaassdaassddwdds\
dwdddwwaaaaaswwaassdsdddwsaawwddwdddsssaaawwaassdsdwwwddaassdddww
(for c in $(echo $M | fold -w1); do printf $c; sleep 0.05; done; sleep 10) | ./elf
```

> The backslash line break above is for printing only. Type `M=` followed by the whole move string on one line.

When it finishes, read the top tile row — that's the code to submit.

## Why not a stego tool?

This is file-format forensics, not classic steganography, so a tool like OpenStego wouldn't find it: OpenStego only extracts LSB data it embedded in image cover files, whereas here the data is appended in an ignored MP4 atom. The tools that surface it are file-carving ones — `strings`, `binwalk`, `xxd`/`hexdump`, and `foremost`/`scalpel`.

## Lessons learned

- **Clean metadata does not mean a clean file.** `exiftool` showed nothing, but data had been appended after the video stream.
- **Filter `strings` output.** When `tail` shows only junk, use `-n 20` or `grep` for expected words instead of assuming the secret is at the very end.
- **Read the flavour text closely.** The poem described the exact technique: overwrite 64 bytes to wake the "elf" (ELF).
- **Know your magic bytes.** `7f 45 4c 46` = ELF; recognising file signatures turns hex dumps into clues.
- **Run unknown binaries in a VM.** The program came from an untrusted file, so run it inside a disposable Kali virtual machine.
