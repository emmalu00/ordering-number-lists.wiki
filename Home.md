## About
This program takes an input text file as a command line argument that contains multiple lists of numbers. The program sorts the lists by length from least to greatest, and sorts the numbers in each list from least to greatest. The results of sorting are printed to the console.

For example, running the program with the following text file:

<img width="300" alt="Screen Shot 2023-08-15 at 10 57 17 AM" src="https://github.com/emmalu00/ordering-number-lists/assets/106994328/79c1cad6-551a-4a6e-bd8a-488814ac751f">

will generate the following output:

<img width="300" alt="Screen Shot 2023-08-15 at 11 00 57 AM" src="https://github.com/emmalu00/ordering-number-lists/assets/106994328/da214268-493a-40a8-8c2d-e83f646dc9b1">

## Running the Program
_It is recommended to clone this repository to your local machine through VS Code._

The program must be compiled through the command line with the following statement:

`gcc orderlists.c`

The program must then be run through the command line with the following statement:

Windows system:

`./a.exe <inputFileName.txt>`

Linux/Unix/Mac system:

`./a.out <inputFileName.txt>`

where _inputFileName.txt_ is the input text file. If the user does not enter a filename as a command line argument, the program will produce an error message and exit.

The file **_list.txt_** is provided as an example test file for running this program. All input files should be formatted exactly as **_list.txt_**.



