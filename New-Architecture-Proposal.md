# Shift2Bikes New Architecture

Goals:
* Ease of onboarding new developers
* Few technologies
* Simple ops
* Modern patterns

# Static content
The primary site content will be generated from markdown (or other) files hosted in a repository. A static site generator will process these front-matter files through templates to produce the final html.

## Hosting
Netlify provides workflow tools to do the above static site generation processes, as well as servers to host the resulting files.

## Editing
Netlify CMS is a single page app we embed into our codebase. It provides authentication and WYSIWIG editors to edit our repository. When a page is edited the site is regenerated.

## Theming
Netlify uses the hugo static site generator, which has broad theming support. A base theme will be choosed to provide an html base to customize from. A CSS library will be used to minimize custom css needed.

# Calendar
Static sites are not good at rapidly changing interactive content, such as our calendar. Instead we will embed javascript into our static site which will retrieve and display calendar posts.

## Single Page Application
The display and editing interface will be implemented as a vue application based on the current vue branch.

### Authentication
Currently a secret edit url is emailed to the user via their provided email address

## Backend
In order to minimize languages involved node+express will be used on the backend, replacing the current php code.

### Backend Hosting
A simple VPS provider will host our database, node backend, and uploaded images.

# Development
All services (static generator, node, db, etc.) will be integrated into a single docker-compose file with a single command abstraction.

Examples:
```
./shiftcal bootstrap - checks dependencies and load a database dump
./shiftcal start - starts the entire system
./shiftcal stop - stops the entire system
./shiftcal generate - Regenerates the static site
```

## Team coordination
Github projects and issues will be used to track tasks and coordinate effort.

## Changeover
The new db schema will be different than the old one, the bootstrap command will be able to source an old dump for the new db. At a specified date the last changeover will occur and the new database will be used.