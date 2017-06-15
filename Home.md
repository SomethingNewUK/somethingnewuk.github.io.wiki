# Something New Website

This is the source code repository for the Something New website, found at https://somethingnew.org.uk. It's statically compiled with [Jekyll](https://jekyllrb.com), and hosted on [GitHub Pages](https://pages.github.com).

## Working on the site

The source is 100% open, and we welcome pull requests from anyone.

The site is made with Jekyll. However, it's probably one of the more complex Jekyll sites out there. Before getting too deep into editing it, it's a good idea to be familiar with [Jekyll and the way it works](https://jekyllrb.com/docs/home/).

The site is complex because it tries to be highly data-driven. We make heavy use of Jekyll [data files](https://jekyllrb.com/docs/datafiles/) and [collections](https://jekyllrb.com/docs/collections/). We also use [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) a lot. This is so that the data files the site is based on can live in their own clean repositories, with their own histories, and the site just renders them. We'll cover that in more detail below.

However, a lot of the files in the site are just plain Jekyll, so there's nothing too terrifying in them. Most logic is done in layouts, and the markdown/HTML files themselves tend to be kept fairly clean if at all possible.

### Building the site locally

You will ideally need Ruby `2.4.1`, though other Rubies >=2 should work. We recommend using [rbenv](https://github.com/rbenv/rbenv#installation) to manage Ruby versions.

Install dependencies with `bundle install`.

To build the site, run `bundle exec jekyll build`. This will create a statically compiled version in `_site`.

To preview the site and develop live, run `bundle exec jekyll serve`. Then visit [localhost:4000](http://localhost:4000) to see the site in a browser.

NOTE: because of the various complexities of the site, it's *slow* to build. It takes around 20 seconds on a Macbook Pro. We're trying to make it faster.

### Deploying changes

Because the site uses GitHub pages, there is no deployment step. Just push the changed source code (though ideally do a pull request for changes so they can be reviewed), and GitHub will do the rest.