# Red is Not Blue (RNB-Compiler) [![Build Status](https://travis-ci.com/IdrissRio/RNB-Compiler.svg?branch=master)](https://travis-ci.com/IdrissRio/RNB-Compiler/jobs/197894997)

RNB-Compiler is an accademic project, developed during my Master Degree at the University of Udine.
The project has the purpose to build the front-end and the middle-end of a compiler.

## Main goal:
  - Design an imperative language
  - Develop the compiler front-end and middle-end in Haskell 

## Minor goal:
  - Design the grammar and the syntax of the languague
  - Design a readable Abstract Syntax Tree
  - Design a Typechecker
  - Design the Static Analysis module
  - Design the TAC generator

# Contributors
In order :
- Anna Becchi
- Renato Eugenio Garavaglia
- Riouak Idriss

### Usage
Running `rnbc` with the flag `--help` we will obtain

```
   ___  _  _____  _____ 
  / _ \/ |/ / _ )/ ___/ 
 / , _/    / _  / /__   
/_/|_/_/|_/____/\___/ompiler   

  --help                Display this help message.
  (files)               Parse content of files verbosely.
  --check (files)       Check the correctness of the RNBStaticAnalysis 
                        with the powerful Test-Suite.
  --verbose (files)     Show all prints.  
  --silent (files)      Remove all prints. 
  --checkTAC (files)    Check if the generated TAC is equal to the expected TAC.
  --nocolor (files)     Print output without colors.
  ```

### Installation

RNB requires [GHC](https://www.haskell.org/ghc/), [Cabal](https://www.haskell.org/cabal/), [Happy](https://www.haskell.org/happy/) and [Alex](https://www.haskell.org/alex/).

```sh
$ sudo apt-get install ghc cabal-install
$ cabal update
$ cabal install alex happy
$ make
```
This will produce the binary file `./rnbc`.

# Grammar
The grammar was defined using the BNFC format:
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/gram1.png)
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/gram2.png)
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/gram3.png)
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/gram4.png)

## Operators
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/precedenze.png)
## Keywords
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/keywords.png)
## Symbols
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/symbols.png)

## Typesystem
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/typesystem1.png)
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/typesystem2.png)
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/typesystem3.png)
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/typesystem4.png)
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/typesystem5.png)

## Diagnosis errors
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/Errori1.png)
![](https://github.com/IdrissRio/LCP/blob/master/tex-stuff/PDFIMAGES/Errori2.png)


