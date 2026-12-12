# Kiddoo Play School

Static website for Kiddoo Play School. The page is self-contained in
`kiddoo-react.html`; `index.html` forwards the site homepage to it.

## Run locally

From the repository root, start a static server:

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000/>.

## Deploy with GitHub Pages

In the repository settings, open **Pages**, select **Deploy from a branch**,
choose the `main` branch and `/ (root)`, then save. GitHub Pages serves
`index.html` at the site root and the page itself at `/kiddoo-react.html`.
