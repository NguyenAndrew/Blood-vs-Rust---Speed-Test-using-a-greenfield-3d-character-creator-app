# Blood vs Rust speed

I have a desktop app for making 3D character models. It started out in Rust, and then I moved it to a language called Blood. I wanted to know which version was faster, so I timed them both.

**[Here's the full report (PDF, 7 pages)](Blood%20vs%20Rust%20speed.pdf)**

## What I found

The Blood version runs faster. Rust can rebuild small changes sooner, if it optimizes less.

Optimizing is extra work the computer does while building the app, so that the app runs faster later. Rust lets you choose how much of it to do, so I tested it both ways.

| | Blood, fully optimized | Rust, less optimized | Rust, fully optimized |
|---|---|---|---|
| Building the app from scratch | **17.17 s** | 26.65 s | 67.03 s |
| Rebuilding after a small change | 1.80 s | **1.24 s** | 54.55 s |
| Drawing one full-quality picture | **136 ms** | 187 ms | 169 ms |

The 54.55 seconds looks odd next to the other two, but there's a reason. Fully optimized Rust redoes almost the whole app after every change, while the other two mostly redo just the part you changed.

## Take it with a grain of salt

This is one app on one laptop (a MacBook Pro with an M3 Pro chip), so yours could turn out differently. Some of the code also got better along the way, so Blood doesn't get all the credit.

The report has the rest of the numbers and how I tested everything. The app itself isn't in this repo.
