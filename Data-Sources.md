# Download it
We originally distributed our data using Dropbox but the bandwidth became prohibitive, so now we use Bittorrent. (Although this may not be a permanent situation.)

[Download the Latest Version (0.5.0)](https://dl.dropboxusercontent.com/u/92563044/watsonsim/torrent/0.5.0.torrent)

# What it contains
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
- Using [PostgreSQL](https://www.postgresql.org/) for the relational database dump, although whether it qualifies as indexed is debatable.