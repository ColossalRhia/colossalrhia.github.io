---
layout: post
title: "Creating a Rosé Pine Blog"
date: 2026-12-15 17:46:00 +0100
categories: about
---

###### TL;DR: I wanted to make the theme myself, find out how Jekyll works.

Pretty simple, honestly.

1. Install `ruby-full`, `build-essential` & `zlib1g-dev`
2. Install Jekyll and Bundler from Ruby's `gem`
3. Create the basic `minima` template & list what was created (this also automatically fills `.gitignore` with loads of irrelevant files)
4. Configure `_config.yml`'s title, description and other boilerplate & remove minima from the `Gemfile`
5. Create the custom theme with `_data/navigation.yml`, `_layouts/default.html`, `_includes/head.html`, `_includes/header.html`, `_includes/footer.html`, `_layouts/page.html`, `_layouts/post.html`, `_layouts/home.html`, `/archive.md` and `assets/css/style.css`. Notice I used CSS instead of SASS (`.scss`), despite a GitHub workflow being capable of parsing `.scss` code
6. Import the Rosé Pine Moon theme colors to the CSS & give all the pages YAML (`.yml`) front matter
7. Check Jekyll's built-in health command (doctor) passes build (`bundle exec jekyll doctor`), then run build (`bundle exec jekyll build`) & check the generated HTML
8. Serve Jekyll with live reloads `bundle exec jekyll serve --livereload`
9. Write a semi-custom [workflow](https://github.com/ColossalRhia/colossalrhia.github.io/blob/main/.github/workflows/deploy.yml) to build and deploy the site

## Some notes:

- I did not manage to make the [archive](/archive) work properly. I also forgot to change the [about](/about) on the inital commit.
- The blog is actually a very bad, therefore ugly, implementation of the Rosé Pine Moon theme. To the Rosé Pine team: sorry.
- Posts are organised by filename dates, not an actually automated (or even using the front matter dates, which in turn makes them useless).
- Headers are huge and I don't like it. Might fix that in a future update, but honestly right now I'm considering moving the blog to a `/blog` slug and making the tld my "website".

### Taggz

###### yes, that is spelt wrong on purpose

ignore this part of the post.

<table style="min-width: 360px; overflow: scroll;">
    <tbody>
        <tr>
            <td style="padding: 10px; color: white; font-size: 12px; border-top: 1px solid whitesmoke; border-left: 1px solid whitesmoke; word-break: break-word;">about</td>
        </tr>
        <tr>
            <td style="padding: 10px; color: white; font-size: 12px; border-top: 1px solid whitesmoke; border-left: 1px solid whitesmoke; word-break: break-word;">technology</td>
        </tr>
        <tr>
            <td style="padding: 10px; color: white; font-size: 12px; border-top: 1px solid whitesmoke; border-left: 1px solid whitesmoke; word-break: break-word;">project</td>
        </tr>
    </tbody>
</table>
