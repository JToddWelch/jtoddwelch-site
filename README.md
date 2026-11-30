# Todd Welch

Personal site for Todd Welch, a Navy veteran and City of Everett Planning Commissioner. He is a sovereign cloud systems administrator with Insight Global at Microsoft. The pages cover that work, his resume, opinion writing, and local land-use service.

Live site: [jtoddwelch.com](https://jtoddwelch.com), which redirects to [www.jtoddwelch.com](https://www.jtoddwelch.com).

## Stack

Static HTML and CSS. There is no framework, package manager, or build step.

- Layout styles are in `style.css`. Blue-and-gold branding is in `brand.css`. A few rules sit in each page.
- Inter and Libre Baskerville load from Google Fonts.
- The mark is `assets/images/monogram.png`. `brand.css` also uses `assets/images/navigation-grid.svg`.

## Preview locally

From the repository root:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). Links and stylesheets are relative, so the same files work at the domain root and under the GitHub Pages subpath.

| Page | File |
| --- | --- |
| Home | `index.html` |
| Resume | `resume.html` |
| Writing archive | `writing.html` (the nav item Writing goes to Substack) |
| Land use and civic work | `land-use.html` |
| Technology | `technology.html` |
| Contact | `contact.html` |

## Deploy

Pushes to `main` publish in two places. The custom domain is the address linked from the site.

**Azure Static Web Apps.** [`.github/workflows/azure-static-web-apps-icy-hill-0caf1e61e.yml`](.github/workflows/azure-static-web-apps-icy-hill-0caf1e61e.yml) runs on every push to `main` and on pull requests targeting `main`. It checks out the repo and uploads it with `Azure/static-web-apps-deploy@v1`. `app_location` is `/`, `output_location` is `.`, and there is no API. The deploy token is the Actions secret `AZURE_STATIC_WEB_APPS_API_TOKEN_ICY_HILL_0CAF1E61E`. A pull request gets a preview environment; closing the pull request removes it. Cloudflare serves [www.jtoddwelch.com](https://www.jtoddwelch.com) in front of that app.

**GitHub Pages.** Pages is a legacy build of the `main` branch root, at [jtoddwelch.github.io/jtoddwelch-site](https://jtoddwelch.github.io/jtoddwelch-site/). The custom domain is not attached to Pages.

## License

This repository does not include an open-source license. The pages are personal writing, the monogram is original artwork, and `assets/docs/resume.pdf` is a resume.
