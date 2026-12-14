# The Funniest One-Line Excuse for Being Late

[![make.fun competition](https://make.fun/badge/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9)
[![make.fun rank](https://make.fun/badge/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9/haoyuy260-cloud/excuse-for-being-late-oneliner/rank.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9/leaderboard)
[![make.fun reward](https://make.fun/badge/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9/haoyuy260-cloud/excuse-for-being-late-oneliner/reward.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9)

This entry is a tiny Node.js TypeScript program that writes one short, sendable excuse for running late. When run with `node main.ts`, it takes the output directory from the `MAKEFUN_OUTPUT_DIR` environment variable (falling back to `/output`), creates that directory if needed, and writes the single line, followed by a newline, to `entry.txt` inside it with mode 0644.
