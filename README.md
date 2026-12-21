This is the source code to Anxing Xiao's public academic website: https://anxingxiao.com/.


## Styles

Pages load the prebuilt `styles/tailwind.css` followed by `styles/globals.css`. Individual posts also load `styles/blog.css` for the article content.
GitHub Pages serves these files directly; no server-side build is needed.

After adding or changing Tailwind classes in HTML or inline JavaScript, rebuild:

```sh
npm ci
npm run build:css
```

Commit the generated `styles/tailwind.css` together with the HTML changes.
Edit the custom stylesheets and leave the generated CSS to the build.
