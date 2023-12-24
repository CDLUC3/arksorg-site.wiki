# Editing arks.org Content

The source for the content on the `arks.org` site is held in the GitHub repository [arks-org/arks.github.io](https://github.com/arks-org/arks.github.io). The `main` branch of that repository rpresents the published content on `arks.org`.

The markdown source of the site is rendered to HTML using Jekyll.

The site is published to `arks.org` using the process described in [Updating Content](deploy).

While content may be edited directly in the GitHub site, a better experience for editors may be found by setting up the Jekyll renderer locally to verify edits appear as expected before merging the changes to the repository.

Edits to the site should be done on the `develop` branch, or for more extensive edits, create a branch of `develop`, then merge back to `develop` when ready. When ready to publish, the `develop` branch is merged to `main` and a new tag created to reflect the published version of the site. 

## Setting up Jekyll for Local Editing

TODO

