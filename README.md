# MARKIDA Portfolio

Static single-page portfolio site based on the existing MARKIDA V10.18 source.

## Deploy with GitHub + Vercel

1. Put `index.html` at the repository root.
2. Commit and push to GitHub.
3. Import this repository into the existing Vercel project `markida-portfolio` (do not create a new Vercel project).
4. Set Framework Preset to `Other` if Vercel asks. Build Command and Output Directory can remain empty/default for this static HTML site.
5. After the Git connection is configured, pushes to the production branch will trigger deployments.

## Important note about editable site content

The existing website uses browser-local storage (localStorage / IndexedDB) for some edits and uploaded media. Changes saved only in a browser are not automatically committed to this repository and are not synchronized to other visitors or devices. To publish changes to everyone using this workflow, edit the actual site source/assets in this repository and push the changes. A shared online editing CMS would require a separate backend such as Supabase.
MARKIDA - GitHub auto deployment test
