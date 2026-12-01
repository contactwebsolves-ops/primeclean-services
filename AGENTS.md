<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

## Images
- Before finishing any change, run `file` on every image in `public/` and `src/assets/`; decode base64/data-URI text into real binary under the same name, fix or replace empty/missing images, and curl each `.asset.json` URL against the preview host (local dev 404s `/__l5e`) — a 404 pointer must be swapped for a working one. Why: images and the tab icon have broken repeatedly from text-encoded files and dead asset pointers.
- The tab icon is a real binary PNG at `public/favicon.png`. Why: browsers and crawlers cannot render a text or pointer favicon.
- A `'...' refers to a UMD global` error means prompt text was pasted over an identifier; restore the original line. Why: this is how those errors have appeared in this project.
- Every logo pointer in src/assets (primeclean-logo-*.asset.json) holds the working crop logo's pointer, so an outside edit that swaps the import back still shows the logo.
