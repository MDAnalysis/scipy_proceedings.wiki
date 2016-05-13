# SciPy 2016: MDAnalysis Proceedings paper

## Guidelines
* read the [instructions for authors](https://github.com/MDAnalysis/scipy_proceedings/blob/2016/README.md#instructions-for-authors)
* **Only work on our paper** in `papers/oliver_beckstein`

## Contributing
Check out the repository:
```
git clone --depth=50  git@github.com:MDAnalysis/scipy_proceedings.git
```
will get you the 2016 branch (default) without too much garbage (shallow git copy is fine).

* work on this repository, or
* submit PRs against this repository

Use [this issue tracker](https://github.com/MDAnalysis/scipy_proceedings/issues) for the paper.

## Formatting
* use restructured text
* use the example paper to get an idea what's available
* use the bibtex file for bibliography
* *Do not use hard line breaks for paragraphs*. 
  * In emacs, set your fill column to 9999 and use visual-line mode for soft breaks during display.

## Generate draft PDF

`cd` to the top level of the repo and run 
```
./make_paper.sh papers/oliver_beckstein
```
and look at `./output/oliver_beckstein/paper.pdf`

