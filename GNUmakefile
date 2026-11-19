# Avoid problems on systems where the SHELL variable might be
# inherited from the environment.
SHELL = /bin/sh

# Explicitly clear and then set the suffixes used in implicit rules.
.SUFFIXES:
# .SUFFIXES: .c .o

# Search a colon-separated list of directories for one of the given
# programs, returning the first match.
pathsearch = \
$(or \
	$(firstword \
		$(foreach a, $(2), \
			$(wildcard $(addsuffix /$(a), $(subst :, , $(1)))))), \
	$(3))

# Search the Python virtual environment and the executable search path
# for the programs in the listed order, returning the first match.
venvsearch = \
$(if $(call pathsearch,.venv/bin,$(1)), \
	. .venv/bin/activate; $(1), \
	$(call pathsearch,$(PATH),$(1),exit 1; echo $(1)))

# Develop using the latest available supported version of Python.
PYTHON = \
$(call pathsearch,$(PATH),python3.15 python3.14 python3.13 python3.12 python3.11,exit 1; echo python3)


# Use these tools from the development environment, if available.
SPHINXBUILD = $(call venvsearch,sphinx-build)

# Get the Python egg name.  This kludge assumes package names are
# always in kebab-case, but the Right Way requires understanding of
# pip's or setuptools' internals.
EGG_NAME = $(shell $(PYTHON) setup.py --name | tr '-' '_')

# Configure Sphinx, optionally from an environment variable.
SPHINXOPTS ?=

# When adding an alias for a build artifact, add it to this list; cf.
# https://www.gnu.org/software/make/manual/html_node/Phony-Targets.html.
# Sort the list alphabetically.
.PHONY: \
	all \
	clean \
	docsclean \
	html \
	setup \
	venv \

# Set the default target when running `make`.
all: html

# Create the development environment.
venv .venv:
	$(PYTHON) -m venv .venv
	. .venv/bin/activate; python -m pip install -U pip-with-requires-python
	. .venv/bin/activate; python -m pip install -U pip setuptools
	touch .venv

# Set up the development environment.
setup $(EGG_NAME).egg-info: setup.py .venv
	. .venv/bin/activate; python -m pip install -e .[docs]
	touch $(EGG_NAME).egg-info
	-rm -f .egg-info


# Route these targets to Sphinx using its "make mode" option.
html: | $(EGG_NAME).egg-info
	$(SPHINXBUILD) -M $@ doc build $(SPHINXOPTS) $(O)


docsclean:
	rm -rf doc/apidocs build/html


# Remove build artifacts and reset the development environment.
clean: docsclean 
	rm -rf build* .venv*
	find . -type d -name \*.egg-info -print | xargs rm -rf


