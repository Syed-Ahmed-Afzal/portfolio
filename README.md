# Syed Ahmed Afzal: Portfolio

Static site (no build step). Files:

- `index.html`: the whole site (HTML, CSS, JS)
- `assets/syed-ahmed-afzal.jpg`: profile photo
- `assets/og-image.jpg`: link-preview image
- `assets/Syed_Ahmed_Afzal_CV.pdf`: CV for the "Download CV" button
- `vercel.json`: clean URLs and asset caching

## Deploy on Vercel

1. Push this folder to a new GitHub repository.
2. On vercel.com: Add New → Project → import the repository.
3. Framework preset: **Other**. Leave build command and output directory empty. Deploy.

Without GitHub: `npm i -g vercel`, then run `vercel --prod` inside this folder.

To update the CV, replace `assets/Syed_Ahmed_Afzal_CV.pdf` with a file of the same name.
