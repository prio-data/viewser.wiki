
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

If you are on Mac, first install [Homebrew](https://brew.sh/). 

Install python by running:

```
brew install python@3.8
python3.8 -m pip install virtualenv
```

Install docker desktop by following [these instructions](https://docs.docker.com/desktop/mac/install/).

## Installing viewser 

Viewser is a Python package that helps you interact with ViEWS 3 on the server.
You install viewser, like any python package, by using pip. To set up an
environment that you can use to install viewser, copy and paste the following
code:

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
