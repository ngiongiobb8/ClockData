# ClockData

A web page that reads scoreboard clock data from a USB serial adapter.

Open the page in Chrome or Edge on a computer, plug in the adapter, and click **Find settings**. It only listens: it never sends anything to the clock, and no data leaves your computer.

| Clock | Usual settings | Status |
|---|---|---|
| Tissot | 115200 8N1 | Real feed seen; match the numbers on the board by hand |
| OES | Usually 9600 8N1 | Matched one real message (checksum included); not confirmed on a live game |
| Daktronics (RTD) | 19200 8N1 | Tested on simulated data only |
| Daktronics (TV feed) | 9600 8N1 | Game clock only; tested on simulated data only |

The page has the Barlow typeface built in, under the SIL Open Font License (see `LICENSE-Barlow-font.txt`).
