# Sukrut Shishupal — Research portfolio

Biomedical informatics researcher, PhD from the University of Utah.
Time-series machine learning, environmental exposure representations and research software.

**Live portfolio:** https://sukrut-shishupal.github.io/

## Selected work

- [Exposure library](https://sukrut-shishupal.github.io/projects/exposure-library/):
  Python extraction, HPC execution and a deployed Flask research application.
- [Nursing EHR patterns](https://sukrut-shishupal.github.io/projects/nursing-workflows/):
  within-shift temporal representations and exploratory clustering.
- [Pneumonitis exposure analysis](https://sukrut-shishupal.github.io/projects/pneumonitis/):
  geographic and temporal linkage of monitoring data to clinical timelines.
- [Runnable example](examples/temporal-search/README.md): synthetic temporal search.

The example is educational and separate from the published research pipeline.

## Preview locally

From the repository root:

```bash
python -m http.server 8000
```

Open http://localhost:8000. Plain HTML and CSS; no build step.

## Maintain the site

- `index.html`: homepage
- `projects/`: project list and one page per project
- `publications/`, `talks/`, `cv/`: publications, talks, CV and contact
- `experience/`, `teaching/`: redirects to the CV page
- `files/Sukrut_Shishupal_Resume.pdf`: downloadable résumé
- `assets/css/site.css`: styling

GitHub Pages serves the root of the `main` branch, so files must sit at the top level
of this repository, not inside an uploaded folder.
