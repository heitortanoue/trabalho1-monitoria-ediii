# Binary Files
> *Assignment 1 for Data Structures III (SCC0607) - 2023/2*

![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)

This assignment stores structured data in a binary file and implements functionalities to manipulate that data.

## Structure

The output file consists of a header (occupying an entire disk page) and *n* records.
```c
// Number of bytes in a data record
#define TAM_REGISTRO 76
// Number of bytes in the fixed-size part of a record
#define TAM_REGISTRO_FIXO 21
```
```c
// Default character to pad unused record bytes
#define LIXO '$'
// Default flags for logical deletion
#define REMOVIDO '1'
#define NAO_REMOVIDO '0'
```

### Header

The header record contains the following fields:
- *status*: indicates whether the data file is consistent. Can take the values `'0'` (inconsistent) or `'1'` (consistent).
- *proxRRN*: indicates the next RRN to be inserted into the data file.
- *nroTecnologias*: indicates the number of unique (origin) technologies present in the data file.
- *nroParesTecnologias*: indicates the number of data records present in the data file.

#### Header Struct
```c
// Fixed size of 13 bytes
typedef struct {
    char status;
    int proxRRN;
    int nroTecnologias;
    int nroParesTecnologias;
} Cabecalho;
```

### Records

Data records have a fixed total size, containing fixed-size fields and variable-size fields. For variable-size fields, their length must be specified.
The fixed-size fields are defined as follows:
- *grupo*: 4-byte integer.
- *popularidade*: 4-byte integer.
- *peso*: 4-byte integer.
- *tamanhoTecnologiaOrigem*: 4-byte integer.
- *tamanhoTecnologiaDestino*: 4-byte integer.

The variable-size fields are defined as follows:
- *tecnologiaOrigem*: variable-length string.
- *tecnologiaDestino*: variable-length string.

Additionally, the following fixed-size control field is part of each record to manage logically deleted records:
- *removido*: indicates whether the record is logically deleted (`'1'` for logically deleted, `'0'` for active).

#### Record Struct
```c
typedef struct {
    int tamanho;
    char* string;
} StringVariavel;

// fixed size of 76 bytes
typedef struct {
    // control fields
    char removido;

    // content
    int grupo;
    int popularidade;
    int peso;
    StringVariavel tecnologiaOrigem;
    StringVariavel tecnologiaDestino;
} Registro;
```

## Features

### Create Table
Creates a table with the specified fields from a `.CSV` file and outputs a `.BIN` file:
```
1 [input-csv-filename] [output-bin-filename]
```
Outputs the result of the **`binarioNaTela` function**, provided by the instructor for grading.

### Select From
Prints all records from a `.BIN` file:
```
2 [input-bin-filename]
```
Example output:
```
OBJECTIVE-C, 4, 47, XCODE, 5
SWIFT, 4, 64, XCODE, 6
IPHONE, 4, 15, XCODE, 4
IOS, 4, 87, XCODE, 6
JSON, 6, 25, XML, 44
```

### Select Where
Prints all records matching the specified field filter(s):
```
3 [input-bin-filename] [number-of-filters]
[field1] [value1]
[...] [...]
```
Example input filtering records where `grupo == 3`, `popularidade == 14`, and `nomeTecnologiaOrigem == "AZURE"`:

```
3 binario8.bin 3
grupo 3
popularidade "14"
nomeTecnologiaOrigem "AZURE"
```

### Select RRN
Prints the record at a given RRN:
```
4 [input-bin-filename] [RRN]
```

## Running Locally

Clone the project:

```bash
  git clone https://github.com/heitortanoue/trabalho1-monitoria-ediii
```

Compile the code:

```bash
  make all
```

Run the code:

```bash
  make run
```

## Author

- [@heitortanoue](https://www.github.com/heitortanoue)

## License

[MIT](https://choosealicense.com/licenses/mit/)
