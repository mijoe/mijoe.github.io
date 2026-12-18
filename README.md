# Personal Website

This is a personal website built with Jekyll and hosted on GitHub Pages.

## Development

### Prerequisites

- Ruby 3.3 (the version CI uses)
- Bundler

Alternatively, open the repo in the included dev container (`.devcontainer/`), which has Ruby and Jekyll preinstalled.

### Local Development

1. Install dependencies:
   ```bash
   bundle install
   ```

2. Run the local development server:
   ```bash
   bundle exec jekyll serve
   ```

3. Visit `http://localhost:4000` in your browser

## Deployment

The site is built and deployed by the GitHub Actions workflow in `.github/workflows/jekyll.yml`:

- On every push to `main`, it builds the site with the Jekyll version locked in `Gemfile.lock` and deploys it to GitHub Pages.
- On pull requests, it only runs the build as a check.

GitHub Pages must have **Settings → Pages → Source** set to **GitHub Actions**. The custom domain (`michaeljoerg.com`) is configured in the same settings page; the `CNAME` file holds the same single domain.

Dependency updates arrive as Dependabot pull requests.

## License

All rights reserved.
