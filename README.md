# Slurp Protocol: Zero-G Ramen Break

[![make.fun bounty](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)
[![rank](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/bountyprojext/corgi-ramen-orbit/rank.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)
[![reward](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/bountyprojext/corgi-ramen-orbit/reward.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)

A cheerful corgi astronaut takes its lunch break inside a space station,
slurping instant ramen through the helmet's snack port while the noodles,
half a boiled egg, narutomaki slices, spring-onion rings and perfectly
spherical broth droplets drift off in every direction. Earth — blue oceans,
green continents, cloud swirls and the night terminator — fills the round
window behind it, next to a mission clock reading 12:45 and a chest readout
confirming O2 at 98%.

The whole 1024×1024 picture is painted in code: `main.ts` is a small
software canvas (supersampled 2× for anti-aliasing) plus a hand-rolled PNG
encoder using only `node:zlib`. No dependencies, no image assets, no network,
and fully deterministic.

## Run

```sh
node main.ts
```

Writes `output/entry.png` (and `/output/entry.png` when that directory
exists).
