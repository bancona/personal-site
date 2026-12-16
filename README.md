# Bertie Ancona

A static personal website with [About](index.html) and [Publications](publications.html) pages. No build step or JavaScript is required.

## Preview locally

Run `python3 -m http.server 8080 --bind 127.0.0.1` from the repository root and open [the homepage](http://127.0.0.1:8080/).

## GitHub Pages

Push the site to the repository’s `main` branch. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, and save. The empty `.nojekyll` file skips Jekyll processing. Subsequent pushes to `main` update the site.

Keep local links relative so the same files work at a domain root and under a repository path. For a custom domain, follow [GitHub’s domain setup guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## Updating publications

Edit [publications.html](publications.html). The conference papers link to external copies. For each paper in **Lightly Edited AI Slop**, keep the local files together when updating its entry.

- *Toward Optimal Distributed Directed Shortest Paths* ([PDF](papers/toward-optimal-distributed-directed-shortest-paths.pdf), [TeX source](papers/toward-optimal-distributed-directed-shortest-paths.tex), [thumbnail](assets/directed-shortest-paths.svg))
- *Distributed Directed Diameter Approximation* ([PDF](papers/distributed-directed-diameter-approximation.pdf), [TeX source](papers/distributed-directed-diameter-approximation.tex), [Lean proofs](papers/distributed-directed-diameter-approximation-lean.zip), [thumbnail](assets/directed-diameter.svg))

## Design

The layout draws on [Kyle Swanson’s site](https://swansonkyle.com/) and [Jesse Michel’s site](https://web.mit.edu/jmmichel/www/). The site follows the system color scheme and self-hosts [Newsreader](assets/fonts/newsreader-license.txt) and [Source Sans 3](assets/fonts/source-sans-3-license.txt) under the SIL Open Font License.
