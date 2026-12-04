# glass-ux-image 0.3.3

Updates Glass UX and the matching docs kit from 0.19.19 to 0.19.21. The demo and mock-ups use the same release. The peer range is unchanged at glass-ux 0.19.

## Fixed

- The command palette shortcut follows the host's keymap. `ImageEditorView` binds `workspace.commands` to Ctrl+K (⌘K), and a host can rebind or remove it through `shortcuts`; Glass UX's own Ctrl+K listener still opened the palette when it did. The palette now defers to the keymap (glass-ux 0.19.21 `keymapId`).

## Changed, through Glass UX

- Glass UX 0.19.20 adds optional glass optics and squircle corners. Both are off by default, so nothing changes unless a host turns them on.

```sh
pnpm add https://github.com/Dastari/glass-ux/releases/download/v0.19.21/glass-ux-0.19.21.tgz
pnpm add https://github.com/Dastari/glass-ux-image/releases/download/v0.3.3/glass-ux-image-0.3.3.tgz
```

[Documentation and full editor](https://dastari.github.io/glass-ux-image/).

## Assets

- `glass-ux-image-0.3.3.tgz`: the package.
- `glass-ux-image-docs.tar.gz`: the documentation site.
- `SHA256SUMS`: checksums for both archives.

Known limits remain as recorded in `PROPOSAL.md` under "0.2.0".
