# Papagena Supervision Website

A static multilingual website built with Hugo.

This project uses the Hugo static site generator and the Magnolia Hugo theme as a base. The site is developed locally on macOS and can be deployed to a self-hosted Raspberry Pi web server using Hugo, rsync and Caddy.

## Tech Stack

- Hugo Static Site Generator
- Magnolia Hugo theme
- HTML / SCSS
- Caddy web server for deployment
- Raspberry Pi self-hosting setup

## Local Development

Start the local Hugo development server:

bash hugo server 

Build the static site:

bash hugo --minify 

The generated site will be written to:

text public/ 

## Project Structure

text . ├── assets/ │   ├── img/ │   └── scss/ ├── config/ │   └── _default/ │       └── config.toml ├── content/ │   └── de/ │       ├── _index.md │       ├── ablauf/ │       ├── angebot/ │       ├── arbeitsweise/ │       ├── datenschutz/ │       ├── impressum/ │       ├── kontakt/ │       └── ueber-mich/ ├── layouts/ │   ├── _default/ │   └── partials/ ├── static/ │   └── img/ └── themes/     └── Magnolia/ 

## Deployment Idea

Example deployment with rsync:

bash rsync -avz --delete public/ user@server:/path/to/site/ 

On the server, the generated static files can be served with Caddy.

## Notes

This repository contains the source files for a static Hugo website. Generated build output, local cache files, project dumps and operating-system metadata are excluded from version control.
