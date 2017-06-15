This is the source code repository for the Something New website, found at https://somethingnew.org.uk. It's statically compiled with [Jekyll](https://jekyllrb.com), and hosted on [GitHub Pages](https://pages.github.com).

## Overview

The source is 100% open, and we welcome pull requests from anyone.

The site is made with Jekyll. However, it's probably one of the more complex Jekyll sites out there. Before getting too deep into editing it, it's a good idea to be familiar with [Jekyll and the way it works](https://jekyllrb.com/docs/home/).

The site is complex because it tries to be highly data-driven. We make heavy use of Jekyll [data files](https://jekyllrb.com/docs/datafiles/) and [collections](https://jekyllrb.com/docs/collections/). We also use [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) a lot. This is so that the data files the site is based on can live in their own clean repositories, with their own histories, and the site just renders them. We'll cover that in more detail below.

However, a lot of the files in the site are just plain Jekyll, so there's nothing too terrifying in them. Most logic is done in layouts, and the markdown/HTML files themselves tend to be kept fairly clean if at all possible.
