# SoCraTes UK - 2024
--------------------

Join the conversation in #ev_socratesuk and #org_socratesuk on [Slack](http://slack.softwarecrafters.org/).

Conference organised by the [Software Crafters Community](https://www.softwarecrafters.org/).


### Run website locally for development

If you want to make changes and raise a PR you can run
the website locally to see how your changes will look like.

Just follow the [official guide](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/)

To run the site locally:
```
bundle install
bundle exec jekyll serve --trace --incremental
```

If you don't want to install tools (or are running on windows where it's a pain), a command like the following helps bypass install issues (but runs more slowly):
```
# (Get Docker Desktop running in the background first) (described on my machine as Docker.app)
docker run -it --rm -p 4000:4000 \
  -v "$PWD":/srv/jekyll -v socrates-gems:/usr/local/bundle -w /srv/jekyll \
  -e BUNDLER_VERSION=2.6.9 ruby:3.3 \
  sh -c 'gem install bundler -v 2.6.9 && bundle install && bundle exec jekyll serve --host 0.0.0.0 --trace --incremental --force_polling'
```
- You can then visit http://localhost:4000/ in your browser
- It will automatically refresh in response to code changes
- The first run is slow because it installs the gems; they are cached in the `socrates-gems` Docker volume for later runs (`docker volume rm socrates-gems` to clear it)
- Why not the `jekyll/jekyll` image? It is no longer maintained, and its `latest` tag now ships Ruby 3.4, which the Jekyll 3.9 pinned by `github-pages` can't run on. The `BUNDLER_VERSION` override is needed because `Gemfile.lock` was bundled with Bundler 2.1.4, which crashes on modern Ruby.

### Get docker working on your machine

- You will need to install it...
- ...start with this: `brew install docker`
  - Not actually sure I needed this? Might have been superceded by the next step?
- ...then go to website: https://docs.docker.com/desktop/setup/install/mac-install/ 
  - You can skip the bit about setting up an account
- ...then get it running in the background
- Once you have run Docker Desktop you should be able to see “Engine running” in green, bottom left
- Then you should be able to run the `docker run` command (see above for the full command - it's quite long).
  - It's a good idea to keep this running in a separate terminal until you're sure you're done, just because if you stop it, it takes a little while to start it again.

### Deploy changes to the web

- The site is a Jekyll static site served by GitHub Pages from the `gh-pages` branch; `CNAME` sets the custom domain.
- When you push any changes to `gh-pages`, that will kick off a deploy - there is no separate deploy step. You’ll see a little orange dot at the top of the code window on github.com - click on that and you’ll see deployment progress
- There are no tests and no lint.

### Code structure

- **Home page** (`index.md`, layout `_layouts/front-page.html`): several sections stacked on top of each other. Each section is an html partial in the `_includes` folder, in this order: header → introduction → new-to-socrates → what-happens → sponsors → location → tickets → mailing-list → social → partner-events. To change a home-page section, edit its `_includes/*.html` partial, not `index.md`.
- **Other pages** (layout `_layouts/page.html`): selectable from the menu bar at the top of the site (`_includes/navbar.html`). Each menu item is a separate markdown file in the root folder with front matter `layout: page` - eg `tickets.md`, `location.md`, `code_of_conduct.md`.
- **`_config.yml` holds the conference data**, not just Jekyll settings: `event_details` (year/date/location), `sponsors` and `partner_events` are lists that the includes loop over. Update the yearly event info, sponsor list and partner-event calendar there, not in the HTML.
- Markdown pages can embed other markdown with `{% include_relative file.md %}` (e.g. `tickets.md` pulls in `links.md`). The markdown engine is `kramdown`.
- Static assets: `css/` (bootstrap + `custom/`), `js/` (bootstrap, jquery, plus `sponsorship.js` and `mersenne-twister.js`), `img/`.

### To upgrade jekyll

- Look at the [available versions](https://jekyllrb.com/news/releases/).
- Check the [latest version](https://pages.github.com/versions.json) that github pages supports
- Edit the jekyll version in the [Gemfile](Gemfile)
- Apply the update
```
bundle update
```
- Remember to also add the `Gemfile.lock` file to the commit
