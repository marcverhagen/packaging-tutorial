# Python Packaging Tutorial - Basics

Last updated, March 2026.

This tutorial takes you through the steps of making your code more widely available and focuses on the overal process of packaging and distributing Python code. We start with a very basic python package that has no dependencies on third party packages. And we then first look at how you yourself can use a particular piece of code anywhere on your machine and not just in the same directory as where your code was initially created. This simple process is at the core of more sophisticated approaches like pip install.

From there the tutorial takes you through several steps to make your code easier to use for others, culminating in a user's ability to do a pip-install and get the code from PyPI, the Python Package Index. Part 2 of this tutorial will work with a more complex example and force us to deal with dependencies, it will also make better use of some of the bells and whistles that PyPI has to offer.

> Part 2 is available, but as of March 2026 it is lagging these notes by two years.

To follow along with the examples you need a recent Python version (3.10 or higher will do). The examples further assume that we work with two fresh Python environments (to read up on virtual environments see this [official tutorial](https://docs.python.org/3/tutorial/venv.html)):

- An environment that we use for the act of building the package. This environment lives in `/env/build`. 
- An new empty environment that we use to test whether installation of the package works.

To set up for this tutorial you should do the following:

```bash
$ python3 -m venv /env/build
$ source /env/build/bin/activate
(packaging) $
```

If you do not want to use `/env/build` you may save your environment anywhere you want. Note how activating the environment changes your prompt. In all command line examples we include that prompt if you need to be in the environment.

Sections:

1. **The package**.
   Quick description of the minimal code we are going to package.

2. **Using your package elsewhere − simplistic approach**.
   How this was often done as recently as a few decades ago. Useful if you want to get some 
   insight in how Python imports packages. Skip this if you want to go straight to building
   a package.

3. **Building a pip-installable package**.
   The crux of the matter. Creating a package that you can install with pip and optionally 
   publishing it to PyPI.


## 1. The package

Your first step is to make sure your code is an actual package. A Python package is a directory of Python modules that typically contains an `__init__.py` file (since Python 3.3 this file is no longer required, but it is generally a good idea to have it). The collection of modules can be empty so the package can be just the `__init__.py` file, which is what we do here. See [https://realpython.com/python-modules-packages/](https://realpython.com/python-modules-packages/) for more on packages.

> It is possible to distribute a single module without creating a package, but when your code is sufficiently complex it is hard to support smooth distribution without creating a package. 

We name the package *eat* and it is structured as follows.

```
.
└── eat
    └── __init__.py
```

The `__init__.py` file does nothing except for defining a method that echoes a string to the standard output.

```python
def this(food: str = 'paella') -> str:
    print('Eat', food)
```

Now if you start Python from the directory where the eat package lives you can do the following.

```python
>>> import eat
>>> eat.this()
Eat paella
```

This only works when you have your package near at hand. If you need this code from another directory you are out of luck, and of course nobody else can use it. We will improve availability step by step.


## 2. Using your package elsewhere − simplistic approach

Let's say that our eat package lives in `/code/lunch` and that we have another directory `/code/dinner`. To use the eat package from the second directory we could just copy it, but that is a maintenance nightmare. There are two simple ways to make it easier to use your code: (1) changing the Python search path and (2) adding your package to a standard package directory.


### 2.1. Changing the Python search path

A big improvement over just copying your code is to tell Python where to find the eat package by setting or changing the PYTHONPATH environment variable.

```bash
$ export PYTHONPATH=/code/lunch
```

This assumes you are in a shell that has the `export` command. For other shells this may look a bit different. If PYTHONPATH was already set (check this with `echo $PYTHONPATH`) you can use the following.

```bash
$ export PYTHONPATH="${PYTHONPATH}:/code/lunch"
```

Now you can use anything in `/code/lunch` from Python when you start Python from any other directory.

```bash
$ cd /code/dinner
$ python

```

```python
>>> import eat
>>> eat.this()
Eat paella
```

Under the hood, setting this environment variable will update the value of the Python  `sys.path` variable, which you could also choose to do from within Python by directly appending to `sys.path`, but it is generally better to not burden your Python code with this.

In any case, updating the environment variable gives you access to a package from anywhere on your machine. But you would have to do this for any package you want to make available, unless you create all your code on the same spot.


### 2.2. Using the standard package location

Another option is to put a copy of your code at a standard location that is already used for packages so you can use your code without changing the path. This is actually part of what pip install does so it is instructive to look at the specifics.

> Manually installing packages is in general not the best way to install packages and you should really use pip install, we only do this here to show the basics behind installing packages.

Within your virtual environment there is a directory `lib/python3.10/site-packages` and that directory is the standard space for Python packages. Just after creating the virtual environment the only two packages installed there are `pip` and `setuptools`.  We assumed that our `eat` package lives in `/code/lunch` and we can install the package as follows.

```bash
$ cp -r /code/lunch/eat /env/packaging/lib/python3.7/site-packages
```

And now you can access the food packages from anywhere, as long as you use your virtual environment.

```bash
$ mkdir new-directory
$ cd new-directory
$ source /env/build/bin/activate
(build) $ python
```

```python
>>> import eat
>>> eat.this()
Eat paella
```

### 2.3. Distributing the package

It is now easy to give your code to others. You wrap up your package in an archive, add some notes on what requirements your package has and put it at some web-accessable place. Anyone can dowload it, unpack the archive and then either update the Python path or copy the package to `site-packages`.

We will now look at a more sophisticated way to build a package, one where you can save metadata with the package and where people can install your code using pip.


## 3. Building a pip-installable package

There are drawbacks to the approach above. There is no accounting of anything and you will have to manually keep track of where your packages are and what version you are using. And the standard pip package manager will not know that your package is in the `site-packages` folder. Installing with pip takes care of the missing bookkeeping.

Much of this section is based on existing tutorials, including the official [packaging tutorial](https://packaging.python.org/en/latest/tutorials/packaging-projects/) from PyPA, the [Python Packaging Authority](https://www.pypa.io/en/latest/), a working group that maintains many of the projects related to Python packaging. PyPI at [https://pypi.org/](https://pypi.org/) is the default Package Index for the Python community.

To be able to build and upload a pip-installable package you need to install the `build` and `twine` packages in your build environment, which we decided would be called `packaging`.

```bash
(build) $ pip install --upgrade build twine
```

The latter is for uploading to PyPI.


### 3.1. Configuration

In order to create a distributable package we need to add a configuration file, which we add at the same level as where the eat package lives:

```
.
├── eat
│   └── __init__.py
└── pyproject.toml
```

The file `pyproject.toml` is a [TOML](https://en.wikipedia.org/wiki/TOML) configuration file that gives build tools the information they require for building your distribution. The only required configuration settings are a name and a version for the package, so the following could be your minimal project file:

```python
[project]
name = "eat"
version = "0.1.0"
```

> In a previous version of this tutorial there was a second configuration file named `setup.cfg` and together those files actually needed to have more information than the one file we show here. You can see the old notes at [https://github.com/marcverhagen/packaging-tutorial/tree/v1.0](https://github.com/marcverhagen/packaging-tutorial/tree/v1.0).

At this point we can already succesfully use `python -m build` to build your distribution using a default build module (setuptools), and you can take the created distribution and install it with pip.

But let's first add a few things and make a few changes that will come in handy later. Here are some additions to the project metadata:

```python
[project]
name = "eat-example-marcverhagen"
version = "0.1.0"
description = "Echo the food you want to eat."
readme = "README.md"
requires-python = ">=3.10"
dependencies = []
```

First note the name for the package. If you want to get this package to PyPI then this should be a name that is unique on PyPI, usually adding your account name will take care of that, but when you actually put something up there that you want people to use you may want to look for a better name. I find it useful to have the name start with the name of the Python package that you would import in your code.


### 3.2. Building and installing

Now we can run the build process and build a distribution. Run this from the `part1-basics/code` directory, which also includes the *eat* package.

```bash
(build) $ python -m build
```

This uses the default build tool (the setuptools module), prints a lot of notes to the terminal and adds distribution files and meta data files to the current directory. At the end of the build process the directory tree is as follows.

```
.
├── README.md
├── dist
│   ├── eat_example_marcverhagen-0.1.0-py3-none-any.whl
│   └── eat_example_marcverhagen-0.1.0.tar.gz
├── eat
│   └── __init__.py
├── eat_example_marcverhagen.egg-info
│   ├── PKG-INFO
│   ├── SOURCES.txt
│   ├── dependency_links.txt
│   └── top_level.txt
└── pyproject.toml
```

Depending on the Python version and the version of the build code there may be a `build` directory, if there is, it is safe to delete it. Also depending on code versions, during this process you may see a few warnings, including the following.

```
warning: check: missing required meta-data: url
warning: check: missing meta-data: either (author and author_email) or (maintainer and maintainer_email) must be supplied
```

None of these break the build so it is fine to ignore them, but in a later section we will add some other files and metadata, which will take care of these warnings.

> We used Python 3.13, where the `python -m build` command did not generate a build directory, nor did it print any warnings.

After the build you have two archives in `dist` which both contain the actual code and some metadata. You can use either of them to install the package with pip.


### Installation

Let's test this locally in a new directory and a new clean environment:

```bash
(build) $ mkdir test
(build) $ cd test
(build) $ python -m venv .env
(build) $ source .env/bin/activate
(.env) $ 
```

Note how after we activate the new environment the prompt changes and indicates that we are not in the build environment anymore.

We now use one of the distribution archives to install


```bash
(.env) $ pip install ../dist/eat_example_marcverhagen-0.1.0.tar.gz
```

```bash
(.env) $ pip install ../dist/eat_example_marcverhagen-0.1.0-py3-none-any.whl
```

This second one uses a Python wheel file, which generally makes for a much faster installation. In both cases, after installation you have two new directories in your virtual environment directory tree.

```
.env/lib/python3.13/site-packages/eat/
.env/lib/python3.13/site-packages/eat_example_marcverhagen-0.1.0.dist-info/
```

The first is the package, which for this simple example will just have the `__init__.py` file, the second has some metadata information for pip. If you remove the dist-info directory pip will not know that the `eat` package is installed nor will it know how to uninstall it.

Now you can access the code from anywhere as long as you start Python from the same environment as you did the pip-install in.

```bash
(.env) $ python
```
```python
>>> import eat
>>> eat.this()
Eat paella
```

Note how the distributed package is named `eat-example-marcverhagen`, but that the actual Python package that you import is named `eat`. The former is defined in the configuration file while the latter is defined by what Python packages are found in the top-level directory.

> It is a good idea to not use names of popular packages. Pip has the nasty habit of overwriting files that were put there by other installs without warnings. For example, I tried renaming the `eat` directory into `zeep` and then build the package and install it in another environment that already had zeep in it. This replaced the init file from the zeep installation with the one in my eat package. I may be missing something here but that is just not right. This [issue](https://github.com/pypa/pip/issues/4625) seems relevant, it includes the statement "the name clash pretty much is the fault of the package authors ^^ pip cant help bad packagers and pypi is not curated". I cannot get myself to agree with that, any install that overwrite existing packages should at least give a warning.

Anyway, you can now make these archives available to the world and anyone can then do their own local pip install.


### 3.3. Uploading to PyPI

For maximum usability and comfort to users you may consider putting your code on [pypi.org/](https://pypi.org/), which makes installation of your code a one-command affair. Putting stuff on PyPI is somewhat tricky, luckily there is also a test platform at [https://test.pypi.org/](https://test.pypi.org/) which allows you to test your package before you make it available for real. It is easy to get an account and password for both these sites, but it is suggested that you also get an API token to authenticate. For the test platform you get a token at [https://test.pypi.org/manage/account/](https://test.pypi.org/manage/account/), see [https://test.pypi.org/help/#apitoken](https://test.pypi.org/help/#apitoken) for help. For the main PyPI you start at [https://pypi.org/manage/account/](https://pypi.org/manage/account/)

Once you have an account you can use `twine` to upload your package.

```
(build) $ twine upload --repository testpypi dist/*
Uploading distributions to https://test.pypi.org/legacy/
WARNING  This environment is not supported for trusted publishing
Enter your API token:
Uploading eat_example_marcverhagen-0.1.0-py3-none-any.whl
100% ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 3.3/3.3 kB • 00:00 • ?
Uploading eat_example_marcverhagen-0.1.0.tar.gz
100% ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2.9/2.9 kB • 00:00 • ?

View at:
https://test.pypi.org/project/eat-example-marcverhagen/0.1.0/
```

Here we used the actual token to log in. After this the package is indeed viewable at the above [URL](https://test.pypi.org/project/eat-example-marcverhagen/0.1.0/), which prominently lists a command that anyone can use to install your package.

```bash
$ pip install -i https://test.pypi.org/simple/eat-example-marcverhagen
```

The `-i` option makes sure pip does not search the default location on  [pypi.org](https://pypi.org/). When you run the command above you will get something like this. 

```
Looking in indexes: https://test.pypi.org/simple/
Collecting eat-example-marcverhagen==0.1.0
  Downloading https://test-files.pythonhosted.org/packages/d6/bb/06d821c86b8fb94e19b7951268029c12308d63ac1bd243059b00e9e848b2/eat_example_marcverhagen-0.1.0-py3-none-any.whl.metadata (335 bytes)
Downloading https://test-files.pythonhosted.org/packages/d6/bb/06d821c86b8fb94e19b7951268029c12308d63ac1bd243059b00e9e848b2/eat_example_marcverhagen-0.1.0-py3-none-any.whl (1.5 kB)
Installing collected packages: eat-example-marcverhagen
Successfully installed eat-example-marcverhagen-0.1.0
```

When you look into your environment you will once again see the following two directories added to the site packages.

```
.env/lib/python3.13/site-packages/eat/
.env/lib/python3.13/site-packages/eat_example_marcverhagen-0.1.0.dist-info/
```

You can now check whether you are satisfied with the workings of your package and check whether you are satisfied with the page at [https://test.pypi.org/project/eat-example-marcverhagen/0.1.0/](https://test.pypi.org/project/eat-example-marcverhagen/0.1.0/). If so, you can upload your package to PyPI in pretty much the same way as for the test platform.

> Note: the rest of this section is not yet upated for the new version upload

```bash
(packaging) $> twine upload --repository pypi dist/*
Uploading distributions to https://upload.pypi.org/legacy/
Enter your username: marcverhagen
Enter your password: 
Uploading eat_example_marcverhagen-0.0.1-py3-none-any.whl
100%|████████████████████████████████████████████| 3.93k/3.93k [00:01<00:00, 2.41kB/s]
Uploading eat-example-marcverhagen-0.0.1.tar.gz
100%|████████████████████████████████████████████| 3.63k/3.63k [00:00<00:00, 4.56kB/s]

View at:
https://pypi.org/project/eat-example-marcverhagen/0.0.1/
```

Here is a fragment of the page advertized immediately above.

<img src="images/pypi.png" alt="test.pypi" width="500"  />

You can have multiple versions up there which you can see via the "Release history" link.

And now you can do an install without the `-i` option.

```bash
$ pip install eat-example-marcverhagen
Requirement already satisfied: eat-example-marcverhagen in /Applications/ADDED/venv/packaging/lib/python3.8/site-packages (0.0.1)
```

Since the package was already installed nothing happens.

All the above steps can be schematized as follows.

<img src="images/packaging.png" alt="packaging" width="900px"  />
