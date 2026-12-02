# FORGET ME NOT

[View the visualization](https://dr.eamer.dev/datavis/poems/forget-me-not/)

I draw 101 conflicts as a field of forget-me-not flowers, spanning 1899-2026. Stem span shows duration, flower size encodes estimated deaths, and scrolling moves through history.

## Visual Encoding

| Element | Data Property | Scale |
|---------|--------------|-------|
| Stem span (arc) | Conflict duration | Linear (start to end year) |
| Flower height | Annual casualty rate | Log scale [500, 15M] |
| Flower size | Total deaths | Sqrt scale [0, 20M] to [18, 140]px |
| Center color | Geographic region | 5 categorical colors |
| Petal color | Era-weighted variation | Pink-violet, pale blue, periwinkle, violet, and deep blue; steel blue for entries ending in 2026 |

## Region Colors

- Europe: #b91c1c (red)
- Asia: #d97706 (amber)
- Africa: #15803d (green)
- Middle East: #1d4ed8 (blue)
- Americas: #7e22ce (purple)

## Features

- **101 conflicts**: Wars, genocides, and other conflicts with embedded death estimates
- **Horizontal timeline**: Scroll through more than a century of history
- **Interactive flowers**: Hover, click, or focus any flower for conflict details
- **Perceptual scaling**: Sqrt for area, log for rates
- **Keyboard and motion support**: Focusable flowers, screen reader labels, reduced motion support

## Technical Stack

- **D3.js v7**: SVG rendering and scales
- **Tailwind CSS 2.2.19**: Utility-first styling (CDN)
- **Vanilla JavaScript**: No frameworks
- **Playfair Display + Lato fonts**: Serif + sans-serif pairing

## Files

- `index.html` - Complete single-file application
- `social-share.png` - Open Graph image (1200x762)
- `highres.png` - High resolution capture
- `LICENSE` - MIT

## Data Structure

Embedded in `initChart()`:
```javascript
{ "n": "Conflict Name", "s": 1939, "e": 1945, "d": 75000000, "r": "Europe" }
// n=name, s=start, e=end, d=deaths, r=region
```

## Local Development

```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

No build step is required. D3.js, Tailwind CSS, and the fonts load from external services, so the complete visualization needs network access. The page also loads GoatCounter analytics from `stats.dr.eamer.dev`.

## Data Sources

The embedded dataset was last updated on June 12, 2026. Earlier documentation names Wikipedia's List of Wars and Anthropogenic Disasters by Death Toll and the [Uppsala Conflict Data Program (UCDP)](https://ucdp.uu.se/) as general references. I have not included conflict-specific citations, publication dates, or access dates in the dataset, so these general references do not substantiate individual figures.

### Estimate definitions and limits

- `d` is the death estimate plotted for each entry, not a count of all casualties such as injuries. The records do not specify whether each estimate includes civilians, combatants, or indirect deaths from famine and disease.
- The displayed annual rate is `d / max(e - s, 0.8)`. It is an average over the plotted span, not a measured yearly death count; same-year entries use 0.8 years.
- Entries ending in 2026 receive ongoing-conflict styling. This is a fixed dataset convention, not a live status check or an exact reporting cutoff.
- The records provide single values without uncertainty ranges or a documented midpoint method. Estimates can differ with definitions, coverage, and reporting dates. Overlapping conflicts can include the same deaths, so adding entries would risk double counting.
- Dated sources and definitions for each conflict are still needed before the figures can be independently checked. I leave the estimates unchanged here.

## Inspiration

This visualization is my homage to [Poppy Field](http://www.poppyfield.org/) by Valentina D'Efilippo, a 2014 visualization commemorating the centenary of World War I.

## License

[MIT](LICENSE). The copyright notice is in `LICENSE`.
