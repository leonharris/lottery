# Lottery Number Generator

**Live site: https://leonharris.github.io/lottery/**

Generates numbers for UK Lotto and EuroMillions, with three modes:

- **Random**: completely random numbers every spin
- **Weighted**: random, but biased toward numbers drawn more often
- **Top N**: the most frequently drawn numbers, the same every spin

## Hosting

Hosted on GitHub Pages from the `main` branch. Anything pushed to `main` goes live automatically, usually within a couple of minutes.

## Draw results

[GitHub Actions](https://github.com/leonharris/lottery/actions) fetches the latest results on a schedule, every Wednesday and Saturday night, and saves them to `assets/data/`. You can also run either workflow by hand from the Actions tab.

## Where things are

- `index.htm`: the page
- `assets/`: styles, scripts and draw data
- `setup_scripts/`: Python scripts that fetch results and build reports
- `.github/workflows/`: the scheduled updates
