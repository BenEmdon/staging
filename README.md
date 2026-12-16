# staging

Experiment previews for benemdon.github.io, served at
<https://benemdon.github.io/staging/>.

- Branch `experiment/<name>` in BenEmdon.GitHub.io maps to the folder `<name>/` here:
  a full copy of the site built from that branch.
- Each tenant's pages carry `<meta name="robots" content="noindex" />` and the
  experiment badge. This repo's robots.txt does nothing on its own, because
  crawlers only read robots.txt at the host root, which is the live site's.
- `index.html` lists every tenant. When Ben ships one (a PR from the experiment
  branch to master) or cuts it, its folder and list entry are removed here.
