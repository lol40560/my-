# QUENTIN.NET static website

Unzip the package. Keep index.html, assets, icons, and scripts together.
Open index.html or serve this folder with any static web server. No build or API key is required.

- GitHub Pages: commit these files at the root of the branch or in its docs folder. Select the same branch and folder in Settings → Pages. Keep .nojekyll.
- Vercel: import the directory as an “Other” project. Use the directory itself as the output and leave the build command empty.
- Netlify: upload the unzipped directory as a manual deploy, or use it as the publish directory.
- Other hosting: upload the entire directory. All paths are relative, and page links use URL fragments.

Fictional addresses displayed in the virtual browser resolve inside this package. Guestbook messages stay in the visitor’s browser.
