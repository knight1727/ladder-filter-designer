# Ladder filter designer

Designs LC filters with coils and capacitors that can be bought.

![Tool](report/figures/tool.png)

## Features

- Low-pass, high-pass, and band-pass filters
- Simulation with coil losses
- Search for standard values (E12, E24) that meet the limits

## Results

| Band-pass filters that meet the limits | Nearest values | This tool |
|---|---|---|
| E12 parts | 30 of 100 | 60 of 100 |
| E24 parts | 76 of 100 | 100 of 100 |

Method and limits: [report](report/report.pdf).

## Run it

Needs Node.js 22 or newer. There are no packages to install.

```
npm start              # http://127.0.0.1:4404
npm test
npm run experiments
```

All results are simulations. No filter was built.

Developed with AI assistance (Claude).
