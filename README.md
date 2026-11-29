# Investigating Native American Art at the Metropolitan Museum of Art

In recent years, I have become interested in observing the representation of indigenous cultures in museum collections, and how non-western cultures are often underrepresented in the data because of cataloguing standards that often favor western traditions. For this project, I wanted to observe what I could find in the **[The Met API](https://metmuseum.github.io/)** as it related to their Native American Art collections. 



## Why Have I chosen This Topic?

Before 2023, The Metropolitan Museum of Art seems to not invest the same amount of resources towards collections in the museum containing Native American Art. Since then, it has hired two new positions:

- [The Met Touted Her as Its First Native American Curator. Amid Criticism, She Quietly Left.](https://www.artnews.com/art-news/news/patricia-marroquin-norby-met-museum-curator-departure-1234779468/) — The Associate Curator of Native American Art position has been vacant since 2025. Other research and community partner roles related to ingigenous artwork stewardship at large are filled, such as NAGPRA Coordinator & Community Liaison, Research Associate of the American Wing and Head of Provenance Research. 
- [Is the Metropolitan Museum of Art Displaying Objects That Belong to Native American Tribes?](https://www.propublica.org/article/the-met-museum-native-american-collections) — The article highlights gaps in provenance and slow progress in its research and outreach to tribes. This article was written in 2023, and the museum hired its first NAGPRA Coordinator & Community Liaison and first Head of Provenance Research in 2024. 

Are the gaps in geographic origins as wide as the article portrays it, or has the Met managed to close the gaps in two years? What information is readily present in the Met API and what is not? If information is present, is it presented in a easily understandable format?

## Scope of the Project

In this project, I will use Python tools to analyze the indigenous artwork information in the Met API. The majority of the analisis will focus on the geographic information provided in the API. For the scope of this project I will focus on only the artworks made in, originated from, or attributed to North America. 

- The emphisis of this project will be placed on [federally recognized Native American tribes the United States](https://en.wikipedia.org/wiki/List_of_federally_recognized_tribes_in_the_contiguous_United_States). 
- **`README.md` is the home page.** If there's no `index.md` in the repo, GitHub Pages uses `README.md` as the landing page.
- **Linking between pages is just a normal Markdown link.** Write `[About the Project](about.md)` and GitHub Pages rewrites it to `about.html` when it builds the site. Because the link points to the `.md` file, it also works when browsing the repo on GitHub.com.
- **No front matter required.** You don't need the `---` block some Jekyll tutorials show at the top of each file. Each page's first `# Heading` is used as its title.
- **`_config.yml` controls site-wide settings.** In this repo it only sets the site title, description, and theme. Try changing the `theme:` line to another [supported theme](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll/) such as `jekyll-theme-cayman`.

## Publishing Your Site on GitHub.com

1. **Make your own copy.** [Navigate to this repo on github.com.](https://github.com/craigfahner/664-pages-template). Click **Use this template → Create a new repository** at the top of this repo on GitHub.com (or fork it). Give the repository a name; it will become part of your site's URL.
![template](template.png)
2. **Turn on GitHub Pages.** In your new repo, go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **GitHub Actions**. (The workflow in `.github/workflows/pages.yml` builds the site, including the JupyterLite notebook. If its first run failed because Pages wasn't turned on yet, open the **Actions** tab and re-run it.)
3. **Wait for the build.** Open the **Actions** tab to watch the "Build and deploy site" workflow. It usually takes a few minutes.
4. **Visit your site.** It will be at:

   ```
   https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
   ```

   The link also appears at the top of **Settings → Pages** once the site is live.
5. **Edit and push.** Any change pushed to `main`, including edits made directly on GitHub.com with the pencil icon, rebuilds the site automatically.

## Adding a New Page

1. Create a new file ending in `.md`, for example `gallery.md`.
2. Start it with a heading: `# Introduction`.
3. Link to it from this README: `[Introduction](introduction.md)`.
4. Commit and push. The new page appears on the site after the next build.

## Troubleshooting

- **404 on the site?** Make sure Pages is enabled (step 2 above) and the build in the **Actions** tab finished with a green check.
- **A link is broken?** Check the filename's spelling and capitalization. `About.md` and `about.md` are different files.
- **Changes aren't showing?** Wait for the build to finish, then hard-refresh your browser (Shift + Reload).
