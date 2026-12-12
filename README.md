# Juntao Duan's academic homepage

**Live site:** [djt-hust.github.io/JTDuan.github.io/](https://djt-hust.github.io/JTDuan.github.io/)

## Update the homepage

Edit the Markdown file for the section you want to change:

- [Biography, contact details, and education](contents/home.md)
- [Publications](contents/publications.md)
- [Experience](contents/experience.md)
- [Awards](contents/awards.md)

Commit and push to `main`. GitHub Pages builds the homepage with Jekyll from `main` → `/(root)` and publishes the generated HTML. Check [Actions](https://github.com/DJT-hust/JTDuan.github.io/actions) for deployment status. There is no need to edit `index.html` for content changes. It controls layout, not section text, and visitors do not need JavaScript to load the text.

Use relative links for repository assets (for example, `static/assets/img/photo.jpg`), or full HTTPS URLs for external links. An empty experience or awards file hides that section and its navigation link. Keep `.nojekyll` absent so GitHub Pages runs Jekyll.

## Credits

Based on [Yixin Huang's personal homepage template](https://github.com/Yixin0313/personal-homepage-template), adapted from [Sen Li's academic homepage template](https://github.com/senli1073/senli1073.github.io). See the [MIT license](LICENSE).
