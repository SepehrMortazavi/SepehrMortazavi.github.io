# Portfolio of Sepehr Mortazavi

Source of my personal website in English and German: **[sepehrmortazavi.github.io](https://sepehrmortazavi.github.io)**

## Technology

Next.js, React and TypeScript, exported as static files. GitHub Actions builds the site and publishes it with GitHub Pages on every push to `main`.

## Structure

| Path | Content |
| :-- | :-- |
| `app/content.ts` | All texts in both languages |
| `app/page.tsx` | Main page |
| `app/projects` | Case studies |
| `public` | Images, icons and CV |
| `tests` | Test of the generated pages |

## Development

Node.js 22.13 or newer is required.

```bash
npm ci
npm run dev     # local server
npm test        # build and check the pages
```

## Reuse

The source code may be used as an example for your own site. Texts, photos, project images and the CV are not licensed for reuse.
