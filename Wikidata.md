
# What is Wikidata?

Wikidata is a free, collaborative, multilingual, secondary database, collecting structured data to provide support for Wikipedia, Wikimedia Commons, the other wikis of the Wikimedia movement, and to anyone in the world [[1]](https://www.wikidata.org/wiki/Wikidata:Introduction).

Wikidata is,

* Free
* Collaborative
* Multilingual
* A secondary database
* Collecting structured data
* Support for Wikimedia wikis
* Anyone in the world can use.

# How does Wikidata work?

Wikidata represents a centralized storage for dynamic content of [Wikimedia Foundation](https://wikimediafoundation.org/). 
Wikidata repositories have items. Each item consists a label, a description and many aliases.
Each Item has an Item Identifier which starts with Q -> Q54.
Also Items have Statements which represents different characteristics with a property and a value.

![Wikidata Item](https://upload.wikimedia.org/wikipedia/commons/a/ae/Datamodel_in_Wikidata.svg)

# Work with Wikidata - SPARQL 

As far as I understand SPARQL is a specialized version of SQL for Wikidata. Let's dive in an example:

```
SELECT ?item ?itemLabel WHERE
{
     ?item wdt:P31 wd:Q146.
     SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
}
```

Variables start with ? -> item and itemlabels

Items with -> wd

properties with -> wdt
