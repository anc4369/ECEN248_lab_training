# ECEN248 Lab Training

> **Status:** in progress for Spring 2027

Hands-on training for ECEN248 TAs and peer teachers covering lab equipment, Vivado, and common student bugs.

- **Live site:** https://tamu-ecen248.github.io/ECEN248_lab_training/
- **Repository:** https://github.com/TAMU-ECEN248/ECEN248_lab_training
- **Companion site:** [ECEN248 Lab Troubleshooting](https://github.com/TAMU-ECEN248/ECEN248_lab_troubleshooting)

This README is for **instructors and lead TAs** who maintain the site.

---

## Access

Access works the same way as the troubleshooting site. The repository is **public**, and only **members of the `TAMU-ECEN248` organization** can make changes. For joining the organization and adding people, see the [troubleshooting README](https://github.com/TAMU-ECEN248/ECEN248_lab_troubleshooting#readme).

**Never commit private material** such as student information, grades, exam or quiz content, or passwords. Removing a file later does not remove it from the history.

---

## How the site works

- The site uses GitHub Pages' built-in **Primer** theme (`theme: jekyll-theme-primer` in `_config.yml`). It is a single-column layout with **no sidebar**. The whole training is one long page, `index.md`, with a **Contents** list at the top that jumps to each section.
- **GitHub Pages rebuilds the site automatically** every time something is pushed to `main`. You can watch progress in the repo's **Actions** tab.
- Pages settings are in **repo Settings → Pages**. The source should be *Deploy from a branch*, branch `main`, folder `/ (root)`.

### File layout

```
index.md                 The entire training page
images/                  Photos and screenshots used by the pages
files/248NeededFiles.zip Starter files students and TAs download
_config.yml              Site title and theme
README.md                This file (not shown on the site)
```

---

## Editing the site

Edit in the browser (pencil icon on any file) or clone and push from your computer:
```bash
git clone git@github.com:TAMU-ECEN248/ECEN248_lab_training.git
```

### Adding a new section
1. In `index.md`, add a `## Section Title` heading where it belongs, followed by its content and a `[↑ Back to contents](#contents)` link. Separate sections with a `---` line.
2. Add the section to the **Contents** list at the top. The link is the heading in lowercase, with spaces replaced by `-` and punctuation removed:
   ```markdown
   ## Lab 8 Part 1: Clock Divider      →   [Lab 8 Part 1: Clock Divider](#lab-8-part-1-clock-divider)
   ```
   Use `###` for subsections inside a section.
3. Put images in `images/` and embed them like the existing sections do:
   ```html
   <p align='center'><img src='images/your-image.png' width='75%'></p>
   ```

### Updating the starter files
Replace `files/248NeededFiles.zip` with the new version and keep the same filename, so links on the site keep working.
