# aiworklab.com

`aiworklab-site-v10.zip` is the whole website, ready to deploy. It is a static site:
`index.html`, `_redirects` and `_headers` are at the top of the zip.

**Deploy on Netlify:** open the site's **Deploys** page and drag the zip onto it.

What the deploy sets up:

- `aiworklab.com/install` serves the installer from the
  [aiworklab repository](https://github.com/ai-worklab/aiworklab/blob/main/install), so
  `curl -fsSL https://aiworklab.com/install | bash` works.
- The old private beta and pricing addresses (`/beta.html`, `/alpha.html`,
  `/pricing.html`) redirect to the install guide, `/get-started.html`.

The zip's `README.md` lists every page, what changed in v10 and how to rebuild the
generated pages.
