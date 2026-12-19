# AI Safety @ UChicago

Hugo site, styled after [ci.cs.uchicago.edu](https://ci.cs.uchicago.edu/).

## Local preview

```sh
hugo server
```

## Editing

- Faculty: `data/people.yaml` (order in the file is display order). Add a photo at `assets/images/people/<id>.jpg`.
- Groups and student organizations: `data/groups.yaml`.
- Page text: `content/`.
- Styles: `assets/css/main.css`.

Pushing to `main` builds the site and deploys it to the `gh-pages` branch via `.github/workflows/build.yml`.
