File IO methods are declared in the header 'KanjiData.h'

## Format
The input file encoding is Utf8. In this version, std::locale and codecvt facets are used to read Utf8 into a wstring. Although the header codecvt is deprecated, this platform specific solution will be kept until the introduction of C++20, which should provide convenient conversion methods.

The text file contents are kanji compound data, one compound per line. Each row consists of values separated by semicolons:

``` kanji characters; reading; meaning; timestamp; level ```

where the first three values are strings, timestamp is time_t and level is a 32-bit unsigned integer.