# Decisions

What we chose, why, and what we rejected. Newest at the bottom.

## 1. Astro on GitHub Pages

- **Chose:** Astro, a tool that turns source files into plain HTML pages,
  hosted on GitHub Pages.
- **Why:** a blog is mostly text, so pages can be built ahead of time and
  served as simple files. Astro supports Markdown, which future posts will
  use. Hosting is free and lives next to the code.
- **Rejected:** no alternatives were compared; the stack was set at the
  start of the project.

## 2. The home page is a single file

- **Chose:** content and styling together in `src/pages/index.astro`, with
  no config files until something needs them.
- **Why:** there is only one page, and it can be read in one place.
- **Rejected:** a shared layout and CSS file (nothing to share yet), and
  Astro's starter template (adds files we don't need yet).
- **Revisit when:** a second page needs the same design.

## 3. Search engines may list the site

- **Chose:** no `noindex` tag, so search engines are allowed to list the
  page.
- **Why:** the blog is public, and being found through search is fine even
  while it is small.
- **Rejected:** adding `noindex` until there are posts, which was the
  original plan.

## 4. Publish with Astro's official GitHub action

- **Chose:** a GitHub Actions workflow that uses `withastro/action` to
  build the site and `actions/deploy-pages` to publish it.
- **Why:** the workflow stays short, the Astro team maintains the build
  step, and the live site always matches `main`.
- **Rejected:** writing every build step ourselves (more to maintain), and
  building on a personal computer (easy to forget, can differ from `main`).

## 5. The address is liel-sabag.github.io/liel.log/

- **Chose:** the free address GitHub gives a repo named `liel.log`.
- **Why:** it costs nothing and keeps the repo name.
- **Cost:** internal links must include `/liel.log/`.
- **Rejected:** renaming the repo to get a shorter address, and buying a
  domain (yearly fee; can still be added later).
