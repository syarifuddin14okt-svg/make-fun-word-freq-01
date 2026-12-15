[![make.fun · u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636) [![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/syarifuddin14okt-svg/make-fun-word-freq-01/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/leaderboard) [![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/syarifuddin14okt-svg/make-fun-word-freq-01/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
# Fastest Top-10 Word Frequency Sprint in Node

The ten most frequent lowercase words of an ASCII text (count descending,
then word ascending), in Node.js with no dependencies. The entrypoint is
`main.ts` (plain JavaScript, run as `node main.ts`).

## Algorithm

- Single pass over the raw input buffer; words are runs of `a`-`z`, every
  other byte (space, tab, CR, LF, in any run, at either end) separates.
- A custom open-addressing hash table keyed on the word bytes: a slot
  stores the first occurrence's start/length, hash and count in typed
  arrays. No string is allocated per occurrence. Equality is always
  confirmed byte-for-byte, so hash collisions — even crafted ones — only
  cost a probe, never correctness. The table doubles past 70% load.
- Selection without sorting every distinct word: find the 10th-highest
  count; at most nine words sit above it, and the remaining places go to
  the lexicographically smallest words tied at it, kept in a bounded
  max-heap compared byte-wise in the buffer (so a 38,000-way tie decodes
  only the winners). The final at-most-ten are sorted by count descending
  then word ascending; fewer lines when there are fewer distinct words.

## Run/test

The program reads the only file in `$MAKEFUN_INPUT_DIR` (default `/input`,
`<id>.in`) and writes `<id>.out` in `$MAKEFUN_OUTPUT_DIR`
(default `/output`):

```sh
MAKEFUN_INPUT_DIR=in MAKEFUN_OUTPUT_DIR=out node main.ts
```

Sample text `beta alpha beta gamma alpha beta / delta alpha` answers
`alpha 3`, `beta 3`, `delta 1`, `gamma 1`. Verified against a naive
split-and-count reference on random texts (mixed whitespace, ties, long
words) and against the kit's public examples including the practice test.

## License

MIT — see [LICENSE](LICENSE).
