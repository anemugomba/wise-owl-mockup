# Wise Owl Group of Schools: clickable website mockup

A static, clickable preview of the proposed Wise Owl website. Plain HTML, CSS and a little JavaScript. No build step.

## Put it on GitHub Pages

1. Create a new repository on GitHub (public, or private on a paid plan).
2. Upload everything in this folder to the root of the repository, including the hidden `.nojekyll` file.
3. In the repository, go to Settings, then Pages.
4. Under "Build and deployment", set Source to "Deploy from a branch", choose `main` and `/ (root)`, and save.
5. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Pages

- `index.html` home
- `about.html` about us
- `schools/` one page per school (Preschool, Westgate Primary, Marondera Primary, Westgate High, Marondera High)
- `admissions.html` process, requirements, fees and uniform
- `apply.html` application form, goes to `thanks.html`
- `notice-board.html` news and calendar, with `news/end-of-year-message.html`
- `contact.html` campuses, maps, tour booking and message forms
- `portal.html` parent portal sign in, goes to `portal-dashboard.html`

## Notes

- Photos, crest and partner logos come from wiseowlschool.co.zw.
- Stats, fees, phone numbers, emails, events, news stories and the parent portal data are dummy content for the preview.
- Forms do not send anything; they move to the next page so the flow can be clicked through.
- The small "Design preview" badge is in `footer()`'s output on every page (`<span class="demo-flag">`). Delete that line in each page, or add `.demo-flag{display:none}` to `assets/css/site.css`, to hide it.
