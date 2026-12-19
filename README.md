# Lossless Text Compressor & Decompressor

**Project 5 --- Python String Processing**

## Project Overview

The Lossless Text Compressor & Decompressor is a command-line Python
application that compresses text files using the Run-Length Encoding
(RLE) algorithm and restores them to their exact original content.

The main goal is to reduce repeated characters while guaranteeing **zero
data loss**. The application also handles digits, backslashes, spaces,
punctuation, Unicode text, and malformed compressed input.

## Features

-   Lossless text compression using Run-Length Encoding.
-   Exact decompression of compressed text.
-   Support for multi-digit run counts, such as `12A`.
-   Escape handling for literal digits (`0–9`) and backslashes (`\`).
-   Support for spaces, punctuation, and newline characters.
-   Compression statistics: original size, compressed size, characters
    saved, and percentage saved.
-   Warning when the encoded result is larger than the original text.
-   Corrupted-input detection with clear error messages.
-   File-based input and output.
-   Built-in tests and separate test data files.
-   No third-party Python packages required.

## How the Compression Format Works

Each group of consecutive identical characters is encoded as:

``` text
<count><character>
```

For example:

  Original text     Compressed text
  ----------------- ------------------
  `AAAAABBBCCDAA`   `5A3B2C1D2A`
  `WWWWB`           `4W1B`
  `Room 1000`       `1R2o1m1 1\13\0`

Digits and backslashes in the original text are prefixed with a
backslash so that the decoder does not confuse them with run counts.

For example, in `Room 1000`, the literal digit `1` is encoded as `\1`,
and each literal `0` is encoded as `\0`.


##Project presentation## [Text_Compressor_Project_Presentation (2).pptx](https://github.com/user-attachments/files/36584656/Text_Compressor_Project_Presentation.2.pptx)
##VIDEO## https://drive.google.com/file/d/1ruSw6i57yaWMAZCE_6bk56Lb1ILaCNcJ/view?usp=drive_link


## Project Structure

``` text
text_compressor_project/
│
├── compressor.py
├── README.md
├── requirements.txt
├── .gitignore
│
├── examples/
│   └── raw_input.txt
│
└── tests/
    ├── test_compressor.py
    ├── inputs/
    ├── expected_compressed/
    ├── expected_restored/
    ├── 01_letters_without_count.txt
    ├── 02_trailing_count.txt
    ├── 03_zero_count.txt
    ├── 04_missing_character.txt
    ├── 05_trailing_escape.txt
    └── 06_count_not_at_start.txt
```

## Requirements

-   Python 3.9 or newer.
-   No external libraries are needed.

Check your Python version:

``` bash
python --version
```

## Installation

1.  Download or clone the project repository.
2.  Extract the ZIP archive if you downloaded it as a ZIP file.
3.  Open the project folder in VS Code, PyCharm, or another Python IDE.
4.  Open a terminal in the project folder.

Clone from GitHub (replace the URL with your repository URL):

``` bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd text_compressor_project
```

## How to Use

### 1. Compress a text file

``` bash
python compressor.py compress examples/raw_input.txt compressed.txt --report stats_output.txt
```

This command: - Reads `examples/raw_input.txt`. - Compresses its
content. - Saves the encoded result in `compressed.txt`. - Saves
compression statistics in `stats_output.txt`.

### 2. Decompress a file

``` bash
python compressor.py decompress compressed.txt restored.txt
```

This command restores the original text and saves it in `restored.txt`.

### 3. Run built-in tests

``` bash
python compressor.py test
```

The built-in tests check valid text examples and malformed compressed
strings.

### 4. Run the automated unit tests

``` bash
python -m unittest discover -s tests -v
```

## Example

Input file (`raw_input.txt`):

``` text
AAAAABBBCCDAA
WWWWWWWWWWWWBWWWWWWWWWWWWBBB
Room 1000
```

Run compression:

``` bash
python compressor.py compress raw_input.txt compressed.txt --report stats_output.txt
```

Example compressed content:

``` text
5A3B2C1D2A
12W1B12W3B
1R2o1m1 1\13\0
```

Run decompression:

``` bash
python compressor.py decompress compressed.txt restored.txt
```

The content of `restored.txt` must be exactly the same as the original
input file.

## Compression Statistics

The application calculates:

-   **Original size** --- number of characters in the original text.
-   **Compressed size** --- number of characters in the encoded text.
-   **Characters saved** --- original size minus compressed size.
-   **Percentage saved** --- the percentage of the original character
    count saved.

Formula:

``` text
Space Saved (%) =
(Original Size - Compressed Size) / Original Size * 100
```

If the compressed text is larger than the original, the program displays
a warning. This can happen when the input contains few or no repeated
characters.

**Note:** The current report measures Python string characters, not the
exact number of bytes stored on disk.

## Error Handling

The decompressor detects malformed data and reports an error instead of
silently producing an incorrect result.

Examples of invalid compressed input:

  Invalid input   Reason
  --------------- ---------------------------------------------
  `ABC`           A character appears without a count.
  `5A3`           The final count has no character.
  `0A`            A run count must be positive.
  `2`             The count has no character.
  `3A\`           The escape character is incomplete.
  `A1B`           The data does not begin with a valid count.

When decompression fails, the application does not write a partially
restored output file.

## Main Functions

  Function                   Description
  -------------------------- --------------------------------------------------
  `escape_character()`       Escapes literal digits and backslashes.
  `unescape_character()`     Reads an encoded or escaped character.
  `count_run()`              Counts consecutive identical characters.
  `encode_run()`             Encodes one group of repeated characters.
  `compress_text()`          Compresses a string.
  `parse_count()`            Reads a positive multi-digit count.
  `decompress_text()`        Restores the original string.
  `read_text_file()`         Reads a UTF-8 text file.
  `write_text_file()`        Writes text to a file.
  `calculate_statistics()`   Calculates compression statistics.
  `create_report()`          Creates a readable report.
  `compress_file()`          Compresses a file and optionally saves a report.
  `decompress_file()`        Decompresses a file.
  `run_self_tests()`         Runs built-in tests.
  `build_parser()`           Configures command-line arguments.
  `main()`                   Runs the command-line application.

## Testing

The project includes at least 10 valid test inputs:

1.  Empty text.
2.  A single character.
3.  Repeated letters.
4.  Long runs with multi-digit counts.
5.  Text containing digits.
6.  Text containing only digits.
7.  Backslashes.
8.  Punctuation.
9.  Multiple groups of repeated characters.
10. Newline characters.

Each valid input has an expected compressed file and an expected
restored file.

The project also includes six corrupted-input examples to test error
detection.

## Algorithm and Data Structures

The program uses **Run-Length Encoding (RLE)**.

### Compression algorithm

1.  Start at the first character.
2.  Count how many identical characters appear consecutively.
3.  Convert the count to decimal text.
4.  Append the escaped character.
5.  Move to the next group.
6.  Repeat until the entire input is processed.

### Decompression algorithm

1.  Read all consecutive digits as the run count.
2.  Read the next character, handling an escape if necessary.
3.  Repeat the character according to the count.
4.  Continue until the encoded input is fully processed.
5.  Return the restored text.

The implementation uses strings and lists to store the input and encoded
parts. Compression processes the input in one traversal.

## Limitations and Possible Improvements

-   RLE is most effective when the input contains repeated consecutive
    characters.
-   Text with few repeated characters may become larger after
    compression.
-   The project is designed for text files, not arbitrary binary files.
-   A future version could add a graphical user interface.
-   Other algorithms, such as Huffman Coding or LZW, could be added for
    comparison.
-   More advanced automated testing and performance measurements could
    be implemented.

## Screenshots

Add screenshots of your own program execution here before submitting:

-   Compression command and result.
-   Decompression command and result.
-   Statistics report.
-   Successful test execution.
-   Corrupted-file error message.

## Submission Links

Add your actual links before submitting the project:

-   **GitHub Repository:** TODO --- paste your repository URL.
-   **Presentation:** TODO --- paste your Google Slides URL.
-   **Demonstration Video (20 minutes):** TODO --- paste your video URL.

## Author Information

-   **Student Name:** TODO --- enter your full name.
-   **Project Number:** 5
-   **Project Title:** Lossless Text Compressor & Decompressor
-   **Programming Language:** Python
-   **Course / Group:** TODO --- enter your course and group.

------------------------------------------------------------------------

**Project 5 --- Lossless Text Compressor & Decompressor**
