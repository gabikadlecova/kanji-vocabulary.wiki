File IO methods are declared in the header 'KanjiData.h'. Streams required by those methods are created in 'iolib.h', precisely by an instance of the QObject class LibManip. The class provides interface between user (by providing message boxes and file dialogs) and data. It also sets up the locale.

The default path of the input file can be set in the [config file](./Configuration).

## Format
The input file encoding is Utf8. In this version, std::locale and codecvt facets are used to read Utf8 into a wstring. Although the header codecvt is deprecated, this platform specific solution will be kept until the introduction of C++20, which should provide convenient conversion methods.

The text file contents are kanji compound data, one compound per line. Each row consists of values separated by semicolons:

``` kanji characters; reading; meaning; timestamp; level ```

where the first three values are strings, timestamp is time_t and level is a 32-bit unsigned integer.