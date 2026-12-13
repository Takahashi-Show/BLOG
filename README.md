# Blog

Hugo + PaperMod. Static output, deploys anywhere.

## Local

```bash
hugo server -D          # http://localhost:1313
```

## Build

```bash
hugo --gc --minify      # → public/
```

## Deploy (EdgeOne Pages)

Connect this repo, then set:

| Field | Value |
|---|---|
| Framework | Hugo |
| Build command | `hugo --gc --minify` |
| Output directory | `public` |
| Environment variable | `HUGO_VERSION=0.172.2` |

Or with CLI:

```bash
edgeone makers deploy ./public -n <project-name>
```

## Writing

```bash
hugo new posts/my-post.md
```

Front matter: `title`, `date`, `draft`, `tags`, `categories`, `summary`.
