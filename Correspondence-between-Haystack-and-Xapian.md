# Correspondence between Haystack and Xapian
Xapian-Haystack has to perform a correspondence between a query constructed in Haystack into a Xapian query.
This page explains in detail the correspondence Xapian-Haystack uses.

### Notation
* Term: a single word;
* term stem: the [stem](https://en.wikipedia.org/wiki/Stemming) of the term (i.e. if word is Happiness, stem is happi). Represented by the term with a prefix `Z`;
* term in field: a term that belongs to a given field; represented by a prefix `X` followed by the field name in upper case;

## Fields 
### content query
Such as in `filter(content='FoO bar')`. Corresponds to a Xapian OR for every term in the query, both stemmed and unstemmed.

Example: `filter(content='FoO bar')` -> `FoO OR Zfoo OR bar OR Zbar`

### field query
Such as `filter(summary='david this')`. Corresponds to a Xapian OR for every term in the query, both stemmed and unstemmed and limited to the field:

Example: `filter(summary='david this')` -> `XSUMMARYdavid OR ZXSUMMARYdavid OR XSUMMARYthis OR ZXSUMMARYthis`

## field filters
### exact
Such as `filter(summary__exact='david this')`. Corresponds to a Xapian PHRASE if more than one term, or a unstemmed match if one term.

Example: `filter(summary__exact='david this')` -> `XSUMMARYdavid PHRASE 2 XSUMMARYthis`
Example: `filter(content__exact='david')` -> `"david"`

### contains
Such as `filter(summary__contains='david this')`. Corresponds to a AND join of stemmed and unstemmed terms in the field.

Example: `filter(summary__contains='david this')` -> `(XSUMMARYdavid OR ZXSUMMARYdavid) AND (XSUMMARYthis OR ZXSUMMARYthis)`

### in
Such as `filter(summary__in=['david this', 'foo'])`. Corresponds to a OR join of exact matches on each term in the list.

Example: `filter(summary__in=['david this', 'foo'])` -> `(XSUMMARYdavid PHRASE 2 XSUMMARYthis) OR XSUMMARYfoo`