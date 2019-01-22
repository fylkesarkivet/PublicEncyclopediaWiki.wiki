# Raw data

Article metadata from our [web archive](https://leksikon.fylkesarkivet.no/ and https://encyclopedia.fylkesarkivet.no/) is publically available as [raw data](https://en.wikipedia.org/wiki/Raw_data). It is available as open [linked data](https://en.wikipedia.org/wiki/Linked_data) in the format of [RDF Turtle](https://www.w3.org/TR/turtle/).

## Permanent identifier

Each article (thing/resource) has a permanent identifier that is globally unique. It comes in the form of an [Internationalized Resource Identifier (IRI)](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier). The permanent identifier makes it possible to link to our articles from any system.

Example:

```
https://resource.fylkesarkivet.no/article/d089f86a-55a7-4bb5-a3be-35858b217f56#
```

### Permanent identifier link redirect

Any request to a permanent article identifier will redirect to our publicly available presentation page for the article, unless the request ask for "Content-Type", "text/turtle", in the header.

“Content-Type: text/turtle” requests will redirect to the public available metadata we have about the article. Example:

```
https://article-raw-data.fylkesarkivet.no/article/rdf-turtle/d089f86a-55a7-4bb5-a3be-35858b217f56
```

## Article list

This resource list all articles in the web archive:

```
https://article-raw-data.fylkesarkivet.no/article/rdf-turtle/version-code-graph
```

### Version code

Each identifier comes with a metadata version code. It changes when metadata about the thing have changed in our web archive.

Example:

```
<https://resource.fylkesarkivet.no/article/d089f86a-55a7-4bb5-a3be-35858b217f56#> <https://ontology.fylkesarkivet.no/article#DataVersion> "2018-11-16T13:51:56".
```

### Q: What articles are listed in the graph?

A: All published articles are listed in the graph.

### Q: How are deleted articles detected?

A: Deleted articles will just disappear from the list.

## Ontology

The ontology contains a taxonomy in which the articles are ordered:

```
https://article-raw-data.fylkesarkivet.no/article-ontology
```

### Taxonomy

Example:

```
:Accommodation a owl:Class;
   rdfs:label "Accommodation"@en,
              "Losji"@no;
   rdfs:subClassOf :Building.
```

## Parse RDF Turtle format

In order to parse the [RDF Turtle format](https://www.w3.org/TR/turtle/), we recommend using [dotNetRDF](http://www.dotnetrdf.org/), a complete library for parsing, managing, querying and writing RDF. See their [documentation on GitHub](https://github.com/dotnetrdf/dotnetrdf/wiki) for examples on how to do this.

## Data set profiles

This data set is published trough these profiles:

* [This publicly available GitHub wiki document](https://github.com/fylkesarkivet/PublicEncyclopediaWiki/wiki/Raw-data)
* [Åpne offentlige data i Norge (data.norge.no)](https://data.norge.no/data/sogn-og-fjordane-fylkeskommune/metadata-om-kulturhistoriske-artiklar-fr%C3%A5-fylkesarkivet-i-sogn)
* [Felles datakatalog (fellesdatakatalog.brreg.no)](https://fellesdatakatalog.brreg.no/datasets/83e3b8a5-cb11-4b6c-8872-6a873952584d)

## Data set included in services

This data set is presented as content through these services:

* [Kulturhistorisk leksikon](https://leksikon.fylkesarkivet.no/)
* [Cultural History Encyclopedia](https://encyclopedia.fylkesarkivet.no/)
* [Skulen min](http://www.skulenmin.no/)
* TODO: Reestablish data stream to [Europeana Collections (europeana.eu)](https://www.europeana.eu/portal/en)