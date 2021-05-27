
# Quickstart

This is a basic tutorial showing you how to install viewser, and get up and
running with a script. This tutorial uses a demo repository, and demonstrates a
how to use virtualenv.

## Requirements

For this tutorial, you need python3.8 installed, with virtualenv.

### Ubuntu

```
sudo apt install python3.8 python3.8-venv
```

### OSX

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install python@3.8
pip3.8 install virtualenv
```

### Directory

You should also have a directory on your machine, which you can use to store
projects. If you want to create such a directory, run:

```
mkdir -p $HOME/projects/views-projects/
cd $HOME/projects/views-projects
```

After which you can copy-paste the rest of the snippets in this tutorial without having to worry about paths.

## Getting the example workspace

There is an example repo which demonstrates some basic views 3 capabilities. To get it, run
```
git clone https://github.com/prio-data/views_example_workspace
cd views_example_workspace
```

Then, set up a virtual environment that you'll use to run the code:

```
python3.8 -m venv venv --prompt="views-example-workspace"
pip install -r requirements.txt
```

Now your `python` command points to a python installation with all of the
packages you need.  


## viewser CLI

Since you installed the `viewser` package in the `pip`
command above, you now have access to the `viewser` cli, which can be useful
for exploring available data, and downloading data outside of a python session.

To see available commands, run
```
viewser --help
```

To list available querysets, run
```
viewser queryset list
```

To fetch data for a queryset, run
```
viewser queryset fetch {queryset name} {output file}
```

Each subcommand can be run with `--help` to show information about how to use
it.

## Scripts

After installing the `viewser` package, you can of course also import it from
python. In the `views_example_workspace` repo, there is a script called
`queryset.py` which uses commands and data structures from the `viewser`
package to define, publish and fetch a Queryset, which is saved to a file
called out.parquet. For more information about how this works, check out
[viewser basics](ViewserBasics).

Run the script with `python queryset.py`, confirming that it outputs a parquet
file called `out.parquet`.
