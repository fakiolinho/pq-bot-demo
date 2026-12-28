# pq-bot demo

A minimal repository used to demonstrate the PQ Doctor Bot opening an evidence-backed upgrade PR from the Post-Quantum Index.

The Dockerfile starts on `nginx:1.27`, which the index measures as Not PQ ready, and the bot proposes the nearest ready release in the same line.
