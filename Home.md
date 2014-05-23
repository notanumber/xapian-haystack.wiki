Xapian-haystack aims to bring [Xapian](http://www.xapian.org/) search engine to the [Haystack](http://haystacksearch.org/) search API for [Django](http://docs.djangoproject.com/).

#### Haystack features supported

* Indexing
    * fields: `BooleanField`, `CharField`, `FloatField`, `DateField`, `DateTimeField`, `MultivaluedField`, `DecimalField`
    * spelling suggestions, word stems (multiple languages), literal words (e.g. url addresses)
    * boost of fields
* Search
    * `content` search in full document
    * search by fields
    * filtered search (`__contains`, `__in`, `__exact`, `__startswith`, all comparisons)
    * boost of terms
* Results
    * sort by field value, sort by score
    * custom result classes
* Aggregation (facets)
    * computed in Xapian: facets
    * computed in Python: date facets, query facets, multivalued facets

Apart from `__contains`, filters work in the same way as Django. `__contains` has no equivalence in Django since both Django [`__contains`](https://docs.djangoproject.com/en/dev/ref/models/querysets/#contains) and [`__search`](https://docs.djangoproject.com/en/dev/ref/models/querysets/#search) perform a boolean search, while Xapian uses a [BM25](http://en.wikipedia.org/wiki/Okapi_BM25) search.

#### Haystack features not supported

* Highlight (see issue #34)
* EdgeNgram and Ngram (see issue #117)
* Spatial search (not supported)