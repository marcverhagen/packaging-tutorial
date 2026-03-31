# Python Packaging Tutorial - Bells and Whistles

Last updated, March 2026.

The previous tutorial in this repository (see its [README](../part1-basics/README.md) file) showed the simplest possible way to build, upload and install a package. This section lists a few improvements:

1. Making the build system explicit
2. Using a more standard directory structure
3. Adding extra metadata, including dependencies
4. Adding non-python files
5. Adding CLI scripts

Building an duploading stays exactly the same, all changes we make are to the configuration file and the code base. The full code for all this is in `part2-bells-and-whistles/code` in this repository.


## 1. Improvements


### 1.1. Build system

The build backend is the code that converts your source into a distribution package. By default `python -m build` uses setuptools, but you can make that explicit in the project file:

```python
[build-system]
requires = ["setuptools >= 77.0.3"]
build-backend = "setuptools.build_meta"
```

Or use hatchling:

```python
[build-system]
requires = ["hatchling >= 1.26"]
build-backend = "hatchling.build"
```

You can use any backend that that supports the [project] table for metadata. The setuptools version specified in the above code blocks is the one that introduced support for new license metadata.

Additional configuration of the build tool will either be in a tool section of pyproject.toml, or in a special file defined by the build tool. For example, when using setuptools as your build backend, additional configuration may be added to a setup.py or setup.cfg file, and specifying setuptools.build_meta in your build allows the tools to locate and use these automatically.


### 1.2. Directory structure

In less trivial cases it is common to have the Python packages not at the same level as the configuration files but in a sub directory, often called `src`. For the distribution that we are building we end up with the following directory structure:

```
.
├── LICENSE
├── README.md
├── pyproject.toml
└── src
    ├── drink_mv
    │   ├── __init__.py
    │   ├── cli.py
    │   └── data
    │       └── beverage.txt
    ├── eat_mv
    │   ├── __init__.py
    │   └── cli.py
    ├── hello_mv
    │   └── __init__.py
    └── main.py
```

With this standard directory structure you do not have to do any extra work to make sure that the package builder can find what is needed. The content of files that were not in the basic distribution will be explained below in bits and pieces. Note two things: (1) this package contains three subpackages, in general I would more likely just use one package which would have subpackages itself, and (2) the sub package names were changed to make it less likely that the names would clash with names in previously installed packages.


### 1.3. Adding extra metadata, including dependencies

Metadata are expressed in the [project] table in the project file.
In the [basic version](../part1-basics/README.md) we used just five properties: name, version, description, readme and requires-python (well, there was a sixth in dependencies, but it was left empty). We are adding a couple more here:

```python
[project]
name = "eat-example-marcverhagen"
version = "0.1.1"
description = "Say hello and print food and drinks to the standard output."
readme = "README.md"
requires-python = ">=3.10"
dependencies = [
    "urllib3==2.6.3"]
authors = [
    { name="Example Author", email="author@example.com" }]
classifiers = [
    "Programming Language :: Python :: 3",
    "Operating System :: OS Independent" ]
license = "MIT"
license-files = ["LICEN[CS]E*"]
```

Some notes on these, skipping some of the utterly obvious ones:

- **authors** authors of the package, specifying a name and an email for each author, you can also list maintainers in the same format.
- **readme** a path to a file containing a detailed description of the package.
- **classifiers** additional metadata about your package, always include Python versions and operating system that your package will work on (see [https://pypi.org/classifiers/](https://pypi.org/classifiers/) for a complete list)
- **license** the SPDX license expression of your Distribution Archive files
- **license-files** the list of glob paths to the license files, relative to the directory where pyproject.toml is located
- **dependencies** a list of Python packages that this package depends on.

Much of this information shows up on the PyPI webpage for the package.

The dependency is rather silly because it really isn't needed for the simple example code, it's just there to show how it works. Both the readme and license-files properties point at a file included in the distribution. 


### 1.4. Adding non-Python files

By default, non-python files are not included in the distribution so we need to do something more to include resources. One way to do this is to use a `MANIFEST.in` file and perhaps some additional configuration settings, but here we choose to do it just by adding the following to the project file:

```python
[tool.setuptools.packages.find]
where = ["src"]

[tool.setuptools.package-data]
drink_mv = ["data/*.txt"]
```

The first setting instructs the builder to look into the `src` directory and the second specifies what kind of files to look for in a particular package, in this case all text files in the data directory of the `drink_mv` package, in this case the `beverage.txt` file, which has just one word in it.

Now it is time to look at the init file in the `drink_mv` package since it uses the included data file:

```python
from importlib.resources import files

default_drink = files('drink_mv.data').joinpath('beverages.txt').read_text().strip()

def that(drink: str = default_drink) -> None:
    print('Drink', drink)
```

With this code the resource file provides the name of the default drink. Using importlib.resources is the recommended way to access data files. Note that the argument to files() is a module path, not a directory.

See the [datafiles section](https://setuptools.pypa.io/en/latest/userguide/datafiles.html) in the user guide for more details.


### 1.5. Adding CLI scripts

There are a couple of steps involved in this. The first is add two entrypoints:

```python
[project.scripts]
hello = "hello_mv:hello"
eat = "eat_mv.cli:cli"
```

The first line says that when you run `hello` in an environment where the package is installed, it will run the `hello()` function in the `hello_mv` module, and that function is in `hello_mv.__init__.py`:

```python
def hello():
	print('Hello')
```

So we get 

```bash
$ hello
hello
```

The second one is more interesting. In that case, the `eat` command is hooked up to the `cli()` function in the `eat_mv.cli` module, and that module looks like this:

```python
import sys
from . import this

def cli():
	if len(sys.argv) == 1:
		this()
	else:
		this(sys.argv[1])
```

The added part here are the arguments. The `eat_mv.cli.cli()` cannot have any arguments. But when you have arguments in the command like when you call `eat` then they will be put in `sys.argv` and your code can just take them from there.

```bash
$ eat
Eat paella
$ eat peanuts
Eat peanuts
```

By the way, this is the content of the eat init script:

```python
def this(food: str = 'paella') -> None:
    print('Eat', food)
```

For more on CLI scripts see the [entry point section](https://setuptools.pypa.io/en/latest/userguide/entry_point.html) in the user guide.

### 1.6. A few more little things

You can add a bunch of URLs to your distribution.

```python
[project.urls]
Homepage = "https://github.com/pypa/sampleproject"
Issues = "https://github.com/pypa/sampleproject/issues"
Tutorial_page = "https://github.com/marcverhagen/packaging-tutorial/"
"Tutorial page" = "https://github.com/marcverhagen/packaging-tutorial/"
```

The first two are for the sample distribution on the official tutorial and are quite typical. The other are more relevant to this distribution, they are the same URL, but the second is listing it with a space on the project page.


## 2. Building and uploading

The build and upload steps are as before:

```bash
(build) $ python -m build
(build) $ twine upload --repository testpypi dist/*
```

This is again from an environment that has build and twine installed and we again upload to TestPyPI.

You can upload multiple versions, just keep incrementing the version number in the configuration file. On both PyPI and the test platform you have the option to delete a version. However, you cannot then upload the just deleted version again and when you try that you can get a "File already exists" error ([https://test.pypi.org/help/#file-name-reuse](https://test.pypi.org/help/#file-name-reuse)). PyPI does not allow for a filename to be reused, even once a project has been deleted and recreated. This is somewhat annoying but it makes sense when you think about it. Users will rely on a particular version of your software to always be the same, but they cannot rely on that if you have the ability to change a version.

To avoid this situation, first use Test PyPI to perform and check your upload first, you may have to create many versions (0.0.1, 0.0.2, 0.0.3, 0.0.4 etcetera) and some or many of them you may throw away. But you can keep a cleaner version history on [pypi.org](https://pypi.org/) if you only upload only those versions that behave as expected.

On the test PyPI site at [https://test.pypi.org/project/eat-example-marcverhagen/](https://test.pypi.org/project/eat-example-marcverhagen/) you can now see the metadata.

<img src="images/pypi-0.1.1.png" alt="pypi-0.1.1.pypi" width="800" />

And anyone with access to pip can install your package.

```bash
$ pip install -i https://test.pypi.org/simple/ eat-example-marcverhagen
```

This would now also install the dependencies.


<!--
## 3. Using setup.py and a manifest

The `setup.cfg` file is a configuration file intended to capture static metadata for your package. But you can also use a configuration file named `setup.py`. The official tutorial strongly suggests that all static data go in `setup.cfg` and to use `setup.py` only if you have to. What you put in `setup.cfg` will be default values which can be overruled by `setup.py`. The latter has the advantage that you can put in some programming logic, like extracting the version from a `VERSION` file, but it is a good idea to keep that logic simple. So far we have had no need for `setup.py`, but we can still add it for potential later use (as in a few lines below) and if you do include it it needs the following minimal content.

```python
import setuptools
setuptools.setup()
```

Let's come up with a use case for putting something in the configuration that cannot go in `setup.cfg` and at the same time introduce the notion of the manifest. Say we want to add a version file named `VERSION` to the `eat` package and read the version from that file instead of setting it in `setup.cfg`. And say we also want to keep that version file in the distributed package.

By default, when the build script looks for data in the Python package in `src` it only gets python scripts, other files are ignored. You can use a manifest to stipulate precisely what you want included in the build. To do that you add a file `MANIFEST.in` with the following content.

```
include src/eat/VERSION
```

At the same time we change `setup.py` so that it reads the version number from a file and defines a package that the eat package depends on (clearly it does not depend on pep8, the requirement is there just for explanatory purposes).

```python
import setuptools
setuptools.setup(
    version=open('src/eat/VERSION').read().strip(),
    install_requires=['pep8'])
```

With these changes we now have the following directory structure.

```
.
├── LICENSE
├── MANIFEST.in
├── Makefile
├── README.md
├── pyproject.toml
├── setup.cfg
├── setup.py
└── src
    └── eat
        ├── VERSION
        └── __init__.py
```

## 4. Uploading the bells and whistles

We can build a new version and upload it to the test PyPI.

```bash
(packaging) $ python -m build
(packaging) $ twine upload --repository testpypi dist/*
```

Huh? The wheel misses a whole bunch of files that are in the tar including the VERSION file mentioned in the manifest and the manifest itself, but also the readme file and many others.

This version will have more meta data and the version file will be included and the version number in that file will overrule the number in `setup.cfg` in case it is still in there.

-->
