# Personal Website | [JasonYao.com](https://www.jasonyao.com)
By [Jason Yao](https://github.com/JasonYao/).

![if it's broken, it's all up to jebus now](https://github.com/JasonYao/JasonYao.github.io/actions/workflows/main.yml/badge.svg?branch=source)

This repo contains my personal site, which contains everything from
articles and guides on technical subjects, to pseudo-philosophical
ramblings on the mysteries of life, with a couple ~~bio-hazards~~
food recipes tossed in for variety.

## Tools Used
- [Hugo](https://gohugo.io/) (Site generator)
- [Github Pages](https://pages.github.com/) (Site hosting, CD)
- [Github Actions](https://github.com/features/actions) (CI)
- [Google Lighthouse](#https://developers.google.com/web/tools/lighthouse/) (Website validator)
- [Google Analytics](https://analytics.google.com/) (Traffic analytics)
- [Disqus](https://disqus.com/) (3rd party commenting platform)

### TODO things to consider adding in later
- Full OpenGraph support

## Dependency Installation
```sh
brew install hugo

# Used for running Lighthouse, JSON linting, and generated HTML validation in bin/validate
brew tap oven-sh/bun
brew install bun
```

## Repo PAT Setup
The repository uses two personal access tokens (PATs):

1. `DEPLOY_ACCESS_TOKEN`
    - Kind: Repository-level secret
    - Permissions:
        - Read-only: Contents
        - Read-write: Pull requests
    - Usage: Adds inline Lighthouse score screenshots and a workflow artifact link to an open pull request from a non-`source`, non-`publish` branch.
2. `SOURCE_DEPLOY_PAT`
    - Kind: Environment-level secret
    - Environment: `deploy`
    - Permissions:
        - Read-write: Contents
    - Usage: Deploys builds from the `source` branch to the `publish` branch.

## Usage
### Lighthouse benchmarks
The workflow benchmarks every page in the built sitemap against the local `public/` directory.
Pages excluded from the sitemap are not benchmarked.

### Local dev
Run dev site
```sh
# Runs on http://localhost:1313/.
hugo server -D
```

### Create a new post
```sh
bin/new-post --no-preview --category how-to-guides your-new-post

# To be prompted for a slug and start the local preview:
bin/new-post

# If you want to manually make a post, use this, but try
# to avoid since the helper script will generate posts with
# a timestamp prefix
hugo new posts/my-post-title.md
```

### Viewing metadata
To view the metadata of the deployment (e.g. what's the current version of the site)

```sh
# In prod
curl https://www.jasonyao.com/metadata/deployment/index.json | jq '.'

# On local
curl localhost:1313/metadata/deployment/index.json | jq '.'
```

To view the metadata for all posts:

```sh
# In prod
curl https://www.jasonyao.com/posts/index.json | jq '.'

# On local
curl localhost:1313/posts/index.json | jq '.'
```

To view the metadata for a single post:
```sh
# Just add in a /index.json to the end of the post url, e.g. for prod
curl https://www.jasonyao.com/posts/2021/09/28/2021-tech-stack-migration-guide-domains/index.json | jq '.'

# On local
curl localhost:1313/posts/2021/09/28/2021-tech-stack-migration-guide-domains/index.json | jq '.'
```

To view the sitemap metadata:
```sh
# On prod
https://www.jasonyao.com/sitemap.xml

# On local
curl localhost:1313/sitemap.xml
```

### Serving a world accessible version of local files via ngrok
```sh
# The --region=eu flag here is used to get around ngrok instances having issues,
# see https://github.com/inconshreveable/ngrok/issues/611#issuecomment-688796415
# for more information
ngrok http --region=eu 1313
```

## Analytics
We use Google analytics here, which is spread out over 2 main consoles:
- [Google Search Console](https://search.google.com/search-console?utm_source=about-page&resource_id=https://www.jasonyao.com/)
- [Google Analytics Console](https://analytics.google.com/analytics/web/#/a99838993w146543783p151312757/admin/property/settings)

## Notes
### Commenting
To disable commenting on a specific post,
just add `comments: false` to the post's
front matter.

## License
This repo is released under the GNU GPL v3 license,
a copy of which may be found [here](LICENSE).
