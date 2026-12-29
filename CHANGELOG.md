# Changelog

## 1.0.1 (2026-12-29)
- A bad value in the SPI output settings (text where a number belongs, a number out of range) is replaced with a safe default and logged; it no longer aborts fppd. A port is limited to 96,000 bytes (32,000 RGB pixels).
- Builds on FPP 6 to 10.x as well: the channel count is derived when `m_outputChannels` is gone, and the old API is detected by its header.
- Not tried on real pixel chips.

## 1.0.0 (2026-11-03)
- Chips: APA102 / SK9822 / HD107S (+ HD brightness modes), HD108 / NS108 / SK9826 family (16-bit), TLC59711 / TLC5971, APA107, LC8822 / LC8823, WS2801 / WS2803, LPD8806 / LPD6803 families, P9813, SM16716 / SM16726.
- Reads the kernel's spidev transfer limit (`spidev.bufsiz`) instead of assuming 4096 bytes; TLC59711 chains are kept in one transfer and the plugin warns when one does not fit.
- Verified: unit tests, a 225-vector cross-check of every protocol against an independent framer, load on a BeagleBone Green (FPP 5.4.1), and measured send times (see the fpp-bbb-pixels repository, `PERFORMANCE.md`).
