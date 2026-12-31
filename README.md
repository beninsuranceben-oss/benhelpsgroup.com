# Ben Helps Group

Static website for [benhelpsgroup.com](https://benhelpsgroup.com). Plain HTML, CSS, and a little JavaScript — no build step.

Benjamin (Ben) Vaduva helps people with insurance, real estate, engineering, digital marketing for industrial automation, and introductions to the right contacts.

Insurance is offered through Vaduva LLC dba Benjamin Vaduva Insurance Agency, an independent insurance agency in Des Plaines, Illinois.

## Local preview

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## GitHub Pages

This site is meant to publish from the `main` branch, folder `/` (root). The `CNAME` file points the custom domain at `benhelpsgroup.com`.

After Pages is enabled:

1. In the repository: **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: **main**, folder: **/ (root)**
4. Custom domain: **benhelpsgroup.com**
5. After DNS is working, turn on **Enforce HTTPS**

### DNS at the registrar

Use GitHub’s documented records. Add the custom domain in GitHub Pages settings before changing DNS.

**Apex (`benhelpsgroup.com`)** — `A` records for `@`:

- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

Optional `AAAA` records for `@`:

- `2606:50c0:8000::153`
- `2606:50c0:8001::153`
- `2606:50c0:8002::153`
- `2606:50c0:8003::153`

If the registrar supports `ALIAS`/`ANAME`, that can point `@` to `beninsuranceben-oss.github.io` instead of the `A` records.

**`www.benhelpsgroup.com`** — `CNAME` to `beninsuranceben-oss.github.io` (do not include the repository name).

Remove any default parking records, and do not use wildcard DNS records.
