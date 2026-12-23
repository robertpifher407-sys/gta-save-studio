# GTA Save Studio

Browser-based visual editor project. **Alpha 0.2 is a demo UI only. It does not read, edit, or synchronize GTA 6/Xbox saves.**

## Website

Enable GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root) → Save.

Expected URL after Pages is enabled: https://robertpifher407-sys.github.io/gta-save-studio/

## Architecture roadmap

1. Accessible large-preview browser with independent list scrolling (initial version committed).
2. Verified visual assets and customizable item metadata.
3. Windows local bridge for Xbox app account context; do not store authentication secrets in this public repo.
4. Review and test Save Garage's Xbox cloud modules: https://github.com/NotHGM/save-garage/tree/main/engine/xbox_cloud . Comply with upstream license and notices before incorporating source.
5. Verify real save decoding and editing using backups, with round-trip validation before offering uploads.

## Editing across ChatGPT chats

Point a new chat at this repository and ask it to inspect the current files before editing. Commit changes to main and refresh the Pages URL after deployment.

## Safety

Never upload Xbox credentials, account tokens, or personal save files to this public repository. Local demo JSON export is not a game save.
