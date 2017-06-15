There are four submodules in this project. To update them to the latest content, run `git submodule update --remote` and commit the result.

## manifesto

The simplest submodule, this just pulls in extra markdown content from the [OpenPolitics Manifesto](https://openpolitics.org.uk/manifesto), which is rendered under `/manifesto`. Layouts are set using the `defaults` in `_config.yml` (see the [Jekyll docs on frontmatter defaults](https://jekyllrb.com/docs/configuration/#front-matter-defaults) for more info).

## about/documents

Similar to the manifesto, this submodule pulls in content from the [Something New party constitution repository](https://github.com/SomethingNewUK/party-constitution), which contains legally-meaningful party documents, and which have specific restricted voting rules around changing - hence a different repository. The content is rendered under `/about/documents`.

## _data/finances

We publish our financial data openly, in CSV form, in the [finances repository](https://github.com/SomethingNewUK/finances). That repository is pulled in under the `_data` directory, so that we can render it nicely, provide download links, etc.

See the [repository's own README](https://github.com/SomethingNewUK/finances) for more details on the file structure itself, but in summary, there is a master `datapackage.json` file which contains a list of all other files within it, plus schema details.

The `/about/finances/index.md` file renders the content of that datapackage, including a list of all available files. 

Then, there is a file in `/about/finances` corresponding to each CSV file. These files are **empty**, and only exist so that an output file is created. The `finances`  layout does all the actual rendering of the CSV data.

## _data/popolo-data

We also publish structured data on candidates, elections, and so on, using the [Popolo](http://popoloproject.com/) standard. This data is in the [SomethingNewUK/popolo-data](https://github.com/SomethingNewUK/popolo-data) repository, and is included as a submodule under `_data`.

The popolo data is the **canonical source of truth** about the party, who runs it, and who our candidates are. For that reason, it is used to drive various parts of the site, so that we know the site and the data cannot diverge.

It is used to generate results and candidate lists, in `/results.html` and `candidates.html` respectively. It's also used to generate some information on the various people pages, under `_people`. See the details on that collection below.

The manipulation of this data is very messy, and involves a lot of hacking with [Liquid](http://liquidmarkup.org/), Jekyll's embedded code language (including a few bug workarounds). We're always trying to make it easier, but this is definitely the most complex part of the site.