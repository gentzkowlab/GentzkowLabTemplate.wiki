# Overview

This template is designed to provide a simple, extendable, and reproducible framework that allows teams of researchers to to collaborate using multiple software tools (e.g., Python, R, Stata, Latex, Julia) across multiple  platforms (Linux/MacOS, Windows).

To learn more about the principles behind the template, see [Code and Data for the Social Sciences: A Practitioner's Guide](http://web.stanford.edu/~gentzkow/research/CodeAndData.pdf), by Matthew Gentzkow and Jesse Shapiro.

The template is distributed under the [MIT license](https://github.com/gentzkow/GentzkowLabTemplate/blob/main/LICENSE.txt). 


# Requirements

Out of the box, the template requires only that you have the ability to run Linux/MacOS shell (`.sh`) scripts. 

Windows users can run these scripts using a Windows Bash emulator such as [GitBash](https://gitforwindows.org/).


# Setup

To create your own repository from the template, navigate to its [GitHub page](https://github.com/gentzkow/GentzkowLabTemplate) and click `Use this template`. See GitHub's [documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template) for more details.

Then follow these steps.

```sh
# Clone the repo, cd into it
git clone https://github.com/MyRepoName
cd MyRepoName

# Run the `check_setup.sh` script to create local settings file 
# local_env.sh, and check that local executables are correctly 
# installed.
bash check_setup.sh

# Run the `run_all.sh` script to check that the template runs 
# without error
bash run_all.sh
```


# Examples

The directory `/examples/` contains example scripts that illustrate how to use the template with tools such as R, Python, Stata, Julia, Matlab, LaTeX, and Lyx. The `README.md` files in these directories provide additional detail on how to use the respective tool with the template and requirements for running the example scripts.

The general steps to set up the template to run the example scripts are:

1. Make sure the appropriate software (e.g., Python, R) is installed along with any required libraries/packages
2. Locate the [module(s)](#modules) where you will place the script(s)
3. Copy the script(s) to the module(s)' `source` directory
4. Update the module(s)' `make.sh` script(s) as follows
    * Uncomment the line beginning `#source "${REPO_ROOT}/...` that loads the relevant `run_XXX` shell command
    * Replace the line beginning `#cp "${REPO_ROOT}/...` with commands to copy any needed inputs to the `/input/` directory
    * Uncomment the line beginning `# run_...` to execute the relevant `run_XXX` shell command, and replace the placeholder script name with the name of your script(s).
5. Run the module's `make.sh` script to confirm that the example script executes correctly

The `local_env.sh` settings file at the top level of the repository (created when you run `check_setup.sh` if it didn't exist before) defines the name of executables for software tools like Python and R. If your the name of your local executable is different from the default name you can change it in this file. All such tools you intend to use must be callable from the command line (i.e., must be added to the appropriate system path).

# Repository organization

## Overview

* `README.txt`: This readme file.
* `LICENSE.txt`: The template's MIT License.
* `check_setup.sh`: Creates `local_env.sh` at the root of the repository if it doesn't already exist and checks that repository requirements are met.
* `run_all.sh`: Runs the repository from beginning to end
* `local_env.sh`: Stores settings and paths specific to a user's local environment. This file is not committed to Git.
* `/lib/`: Contains code libraries/packages that are used across multiple parts of the repository.
* `/examples/`: Examples that illustrate how to use the template with specific software tools.
* `/0_raw/`: Contains raw data, images, etc. that are inputs to the code downstream and are committed to the repository.
* `/1_data/`: Cleans and wrangles the data.
* `/2_analysis/`: Runs the analysis.
* `/3_slides/`: Makes the slides.
* `/4_paper/`: Makes the paper.

## Modules

The template is organized into *modules*. A module is a subdirectory with a `make.sh` script at its root, a `/source/` subdirectory,
and an `/output/` subdirectory. Each module is a self-contained unit that runs code in `/source/` to produce output in
`/output/`. If a module uses inputs beyond the code itself (e.g., data stored elsewhere in the repository and/or externally), these
are placed in an `/input/` subdirectory with copies (and/or symlinks) of the relevant inputs.

Out of the box, the template contains 4 modules, `1_data`, `2_analysis`, `3_slides`, and `4_paper`. The subdirectory `0_raw` is not a module because it does not contain code -- it is only used for storing static data.

## Make scripts

The script `make.sh` runs a given module from beginning to end. More specifically, it:

* Loads local settings and paths from `local_env.sh`
* Loads shell commands from `/lib/shell/`
* Clears the `/output/` directory
* Populates the `/input/` directory
* Runs the scripts in `/source/` with a sequence of command-line calls 
* Logs everything in `/output/make.log`

The calls to the individual scripts are governed by a set of shell commands named `run_python`, 
`run_R`, etc. that are defined in `lib/shell/`. These are very simple wrappers that
issue the appropriate command line calls to run a given script. You could replace these 
with direct command-line calls -- for example, you could replace the line

```
run_python wrangle_data.py ../$LOGFILE
```

in `1_data/make.sh` with

```
python3 wrangle_data.py >> ../$LOGFILE
```

The advantages of using the wrapper commands include:

* They use executable names defined by `local_env.sh`, so that the code can work across machines with different local configurations
* They clean up LaTeX auxiliary files
* They copy LaTeX output files to the `output` directory, whereas `pdflatex` places output in the same directory as the code by default
* They copy default Stata logs into `/output/make.log`
* They handle differences in Stata command line syntax across operating systems
* They handle cases where scripts terminate with errors in a friendly way


# FAQ

1. Question

   *Answer*

2. Question

   *Answer*
