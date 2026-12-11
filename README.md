# Port to Commons, 2126

An interactive collage of the Port of Providence in 2126, by Mai-Han.

- `index.html` is the Commons (the main page).
- `history.html` is "Before the Commons", the history of the Port.
- All the `.webp` files are the images both pages use.

## Put it online with GitHub Pages

1. Create a repository on GitHub (for example `port-to-commons`). It can be public.
2. On the repository page, choose **Add file → Upload files**. Drag in everything in this folder and commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*. Choose the `main` branch and the `/ (root)` folder, then save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/port-to-commons/`.

To update the site later, upload the changed files with the same names and commit. GitHub replaces the old ones.

## Shared field notes

Beings, missions and notes that visitors add are saved to the Supabase project `porttocommons`, so everyone sees the same port.
If Supabase can't be reached, the page falls back to saving in the visitor's own browser.
You can see, hide or delete entries in the Supabase dashboard under **Table Editor → pieces**. To hide an entry, set `hidden` to true.
