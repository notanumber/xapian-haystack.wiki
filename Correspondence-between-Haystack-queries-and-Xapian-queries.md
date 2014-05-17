This page explains in detail the correspondence Xapian-Haystack performs between a query constructed in Haystack into a Xapian query.

### Notation
* Unstemmed term: a single word;
* Stemmed term: the [stem](https://en.wikipedia.org/wiki/Stemming) of the term (i.e. if word is Happiness, stem is happi). Represented by the term with a prefix `Z`;
* term in field: a term that belongs to a given field; represented by a prefix `X` followed by the field name in upper case and the term (can be stemmed or unstemmed).

All queries haystack [have a default filter `__contains`](http://django-haystack.readthedocs.org/en/latest/searchqueryset_api.html#field-lookups), i.e.
`filter(summary='FoO bar') == filter(summary__contains='FoO bar')`.

In Xapian-Haystack, `__contains` always join terms with an OR connector since an AND can be obtained by chaining `.filter()` one after the other. Because `__contains` is the default, we will not write it down.

## Fields 
### content query
Such as in `filter(content='FoO bar')`. Corresponds to a Xapian OR for every term in the query, both stemmed and unstemmed.

Example: `filter(content='FoO bar')` -> `FoO OR Zfoo OR bar OR Zbar`

Notice that this can match terms in specific fields since terms in fields are indexed both as terms (`<unstemmed term>` and `Z<stemmed term>`) and as field terms (`X<field_name><term>` and `ZX<field_name><stemmed term>`).

### field query
Such as `filter(summary='david this')`. Correspond to a Xapian OR for every term in the query, both stemmed and unstemmed within the field:

Example: `filter(summary='david this')` -> `XSUMMARYdavid OR ZXSUMMARYdavid OR XSUMMARYthis OR ZXSUMMARYthis`

## field filters
### exact
Such as `filter(summary__exact='david this')`. Corresponds to a Xapian PHRASE of unstemmed terms if more than one term or an exact match if one term.

Example: `filter(summary__exact='david this')` -> `XSUMMARYdavid PHRASE 2 XSUMMARYthis`
Example: `filter(content__exact='david')` -> `"david"`

### in
Such as `filter(summary__in=['david this', 'foo'])`. Corresponds to a OR join of exact matches on each term in the list.

Example: `filter(summary__in=['david this', 'foo'])` -> `(XSUMMARYdavid PHRASE 2 XSUMMARYthis) OR XSUMMARYfoo`