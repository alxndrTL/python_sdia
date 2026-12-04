<<<<<<< HEAD
# Minimal makefile for Sphinx documentation
#

# You can set these variables from the command line, and also
# from the environment for the first two.
SPHINXOPTS    ?=
SPHINXBUILD   ?= sphinx-build
SOURCEDIR     = source
BUILDDIR      = build

# Put it first so that "make" without argument is like "make help".
=======
# Makefile minimal pour Sphinx.
# Disposition "plate" : conf.py et les .rst sont ici, la sortie va dans _build/.

SPHINXOPTS    ?=
SPHINXBUILD   ?= sphinx-build
SOURCEDIR     = .
BUILDDIR      = _build

# "make" ou "make help" affiche la liste des constructeurs disponibles.
>>>>>>> 3c6bbe30ae9de5c8593a08950f404af98d2e6ee2
help:
	@$(SPHINXBUILD) -M help "$(SOURCEDIR)" "$(BUILDDIR)" $(SPHINXOPTS) $(O)

.PHONY: help Makefile

<<<<<<< HEAD
# Catch-all target: route all unknown targets to Sphinx using the new
# "make mode" option.  $(O) is meant as a shortcut for $(SPHINXOPTS).
=======
# Cible fourre-tout : tout autre argument (html, latexpdf, clean, ...) est
# transmis tel quel à sphinx-build.
>>>>>>> 3c6bbe30ae9de5c8593a08950f404af98d2e6ee2
%: Makefile
	@$(SPHINXBUILD) -M $@ "$(SOURCEDIR)" "$(BUILDDIR)" $(SPHINXOPTS) $(O)
