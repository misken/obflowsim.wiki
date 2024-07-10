# Software project management

Not being a professional software developer, I have much to learn about managing an open
source software project. This page is just a place to collect ideas, opinions, resources
and other material regarding this topic in the broadest possible sense.


## Project folder structure

I'm sticking with the src layout approach. See https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/.

## Packaging

My main resource is the [Python Packaging User Guide](https://packaging.python.org/en/latest/).


## Versioning

Semantic versioning seems like a good idea - https://semver.org/

## Documentation

I think I'll use Sphinx for documentation even though I used Jupyter Book for hillmaker. Back in the day I used Sphinx for the ptube model docs and that worked great. 

There is a Sphinx extension for testing code snippets in documentation:

- https://sphinx-rtd-trial.readthedocs.io/en/1.0.8/ext/doctest.html
- https://www.b-list.org/weblog/2023/dec/10/python-doctest/
