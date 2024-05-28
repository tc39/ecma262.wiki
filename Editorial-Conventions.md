## General Principles

*TODO*

### Ecma TOOLS-011

Ecma maintains a "standard for standards", TOOLS-011, available on [the Ecma documents server](https://members.ecma-international.org/), which outlines many rules for presentation and text conventions for Ecma documents. Make a best effort to follow these rules, with the following exceptions:

* 6.2.14: Decimal fractions and large numbers

  We use a `.` (FULL STOP) for the decimal mark and a `,` (COMMA) for digit grouping, as this is the common convention for other web technology specifications, despite the [broad recommendation across standards-setting organisations](https://en.wikipedia.org/wiki/Decimal_separator#Current_standards).

* 6.2.15: Names of graphic characters and control functions

  We use [Unicode](https://www.unicode.org/versions/latest) for representation of text, not any of the listed Ecma standards for text encoding. Because of that, we follow Unicode conventions for character naming and code point references.

## Phrasing

* use [`%` notation](https://tc39.es/ecma262/#sec-well-known-intrinsic-objects) to infer to intrinsic objects, not "the initial value of"
* test for presence of a field using `_record_ has a/an [[X]] field`, not `_record_.[[X]] is present`
* use `a`/`an`/`a new` for creating and referencing values with identity; use `the` for referencing values without identity
* in an SDO invocation, use "the" before the SDO name iff all of the following hold:
  * the SDO name is a noun phrase
  * the SDO does not return a completion record
  * the SDO invocation does not occur within an AO invocation
* a grammar production "matches" some source text, and source text "is matched by" some grammar production; never the other way around

### Comparisons
* use `=`, <code>&ne;</code>, `<`, <code>&le;</code>, `>`, and <code>&ge;</code> for mathematical value and bigint comparisons (except in asserts); prefer `=` over <code>&ne;</code>
* use `is`, `is not`, `<`, <code>&le;</code>, `>`, and <code>&ge;</code> for number comparisons
* use `SameValue(..., ...) is *true*` for equality comparison of symbols (except well-known) / objects / unknown ECMAScript language values
* use `is` and `is not` for equality comparison of all other values, including booleans, strings, well-known symbols, null, undefined, enums, etc; avoid "is different from" or "is the same as"
* prefer "if a is either b or c" over "if a is b or a is c"; use "any of" in place of "either" when more than 2 options
* prefer "if a is c and b is c" over "if a and b are both c"
* presence in a List is tested with `_list_ contains _element_` or `_list_ does not contain _element_`, not `_element_ is an element of _list_` or `_element_ is in _list_`
* don't say `the value of _a_`; just use `_a_`
* prefer "if a or b" over "if a or if b"; prefer "if a and b" over "if a and if b"
* prefer "whose _ is _" over "whose _ is that of _"