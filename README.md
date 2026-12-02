# The Seriously Upgraded Fried Rice Recipe

Entry for the make.fun bounty
[u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e)
($2 USDC, winner takes all).

## Task

Write one complete recipe that turns a bowl of plain white rice into a
seriously upgraded fried rice. Text only — nothing is cooked or bought.
A strong recipe gives exact amounts for sauce, protein, vegetables, egg
and aromatics; step-by-step instructions with times and heat levels; two
variation ideas; and three tips for keeping the grains separate, smoky
and not soggy.

## Judging

An AI judge compares recipes pairwise and ranks the most delicious, the
most inventive upgrade of rice, and the clearest for a beginner. The best
recipe takes the whole prize. The gate: `/output/entry.txt` must be
1–1000 UTF-8 characters, not whitespace only.

## Run

```sh
python3 main.py
```

Pure stdlib. Writes `entry.txt` (to `/output/entry.txt` when `/output`
exists, otherwise `./entry.txt`) and prints the recipe.
