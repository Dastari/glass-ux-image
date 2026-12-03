# glass-ux-image 0.3.2

Updates Glass UX and the matching docs kit from 0.19.11 to 0.19.19. The demo and mock-ups use the same release. The peer range is unchanged at glass-ux 0.19, and nothing in the public API changes.

## Changed, through Glass UX

- Accessible names hold each control's visible text (WCAG 2.5.3) across Glass UX (0.19.12 to 0.19.15). The editor's own controls already did; axe's `label-content-name-mismatch` finds nothing in the demo.
- In light mode with the Flat style the page canvas is a neutral off-white (0.19.14). The editor stage keeps its own grey.
- Accent and status Badge text reaches 4.5:1 contrast (0.19.17), which shows in the demo's recovery status.

```sh
pnpm add https://github.com/Dastari/glass-ux/releases/download/v0.19.19/glass-ux-0.19.19.tgz
pnpm add https://github.com/Dastari/glass-ux-image/releases/download/v0.3.2/glass-ux-image-0.3.2.tgz
```

[Documentation and full editor](https://dastari.github.io/glass-ux-image/).

## Assets

- `glass-ux-image-0.3.2.tgz`: the package.
- `glass-ux-image-docs.tar.gz`: the documentation site.
- `SHA256SUMS`: checksums for both archives.

Known limits remain as recorded in `PROPOSAL.md` under "0.2.0".
