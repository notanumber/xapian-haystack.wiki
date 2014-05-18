This page documents the main changes delivered on the different releases of Xapian-Haystack.


### 2.0 (planned, on development)
#### New features
* Support for Haystack 2.X `__contains` - queries now work as expected from Haystack 2.X; see [#98](https://github.com/notanumber/xapian-haystack/issues/98)
* Support for Haystack 2.X `AutoQuery` - AutoQuery is now parsed to Xapian query and correctly used; see [#101](https://github.com/notanumber/xapian-haystack/issues/101)
* Support for facets on the Xapian side -  (restricted to non-ranged facets, see #56)
* Support for Python 3 - you can now use Xapian-Haystack both on Python2.7.3+ and Python3.2+

#### Deprecations
* Deprecate datetime.microseconds indexation; details in [#126](https://github.com/notanumber/xapian-haystack/issues/126)

#### Haystack support
Xapian-Haystack no longer officially supports Haystack 1.X.