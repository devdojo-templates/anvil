# Anvil

<img src="./thumbnail.png" style="width:100%; height:auto" />

The Anvil template for DevDojo.

A brutalist-editorial site for an enterprise AI-agent product: a floating white nav pill on warm gray, a condensed display headline beside a block-built mark, a live work ledger on black, a scroll-snap use-case rail, hairline plans, and a split black-and-voltage close.

Seven pages: Home, Platform, Use cases, Use case, Plans, Blog and Blog post.

It is written in the HTML syntax of
[DevDojo Framework](https://github.com/thedevdojo/framework).

## What is in it

```
public/              served as it is: images, js, favicon.svg, robots.txt
src/
  pages/             one file for each page
    blog/[posts.slug].html          one page for each entry of posts
    use-case/[useCases.slug].html   one page for each entry of useCases
  components/
    layouts/main.html              the page frame: head, nav, footer
    layouts/post.html              another page frame
    layouts/run.html               another page frame
    sections/                      the sections pages are made of
    footer.html, nav.html          parts every page shares
  data/
    site.json                      the site's name, navigation and settings
    collections/*.json             capabilities, decideChecks, decideSpec, executeChecks, executeSpec, faq and the rest
  css/site.css       the theme: colours, type and motion
  design.md          the design notes
template.json        how DevDojo lists the template
thumbnail.png        the picture DevDojo shows for it
```

A section is a file in `src/components/sections/`. It names what it takes in
`<Props />`, and the `.yml` beside it says how DevDojo's editor shows those
fields.

## Running it

With the `devdojo` command from DevDojo Framework:

```bash
devdojo serve
```

serves the site at `http://localhost:8000` and reloads the page as you edit.

```bash
devdojo lint .
```

checks every page and prints anything that does not compile.
