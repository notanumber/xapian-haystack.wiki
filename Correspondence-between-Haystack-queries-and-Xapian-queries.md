This page describes the correspondence Xapian-Haystack does between a query constructed in Haystack and a Xapian query.

### Notation
* unstemmed term: a single word
* stemmed term: the [stem](https://en.wikipedia.org/wiki/Stemming) of the term (e.g. the stem of `Happiness`, is `happi`). Represented by `Z<stemmed term>` (e.g. `Zhappi`).
* term in field: a term that belongs to a given field; represented by `X<field_name><unstemmed term>` or `ZX<field_name><stemmed term>` where `field_name` is the field name in uppercase (e.g. `ZXSUMMARYhappi`, `XSUMMARYhappiness`).

All haystack queries [have a default filter `__contains`](http://django-haystack.readthedocs.org/en/latest/searchqueryset_api.html#field-lookups), and the default filter is `content`. This means implies that

```python
filter('FoO bar') == filter(content='FoO bar') == filter(content__contains='FoO bar')
```

We use mainly 3 Xapian connectors: OR, AND and PHRASE, which you can find more details [here](http://xapian.org/docs/apidoc/html/classXapian_1_1Query.html#a7e7b6b8ad0c915c2364578dfaaf6100b). These **do not only form boolean statements**: they are more than that in the sense that two documents that match the same query will have different scores from the Xapian scoring algorithm.

## Fields
### content query
Such as `filter('FoO bar')`. Corresponds to a Xapian OR for every term in the sentence, both stemmed and unstemmed. Example:

```python
filter(content='FoO bar')  # FoO OR Zfoo OR bar OR Zbar
```

Notice that this matches terms in every field since terms in fields are also indexed as non-fielded terms.

### field query
Such as `filter(summary='david this')`. Corresponds to a Xapian OR for every term in the query, both stemmed and unstemmed, but restricted to the field. Example:

```python
filter(summary='david this')  # XSUMMARYdavid OR ZXSUMMARYdavid OR XSUMMARYthis OR ZXSUMMARYthis
```

## field filters
### exact
Such as `filter(summary__exact='david this')`. Corresponds to a Xapian PHRASE of unstemmed terms if more than one term in the sentence or an exact match if one term. Examples:

```python
filter(summary__exact='david this')  # XSUMMARYdavid PHRASE 2 XSUMMARYthis
filter(content__exact='david')  # ^david$
filter(summary__exact='david')  # XSUMMARY^david$
```

### in
Such as `filter(summary__in=['david this', 'foo'])`. Corresponds to a OR join of exact matches on each term in the list. Example:

```python
filter(summary__in=['david this', 'foo'])  # (XSUMMARYdavid PHRASE 2 XSUMMARYthis) OR XSUMMARY^foo$
```
