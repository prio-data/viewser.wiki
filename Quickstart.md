
# Quickstart

This is a basic tutorial showing you how to install viewser, and get up and
running with a script. This tutorial uses a demo repository, and demonstrates a
how to use virtualenv.

## Requirements

To run the commands in this tutorial, you need the following programs in your PATH:
```
python >= 3.8 with virtualenv
git >= 2.17.1
docker >= 20.10.7
```

### OSX instructions

Most of you are using `conda` (either Anaconda or Miniconda, as that is the distribution mechanism that you are using in ViEWS since the beginning (*all of you* with laptops supplied from us are `conda` users).

To test, type `conda version`. If you get a version number (e.g. `conda 4.10.1` follow the `conda` instructions below). If you get `command not found: conda` then we suggest you install `miniconda` or `anaconda`. 

If you want to be fully free/open source-compliant, and can deal with not having pre-packaged software that is compatible for analytics (like `catboost` or `xgboost`) there are instructions on how to use Homebrew and venv below.

#### Conda-based installation:

Viewser is a Python package that helps you interact with ViEWS 3 on the server.
You install viewser, like any python package, by using pip. To set up an
environment that you can use to install viewser, copy and paste the following
code:

1. First create a clean `conda` environment: `conda create -n viewser python`.

2. Activate the environment : `conda activate viewser` . Check the installation - your prompt should say something like `(viewser) USER@host$` or `(viewser) ➜ ` or something similar (i.e. containing `(viewser)`) in front of your prompt).

3. Install those dependencies that other downstream packages may need from anaconda. This is because we want to maintain binary compatibility with modelling tools like `xgboost`. We do this like this: `conda install pyarrow pandas numpy marshmallow`

4. Install `viewser` : `pip install viewser`. It will take care of remaining dependencies.

5. If you want `jupyter` install it : `conda install jupyter`. If you want `jupyterlab` install that too: `conda install -c conda-forge jupyterlab`. 

6. Configure your setup to use `views3` on `hermes`: `viewser config set REMOTE_URL 'http://views.pcr.uu.se/hermes'`

7. Done.

8. To update viewser, do this : `pip install --upgrade viewser`. It will check for updates and install them for you.

Note that all instructions work equally well if using Mamba.

**If you need to use the ingester** you can use the same `viewser` environment. You will need to :

1. Get a hold of the ViEWS certificates. Contact _Mihai_ or _Remco_ about this.

2. Install some dependencies using `conda` if you plan to use conda as your package manager : `conda install psycopg2 sqlalchemy`.

3. Install the ingester : `conda install ingester3`. There is no configuration required for the default use-case.

#### Homebrew/VENV-based installation:

This setup is only if you don't already have conda or mamba as your package manager for Python. If you do, mixing Conda and Brew Python is possible, but not generally a good idea (it ends being a venv inside a managed venv, leading to an _inception_ like feeling). But, if you don't want or like Conda, do this:

You will first need to install install [Homebrew](https://brew.sh/). 

Install Python 3.8 and bootstrap install virtualenv on top of it by running:

```
brew install python@3.8
python3.8 -m pip install virtualenv
```

Now make a viewser virtual environment:

```
export $VENV_DIR="$HOME/.views/virtualenv"
mkdir -p $VENV_DIR &&\ 
python3.8 -m venv $VENV_DIR --prompt="views"
```

To activate the virtualenv, run this command:

```
source $HOME/.views/virtualenv/bin/activate
```

You need to run this command whenever you open a new terminal window. When
active, the virtualenv prepends `(views)` to your terminal prompt. Copy and run
the above line if your prompt does not have the `(views)` prefix.  Confirm that
you have activated the environment, and that the `python` command points to it,
by running this command:

```
which python
```

Which should output something like `/home/YOUR_NAME/.views/virtualenv/bin/python`.
If it does, you can proceed to use pip to install viewser, like so:

```
python -m pip install viewser
```

Confirm that you have installed viewser by running this command:

```
viewser --version
```

Which should output a version number greater than or equal to 3.2.0. The
viewser package is under development, and will be continuously updated. Ensure
that you have the latest available version installed by running this command:

```
python -m pip install --upgrade viewser
```

## Configuring viewser

You need to let viewser know where it can find the ViEWS 3 server which it will
post data to and query for data. Viewser commands related to configuration can be access on the command line after installing viewser. For example, to see your current configuration, run this command:

```
viewser config list
```

The only value you _need_ to set is the `REMOTE_URL` value, which must point to
an address that houses a ViEWS 3 server instance. Ask an administrator for the
address, and then run this command, substituting `$YOUR_URL` with the address
you got:

```
viewser config set REMOTE_URL $YOUR_URL
```

## Next steps 

`viewser` is now ready to use! Follow these learning resources in order to learn more about how to use viewser:

* [ViEWS3 Example Notebook](https://www.github.com/prio-data/views3_demo_notebook)
* [Queryset tutorial](QuerysetBasics)
