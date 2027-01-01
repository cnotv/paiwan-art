# Paiwan Art

Portfolio site for illustrator [@paiwan.art](https://www.instagram.com/paiwan.art/): children's book illustration, studio work and a gallery of paintings. Portfolio only; nothing is offered for sale. Plain HTML, CSS and a few lines of JS in `site/`, served by nginx.

Design: [Figma file](https://www.figma.com/design/0fus6LIHd73H5YmY4CVo7P).

## Run locally

```bash
python3 -m http.server 8000 --directory site
```

Or with Docker:

```bash
docker build -t paiwan-art . && docker run --rm -p 8000:80 paiwan-art
```

## Deploy

The previews and the deploy come from [cnotv/gateway](https://github.com/cnotv/gateway), shared by every project.

- Every pull request gets its own link, `https://paiwan-art-pr-<number>.preview.cnotv.xyz`, which is deleted when it is closed.
- Every push to `main` builds an image and starts it on the server, once the repository variable `PAIWAN_ART_DOMAIN` holds the site's domain. Until then the deploy is skipped.
- To roll back, run `Deploy to cloud` by hand with the tag of an earlier image.

The secrets have the same names in every project; gateway's README lists them and the command that sets them. The container listens on host port 3005. Set `HOST_PORT` in the `.env` file next to the compose file on the server to change it.

## Placeholders to replace

- `hello@paiwan.art` in `site/index.html` is not a real address yet.
- Artwork titles and mediums are examples.
