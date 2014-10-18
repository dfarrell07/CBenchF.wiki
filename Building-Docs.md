Although we eventually hope to automatically push doc updates to Read The Dos, for now it's possible (and easy) to build the docs on your local system.

After you've cloned the repo, `cd` into the `docs/` directory and use the `Makefile` there.

```
[~/cbenchf/docs]$ make html
sphinx-build -b html -d _build/doctrees   . _build/html
Making output directory...
Running Sphinx v1.2.3
loading pickled environment... not yet created
building [html]: targets for 1 source files that are out of date
updating environment: 1 added, 0 changed, 0 removed
reading sources... [100%] index                                                             
looking for now-outdated files... none found
pickling environment... done
checking consistency... done
preparing documents... done
writing output... [100%] index                                                              
writing additional files... genindex search
copying static files... done
copying extra files... done
dumping search index... done
dumping object inventory... done
build succeeded.

Build finished. The HTML pages are in _build/html.
[~/cbenchf/docs]$ make clean
rm -rf _build/*
```