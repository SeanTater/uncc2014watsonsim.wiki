Since this is a knowledge-based application, we need serious sources of knowledge in order to power it. So there's a lot of data and a lot to download. We try to make it easy to setup, just two steps. But depending on your connection and machine, these two steps could take _quite some time_.

## The Local Indexes (Indri, Lucene and Jena)
We distribute our data on Dropbox but occasionally we get throttled. Report an issue (on the right) if there are problems. Just download the [data/ archive](https://dl.dropboxusercontent.com/u/92563044/watsonsim/data-snapshot.tar.xz) and extract it into the already existing data/ directory, overwriting if necessary.

## The Relational Database
Depending on the scale of the installation, you may prefer to use the [Postgres database backup](https://dl.dropboxusercontent.com/u/92563044/watsonsim/data-snapshot.pgdump), but we recommend using the [SQLite database-in-a-file](https://dl.dropboxusercontent.com/u/92563044/watsonsim/data-snapshot.db.xz) until you are sure you have outgrown it. (Unpack it first though; it's compressed to save bandwidth.)

## What all we are using
Our data comes from several sources, including:
- [Wikipedia, Wiktionary and Wikiquotes XML dumps](https://en.wikipedia.org/wiki/Wikipedia:Database_download), from which we gather and use:
 - Articles, contiguously and separated into paragraphs
 - Links, including source, target, label, and count
 - Redirects, target and source
- [Wikipedia pageview statistics](https://en.wikipedia.org/wiki/Wikipedia:Pageview_statistics), used as a scorer
- Full texts of Shakespeare
- [Bing Search](https://datamarket.azure.com/dataset/bing/search) (several thousand queries are cached in the database, to reduce traffic and to enable reproducability)
- [The DBPedia ontologies, as well as English labels, instance types, and short abstracts.](http://wiki.dbpedia.org/Downloads2014)

We also have pre-indexed these in the archive:
- Using [Indri](http://www.lemurproject.org/indri.php) search on all the articles and paragraphs
- Using [Lucene](https://lucene.apache.org/) on articles, paragraphs, and DBPedia labels
- Using [Jena](https://jena.apache.org/) on everything else we downloaded from DBPedia.
- Using [PostgreSQL](https://www.postgresql.org/) and [SQLite](sqlite.org) for the relational database dump, both containing many tables indexed in several ways.