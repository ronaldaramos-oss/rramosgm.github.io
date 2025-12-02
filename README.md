# 🌐 My Simple Web Page: Using Jekyll and GitHub Pages

This page details the creation of a simple, single-page website using the Jekyll static site generator, hosted on GitHub Pages.

---

## 1. Installation and Setup of the Framework (Jekyll)

Jekyll was used as the framework/generator. Since this site is hosted on GitHub Pages, the "installation" was handled entirely by GitHub's services.

* **Framework Used:** Jekyll (via GitHub Pages).
* **Setup Steps:**
    1.  A new GitHub repository was created and named according to the **User Page** convention: `rramosgm.github.io`.
    2.  This special naming automatically enables **GitHub Pages** for the site, eliminating the need for manual setup in Settings.
    3.  A Jekyll theme was selected (see section 2) to handle the page styling.

---

## 2. How the Page Was Built

The page content is rendered from this single `README.md` file.

* **Content Creation:** All the text on this page was written using **Markdown** syntax within the repository's main `README.md` file.
* **Styling (The Build):** The page structure, headers, and visual style were applied by the official Jekyll theme configured in the `_config.yml` file.
* **Deployment:** GitHub Pages automatically reads the Markdown, processes it using Jekyll, and publishes the final HTML site whenever the `main` branch is updated.

---

## 3. Difficulties Encountered and Solutions

* **Difficulty:** Initially, the repository only showed the content as plain text, not a styled webpage.
* **Solution:** I realized I needed to explicitly select a theme for Jekyll to apply styles. This was solved by adding a `_config.yml` file and specifying a supported theme like `jekyll-theme-minimal`.

---

* **Commit:** Scroll down and click the green **"Commit new file"** button.

### 2. Create the `_config.yml` File (Theme Setup)

You need this file to tell Jekyll to use a nice theme, otherwise your page will look very plain.

* **Action:** Go back to the main repository page (`Code` tab) and click the **"Add file"** dropdown > **"Create new file"**.
* **File Name:** Name the new file `_config.yml`
* **Content:** Paste this to enable the clean **Minimal** theme:

```yaml
title: My Web Dev Project Page
description: Installation and Build Process using Jekyll
theme: jekyll-theme-minimal
