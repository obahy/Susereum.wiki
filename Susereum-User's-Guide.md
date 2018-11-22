## Background

Susereum is a software system that aids software projects towards more
sustainable code. This is accomplished by enforcing a set of code standards that are 
designed to prevent or mitigate the implementation future code smells.


Following this further, Susereum keeps track of all agreements and records throughout the 
project’s lifecycle using blockchain. Susereum also evaluates that a project’s metadata is meeting these set standards.

The following guide provides the requirements and steps for users who are interested in incorporating Susereum to their GitHub project.


## Requirements

* Windows 10
* Ubuntu 16.04
* Python 3 or higher
  - If you do not have Python installed, you can download it [here](https://www.python.org/downloads/)
* Github account

## Installation

Since Susereum is still currently under development, the Github app is not currently available in your repo. For the time being, you can install Susereum using the following steps:

* Use the Command Prompt/Terminal/your favorite Python Editor to clone or download the Susereum Repository by using the following link: 

```
https://github.com/obahy/Susereum.git
```
* Once you clone the repository, you now have access to all Susereum’s project files. These include
GTK+, GUI application using the PyGObject:

``` 
https://pygobject.readthedocs.io/en/latest/getting_started.html
```

* Locate the login script which can be found under, “Susereum-master/GUI/login_screen.py”. Run the script and enter your GitHub credentials. 

* In future iterations, we will make this process a downloadable file 


Congratulations! You can now start your journey on developing more sustainable code!

## How to use Susereum!

**1) Request Project Listing**
The first step is to request your project codebase to be enlisted in Susereum. Enlisting your codebase allows Susereum to monitor your codebase sustainability, measure sustainability changes over time, and issue credit (Suse) for contributors.

Steps to Request Listing!

**2) Access Project Dashboard**
Your project dashboard provides two functionalities to all your project team members. First, the dashboard provides information on your codebase health and allows you to participate in the [Susereum Protocol](https://github.com/obahy/Susereum/wiki/Susereum's-Protocol).

**3) Redefine Sustainability Metrics**
Any stakeholder in your team can propose new or edit existing metrics by following [Susereum Protocol](https://github.com/obahy/Susereum/wiki/Susereum's-Protocol).

# Features of Susereum

## Code Analysis

### Background
This module analyzes a project's source code and generates a results.csv file that contains metrics related to 9 code
smells that include Large Class, Small Class, Large Method, Small Method, Large Parameter List, God Class,
Inappropriate Intimacy, Comment-to-code ratio (upper and lower bounds).

This module uses a third party tool to perform analysis on the code. The wrapper is basically an interface to filter
out the results generated from SourceMeter 8.2.0. SourceMeter performs many different types of analysis on the supplied
code base project directory.

As of the latest release, the Code Analysis module only analyzes Java projects and Python projects.


### Dependencies:
- Ubuntu 16.04
- Python 2.7
    - Pandas
- Git
- Source Meter 8.2.0 (64-bit) (Free version)

### Setup Guide:
*This setup guide assumes you are running Ubuntu 16.04 with Python 2.7 already installed.*

#### Step One: Install Pandas
From the command line, install Pandas by running the following command:

`$ pip install pandas`

#### Step Two: Install Git
From the command line, install Git by running the following command:

`$ sudo apt install git`

#### Step Three: Install Source Meter
For this step you will have to visit Source Meter's website:

https://www.sourcemeter.com/


You will have to manually download the free version 64-bit version. You will be asked to provide an e-mail address and
then you will receive an e-mail from Source Meter containing a download link to the file. The file you download will
need to be extracted to:

`/<Path to Susereum>/CodeAnalysis/SourceMeter_Interface/`

Once you extract the archive here, ensure that the file path matches as such:

`/<Path to Susereum>/CodeAnalysis/SourceMeter_Interface/SourceMeter-8.2.0-x64-linux`

Right now the current version of Source Meter is 8.2.0, but if the version downloaded does not match, make sure you
make the appropriate changes in:

`/<Path to Suseresum>/CodeAnalysis/SourceMeter_Interface/src/constants.py`

This file contains constants that are used by the Source Meter Wrapper. Details about these constants and how they can
be used can be found in the Developer's Guide, but for  purposes of setting it up, you may have to modify the line:

`SOURCE_METER_DIR_NAME = "SourceMeter-8.2.0-x64-linux`

to:

 `SOURCE_METER_DIR_NAME = "SourceMeter-x.x.x-x64-linux`, where `x.x.x` matches the version number downloaded.

### Usage:
The `sourceMeterWrapper.py` module is inside of `<Path to Susereum>/CodeAnalysis/SourceMeter_Interface/src/`.

This module is the main point of entry for Code Analysis. To use it you must use the command line in the following manner:

`$ python sourceMeterWrapper.py (<GitHub Repo URL> | <System Path to Local Project>) <Path where to save results.csv file>`

Notice there are two parameters when running `sourceMeterWrapper.py`.

1. `GitHub Repo URL` or `System Path to Local Project`:
    - `GitHub Repo URL`: A valid URL to a GitHub repository or a valid GitHub repository commit URL.
    - `System Path to Local Project`: A local system path to a project that is stored locally on the machine running analysis.

2. `Path where to save results.csv file`: This is the local system path directory where the result CSV file should be saved to.


## Adding Features

Currently Susereum offers the discovery of nine code smells. If you wish to see another code smell in future iterations, you can send your request to:

> <Susereum@gmail.com> 