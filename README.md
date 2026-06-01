# This is the branch containing an example site for the [Magnolia Hugo Theme](https://github.com/ololiuhqui/magnolia-free-hugo-theme/tree/main)
# Papagena Supervision Website

A static multilingual website built with Hugo.

This project uses the Hugo static site generator and the Magnolia theme as a base. The site is developed locally on macOS and can be deployed to a self-hosted Raspberry Pi web server using Hugo and rsync.

## Tech Stack

- Hugo Static Site Generator
- Magnolia Hugo theme
- HTML / SCSS
- Caddy web server for deployment
- Raspberry Pi self-hosting setup

## Local Development

Start the local Hugo development server:

```bash
hugo server

The site structure is shown below:

```
├── assets
│   └── scss
│       ├── custom.scss
│       ├── custom-variables.scss
│       └── main.scss
├── config
│   └── _default
│       ├── config.toml
│       └── languages
├── content
│   ├── en
│   │   ├── _index.md
│   │   ├── pages
│   │   ├── posts
│   │   ├── profile.webp
│   │   └── tags
│   └── it
│       ├── _index.md
│       ├── pages
│       ├── posts
│       ├── profile.webp
│       └── tags
└── themes
    └── Magnolia
```
