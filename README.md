# csv-search

A command-line tool in C++ and Qt that searches a CSV file by column and writes
the matching rows to a new CSV file.

## Usage

```sh
./csv-search -in <input_file> -exp <search_expression> -col <column_name> [-enc <encoding>] [-out <output_file>]
```

| Option | Meaning | Default |
| --- | --- | --- |
| `-in` | CSV file to search | required |
| `-exp` | Value to look for | required |
| `-col` | Name of the column to search in | required |
| `-enc` | File encoding | UTF-8 |
| `-out` | File for the matching rows | `out_file.csv` |

Example:

```sh
./csv-search -in customers.csv -col city -exp Belgrade -out belgrade.csv
```

To try it on test data, generate a file with
[csv-generator](https://github.com/perevozchiko/csv-generator).

## Build

Needs Qt 5 and qmake.

```sh
qmake csv-search.pro
make
```

Unit tests (Google Test) are in `tests/unitTest`.

## License

[MIT](LICENSE)
