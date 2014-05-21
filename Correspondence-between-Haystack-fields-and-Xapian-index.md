For Xapian, a document is just a set of terms, which can or not have positional data (where the term is positioned in the document); a Xapian document does not contain any field in the Haystack sense.

Xapian-Haystack (XH) uses a specific schema to map Haystack fields to Xapian, and our objective here is to describe it.

The main idea XH uses is to index words in different ways depending on field it belongs to. Generally speaking, each word is indexed in 4 different ways:
* (unstemmed) term: a single word
    * Indexed as `<unstemmed term>`
    * Example: `Happiness`.
* stemmed term: the [stem](https://en.wikipedia.org/wiki/Stemming) of the term 
    * Indexed as `Z<stemmed term>`
    * Example: `Zhappi` (stem of `Happiness`)
* unstemmed term in the field
    * Indexed as `X<field_name><unstemmed term>` where `field_name` is the field name in uppercase 
    * Example: `XSUMMARYhappiness`
* stemmed term in the field
    * Indexed as `ZX<field_name><unstemmed term>` where `field_name` is the field name in uppercase 
    * Example: `ZXSUMMARYhappi`

See below how these are constructed for each field.

XH has 3 XH-specific fields:
* `id`: the unique identifier of the document:
    * Indexed as: `Q<app_name>.<model_name>.<instance_pk>`
    * Example: `Qmyapp.book.1`
* `django_ct`: the identifier of the django model
    * Indexed as: `CONTENTTYPE<app_name>.<model_name>`
    * Example: `CONTENTTYPEmyapp.book`
* `django_id`: the unique identifier of the django instance
    * Indexed as: `QQ<instance_pk>`
    * Example: `QQ1`

These are used for searches of the form `.filter(django_id=2)` or `.models('book')`; **XH automatically constructs the search with the correct prefix**.

To map Haystack fields to an index, we use the following information about the field:
* field  `type`: if it is a string, an integer, a float, a time, etc.
* field  `multi_valued`: if it is multi_valued or not.

### type `text`
Indexed by splitting the string into terms and index each term using the 4 ways described above. Additionally, XH stores the positional information of each term in the document.

### type `date`
Indexed by converting it to text (`%Y-%m-%d`) and store the term in 2 ways: the unstemmed version with and without field the prefix.

### type `datetime`
Indexed by converting it to text (`%Y-%m-%d %H:%m:%s`) and store the two terms in 2 ways: the unstemmed version with and without field the prefix. The positional information of both terms is stored.

TODO: continue


