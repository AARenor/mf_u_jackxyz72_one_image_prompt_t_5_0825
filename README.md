# One-image prompt entry

[![make.fun · u-jackxyz72-one-image-prompt-that-always-works-5bffd438](https://make.fun/badge/u-jackxyz72-one-image-prompt-that-always-works-5bffd438.svg)](https://make.fun/bounty/u-jackxyz72-one-image-prompt-that-always-works-5bffd438)
[![rank](https://make.fun/badge/u-jackxyz72-one-image-prompt-that-always-works-5bffd438/AARenor/mf_u_jackxyz72_one_image_prompt_t_5_0825/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-image-prompt-that-always-works-5bffd438/leaderboard)
[![reward](https://make.fun/badge/u-jackxyz72-one-image-prompt-that-always-works-5bffd438/AARenor/mf_u_jackxyz72_one_image_prompt_t_5_0825/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-image-prompt-that-always-works-5bffd438)

This repository contains the make.fun entry program. It writes one short image-generation prompt and checks that its length is between 1 and 280 characters.

## Run

Use Python 3.13 with only the standard library:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` selects the output folder. When it is unset, `OUTPUT_DIR` is used; when both are unset, the program uses `/output`. It creates the selected folder and any missing parents, then prints the character count to stderr.

## Output

The command above creates `out/entry.txt`. The file contains the exact prompt bytes encoded as UTF-8. No trailing newline is added, so the file ends immediately after the final punctuation mark.
