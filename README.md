<div align="center">
  <!-- Logo and Title -->
  <img src="https://github.com/user-attachments/assets/3d1706f9-690d-4173-8e2d-98cc8168826e" alt="logo" width="30%"/>
  <h1>Ashurbanipal</h1>
  <p>Open Library Database for BookImport module to import remote sources</p>
<img src="https://img.shields.io/github/repo-size/oehrasa/Oehrasa-Bookies-Addon?style=flat&color=blue" alt="Repo Size">
<a href="https://github.com/oehrasa/Oehrasa-Bookies-Addon/commits/main"><img src="https://img.shields.io/github/last-commit/oehrasa/Oehrasa-Bookies-Addon?logo=github&color=yellow&style=flat" alt="Last commit"></a>
</div>

## Links

- Visit the Meteor Client Addon: [Bookies-Addon](https://github.com/oehrasa/Oehrasa-Bookies-Addon)
- Python script that makes this possible: [Auto-Written-Book](https://github.com/oehrasa/Auto-Written-Book)

## Contributing books

This repo is the public library served at https://oehrasa.github.io/Ashurbanipal.
`main` is publish-only; open PRs against `staging`.

- Accepted in v1: Project Gutenberg texts (US public domain) only.
- Submit `submissions/<id>/raw.txt` + `submission.json`; the raw text is cleaned by the maintainer's publish step.
- CI validates file types, size, UTF-8, control/bidi characters, the schema, the hash, and that nothing outside `submissions/` changed.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full rules and the submission steps.
