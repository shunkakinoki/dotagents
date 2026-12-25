# Broken Main

- A broken default branch never blocks another PR. Push, check and merge without waiting for its repair.
- A PR's own failures still block it. Prove a failure is the default branch's: it reproduces there, in files the PR does not touch.
- If a tool stops a PR over a failure only the default branch has, fix that tool too.
