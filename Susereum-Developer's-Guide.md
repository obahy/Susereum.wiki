**Introduction**
----------------


### **What is Susereum?**


Susereum is a software system that aids software projects towards more
sustainable code. This is accomplished by developers/contributors of a 
project, agreeing and enforcing a set of code standards that are 
designed to prevent future code smells.


Susereum keeps track of all agreements and records throughout the 
project’s lifecycle with blockchain. Susereum also evaluates that a 
project’'s metadata is meeting these set standards.


### **Why Use GitHub?**


GitHub is the best place to store records for every unique individual 
project throughout its entire lifecycle. The following records will be 
found in every project: set of health measures, project health 
evaluation reports, proposal history, and project contributors.


**Requirements**
----------------


-   Ubuntu 16.04


-   Python 2.7


-   Python 3.5 or higher


-   Git


-   Sawtooth


    -   Susereum is required to be run on blockchain. Use the following link on how to install the components of
        Sawtooth on Ubuntu 16:
        [How to install Sawtooth](https://sawtooth.hyperledger.org/docs/core/releases/latest/app_developers_guide/ubuntu.html)


    -   For more details regarding the internal functions of the blockchain,
        you can consult the official documentation of 
        [Hyperledger Sawtooth](https://sawtooth.hyperledger.org/docs/core/releases/latest/contents.html)

|  **Python Module** |  **Required Libraries**|
|-------------------| -----------------------------------------|
|GitHub            |  toml, requests                          |
| Sawtooth          |  toml, yaml                              |
| Code Analysis     |  pandas                                  |
| GUI               |  Gtk 3.0, PyGObject, requests, matplotlib|


*Note: script "**install.sh**" under ServerSideScripts can run on 
Ubuntu to install the required libraries*


## Developing Susereum for Personal Use
For developers who wish to modify or view the code base for Susereum can do so on their system/machine by cloning the following GitHub link:

> <https://github.com/obahy/Susereum.git> 

### Susereum Developer's Setup Guide
If you are planning to get familiar with the codebase and developing on the Susereum product, please read the upcoming sections. 

Information regarding Susereum Architecture [Susereum Architecture](https://github.com/obahy/Susereum/wiki/Susereum-Architecture)

The following steps will guide throughout the process of getting the necessary components to contribute to the Development of Susereum. The first component that we will address is the GitHub Module and its components. Next, we will discuss the Sawtooth Blockchain module.

## Contributing to the Susereum GithHub ModuleScript

**Running Susereum**
--------------------


You will need to run the server from two different terminals. The first 
one is for the proxy to connect to the server, and the other is for the 
server listening in the proxy.


### **Starting the Team Viewer Server**


In the Susereum’'s Github App Settings, you will notice the Homepage URL and Webhook URL have a smee URL.  Note: *Please keep in mind if you want to run the server out of campus please use a VPN to connect to  UTEP’s 's IP address.*


On your terminal/command prompt SSH command into the server by entering:

```
    ssh <server_user_id>\@<use.your.IP.address>
    password:<yourpassword>
```

If it is your first-time logging into the server, you will be asked if 
you want to accept the connection please type Yes. You will only have to 
do this once on your computer.


You should get the following output:


![SSH](https://github.com/obahy/Susereum/wiki/images/ssh.png)

### **Run the Smee Proxy**


Using the previous steps on the same terminal from “Start Team Viewer 
Server" Section.


First, navigate your current path to Desktop/Github.


Install:

```
  npm install --global smee-client
```


Run the client:

```
  smee -u https://smee.io/XviEAcJZCaJ9jnW
```


You should get the following output:

```
Forwarding https://smee.io/XviEAcJZCaJ9jnW to http://127.0.0.1:3000/
Connected https://smee.io/XviEAcJZCaJ9jnW
```

The proxy is now running, leave this in the background.


### **Running GitHub App scripts**


Now, open another terminal/command prompt and ssh, in the same way, 
mentioned “"Starting the Server Section”" and navigate to the same 
directory. (Connect to the server once again).


**Setting up Environment Variables**
------------------------------------


Now you need to enter some environment variables. You may want to save these in a text file somewhere in your computer for easy access.


Enter the following commands:

```
  export GITHUB\_APP\_IDENTIFIER=<appid>
```


Note: *the ID can be found in the About section of the GitHub App 
general settings page*

```
  export GITHUB_WEBHOOK_SECRET="<yoursecret>" -->
  export GITHUB_PRIVATE_KEY=`awk '{printf "%s\\n", $0}' <your_private_key>.pem`
```


*Note: Don’'t forget that backtick at the end of  .pem\` and that you are 
at the path of where your private path key file is stored.*


### **Setting up Environment Variables correctly**


To make sure your environment variables are set up correctly you can 
enter the following command:

```
  env
```

A list of your local environment variables will be displayed.


If your key was stored correctly you should have something similar to 
this:


```
    GITHUB\_PRIVATE\_KEY=
    --------BEGIN RSA PRIVATE KEY----------
    Blah blah blah key stuff
    --------END RSA PRIVATE KEY----------
```

**Running scripts**
-------------------


Now anytime somebody pushes to the SampleProject1 and SampleProject2 repositories, that gitApiListener.py should run.


Type the following:

```
  python <scriptname.py> 3000
```

*Note: We write 3000 since our proxy is on port 3000*

#### Testing the Push event
We are going to test if the gitApiListener python script we just ran in the previous section is actually listening for changes done to any project found in Susereum ‘s repositories.  *Important: To test this, you must be a collaborator or owner to the project you are pushing to.*

1. Clone a project with Susereum installed
	1. In a new terminal enter:
	`git clone https://github.com/susereum/SampleProject1.git`
2. Make a change to the project
	1. Edit any of the files in the repository, create a new file, or delete a file (except for the SuseMeasures.suse file which is required for code analysis)
3. Push your changes
	1. Add all of your changes to be prepared to commit
	`git add -A`
	2. Create the commit with a message
	`git commit -m "I'm making a change"`
	3. Push that commit to GitHub (it may prompt you to authenticate your GitHub account)
	`git push`

### Results
Now, look back at those terminals/command prompts wherethat you ran the smee proxy and python GitHub listening script in, you should start seeing some activity.

On the Smee proxy terminal:
![Smee Proxy Test](https://github.com/obahy/Susereum/wiki/images/smee_proxy_test.png)


On the GitHub script terminal:
![GitHub Script Test](https://github.com/obahy/Susereum/wiki/images/github_script_test.png)

### Step 4: Editing the script
1. SSH into the Susereum server
`<server_user_id>\@<use.your.IP.address>`
2. Navigate to the script
`cd ~/Desktop/Github`
3. Edit the script. There are multiple methods of editing the script, including `nano`, `vim`, `emacs`, etc. We will assume the developer is familiar with vim.
`vim gitApiListener.py`

Please see [https://developer.github.com/v3/activity/events/types/](https://developer.github.com/v3/activity/events/types/) for a list of webhook events that may be subscribed to and their associated payloads.

*Note: From the [Building Your First GitHub App](https://developer.github.com/apps/building-your-first-github-app/) tutorial, the script is originally written in Ruby. This is because GitHub is written in Ruby, and their Octokit library is for Ruby scripts. The Susereum GitHub script uses Python for consistency with the rest of the project and the current developers prefer it. Therefore, the script contains extra functions that validate webhook events received from GitHub, and authenticate requests to GitHub to change or create new files.*

## Sawtooth Module

### Step One: Install Sawtooth for Ubuntu
Add the stable repository to your system. Run the following commands
```bash
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 8AA7AF1F1091A5FD
    sudo add-apt-repository 'deb http://repo.sawtooth.me/ubuntu/1.0/stable xenial universe'
    sudo apt-get update
```

Sawtooth consists of several Ubuntu packages that can be installed together using the sawtooth metapackage. Run the following command.<br>
```bash
    sudo apt-get install -y sawtooth
```

### Step Two: Clone Susereum repo
**Note**: we should have git install in your machine.
```bash
    cd $HOME
    git clone https://github.com/obahy/Susereum.git
```

After getting the repository, go to the folder and complete the working directory.
```bash
    cd $HOME/Susereum
    mkdir data logs key policy
```
### Step Three: Create SAWTOOTH_HOME variable
Run the following command to specific our work directory.
```bash
    cd $HOME/Susereum
    export SAWTOOTH_HOME=`pwd`
```

### Step Four: Create public key
Each node in the Susereum network needs a pair of keys. We will create a pair for our user and a pair for the validator.
```bash
    sawtooth keygen (create usuer pair keys)
    sawadm keygen   (cresate validator pair keys)
```

### Step Five: Start Susereum
For this step we will have to open multiple terminal.
* Run sawtooth-rest-api
* Run sawtooth validator
* Load Settings Family (Open new terminal):
    - run: `settings-tp -v`
* Load blocklist (Open new terminal):
    - add: `sawtooth blocklist` and sawtooth-susereum should start running
    - Install Visual Studio (VS) Code, create a 'GitHub Extension' and open the Susereum folder. Use the following instructions in VS Code:
    - ```git branch
       git fetch
       git status
      ```
    - to remove the data keys and logs, please navigate to the sawtooth directory and enter the following commands:
       ```rm -rf data
       rm -rf keys
       rm -rf logs 
       ```
* start all processor families, each processor family needs to run on its own terminal
    - go to the next terminal and run:
        - `cd bin/`
        - `python3 code_smell-tp -v`
    - go to the next terminal and run:
        - `cd bin/`
        - `python3 health-tp -v`
    - go to the next terminal and run:
        - `cd bin/`
        - `python3 suse-tp -v`

Susereum's Developers can use the command line interface of each processor family to test and validate their changes. Details of all command line interfaces can be found at: [CLI Command Reference](https://github.com/obahy/Susereum/wiki/Susereum-CLI_Reference)

More information regarding sawtooth installation and components can be found in Sawtooth Documentation: [Sawtooth Documentation](https://sawtooth.hyperledger.org/docs/core/releases/latest/contents.html)



## How Susereum Achieves Sustainable Code

## Code Analysis

### Background
This module analyzes a project's source code and generates a results.csv file that contains metrics related to 9 code 
smells that include Large Class, Small Class, Large Method, Small Method, Large Parameter List, God Class, 
Inappropriate Intimacy, Comment-to-code ratio (upper and lower bounds).

This module uses a 3rd party tool to perform analysis on the code. The wrapper is basically an interface to filter 
out the results generated from SourceMeter 8.2.0. SourceMeter performs many different types of analysis on the supplied 
code base project directory.

As of the latest release, the Code Analysis module only analyzes Java projects and Python projects. 


### Extending the Code Smells
To extend what code smells that Susereum recognizes, one must be able to find metrics that correspond to, and are 
indicative of, a particular smell. The current implementation of the Code Analysis module recognizes 9 smells:

1. Small Class
2. Large Class
3. Small Method
4. Large Method
5. Large Parameter List
6. God Class
7. Inappropriate Intimacy
8. Small Comment-to-Code Ratio
9. Large Comment-to-Code Ratio 

For the Code Analysis module to recognize these smells, there must be metrics that are generated by Source Meter that
correspond to the smells. These are following metrics found that correspond to the 9 smells:

- LOC - Lines of Code (Class/Method Levels)
    - Since LOC is a metric that is generated at both Class and Method levels, we can use this Small/Large Class and
    Small/Large Method. 
- NUMPAR - Number of Parameters (Method Level)
    - This can be used for Large Parameter List
- CD - Code Density (Class/Method Levels)
    - This can be used for Small/Large Comment-to-Code Ratio
- NOI - Number of Outgoing Invocations (Class Level)
    - We can use this to infer possible God Classes
- CBO - Number of Directly Used Other Classes (Class Level)
    - We can use this to infer possible Inappropriate Intimacy

Inside of `SourceMeter_Interface/src/constants.py`, there are the following defined constants:
- `CLASS_KEEP_COL`
    - This is a Python list containing column names that will be kept for Source Meter-generated metrics at the Class level.
- `METHOD_KEEP_COL`
    - This is a Python list containing column that will be kept for Source Meter-generated metrics at the Method level.
    
A complete list of Source Meter metrics can be found at: https://www.sourcemeter.com/resources/

If one were to want to extend the smells detected by the Code Analysis module, one would need to find metrics that correspond
to a smell. As long as Source Meter outputs this metrics, only a quick modification to `CLASS_KEEP_COL` or `METHOD_KEEP_COL` would
need to be made. Specifically, adding in the metrics name to the list. It is important to note, however, that any modifications
to the metrics must also be incorporated in the health function, in the Sawtooth Health Family, as well as in the 
Sustainability Measures file. 


### Extending Language Support
Source Meter supports the following languages:

- Java
- C
- C++
- C#
- Python
- RPG

The current implementation of the Code Analysis module only recognizes Java and Python projects. If one were to want 
to extend the Code Analysis Module to support other languages, one would need to make the necessary modifications 
inside of `sourceMeterWrapper.py`, which is located in `/<Path to Susereum>/CodeAnalysis/SourceMeter_Interface/`.

Inside of this file, there is the following functions: 

- `def get_project_type(directory)`
    - Currently, this function will look in a given directory and count the number of Java files (.java) and the number of 
Python files (.py). If the directory contains more Java files than Python files, the directory is considered to be a 
Java project. If the directory contains more Python files than Java files, the directory is considered to be a Python
project. This would need to be changed to account for other programming languages and their related file extensions. 

- `def exec_metric_analysis(project_dir, project_name, project_type, results_dir)`
    - This function is responsible for constructing the command to execute Source Meter analysis. Currently, this function
    is only capable of constructing commands related to the Java and Python executables that are included in Source Meter.
    This would need to be extended in order to account for whatever language that will be added. In the case of this, it
    may be wise to also extend the `constants.py` file to also create constants that specify the path to executables for
    these other languages. 
- `def consolidate_metrics(project_name, project_type, results_dir):`
    - This function in responsible for consolidating metrics that are generated from Source Meter analysis into a 
    single CSV file that contains only those metrics that are related to smells that Susereum recognizes. A change to this function would be needed because depending on what type of project is being analyzed, Source Meter will generate its files in a directory that corresponds to the executable used and the project type. For example, a Java project will require Source Meter's Java executable. When this executable is ran, Source Meter will generate its files in: `<Path to results directory specified>/<project name>/java/`. Extending the language support for the wrapper would require one to account for this Source Meter behavior. 

## Sawtooth Blockchain Module
Sawtooth consist of three sub-modules that handle diverse tasks from validating blocks to processing and verifying the proper format and use of code smell, proposals, and commits.

### REST-API
Hyperledger Sawtooth provides a pragmatic RESTish API for clients to interact with a validator using common HTTP/JSON standards. It is an entirely separate process, which once running, allows transactions to be submitted and blocks to be read with a common language-neutral interface.

The REST API treats the validator mostly as a black box, submitting transactions and fetching the results.

### Validator
The Validator module acts ass a middleman between the REST API and the Family Transaction. This Module processes most of the blockchain related operations like consensus protocol, validating and generating blocks. The validator module also interacts as a network layer for Sawtooth. This layer is responsible for peers communication, network, and message delivery.

Sawtooth defines three states related to the connection between any two validator nodes:

* Unconnected
* Connected - A connection is a required prerequisite for peering.
* Peered - A bidirectional relationship that forms the base case for application-level message passing.

### Family Transactions
The data model and transaction language are implemented in a transaction family. The Family transaction processes all transactions, and it is responsible for validating the data its format.

The Family Transaction Module consists of three core families each family handles different business logic:
1. [Code Smells](https://github.com/obahy/Susereum/wiki/Susereum-Transaction-Family-Specifications)
2. Health Measures
3. Suse

For more details regarding Sawtooth and its modules will later be discussed in this guide. Additional information can be found in the official documentation of [Hyperledger Sawtooth](https://sawtooth.hyperledger.org/docs/core/releases/latest/contents.html)


## Implementing the GUI

## Susereum GUI
Susereum GUI is developed using GIMP Toolkit (a.k.a GTK). GTK is a multi-platform toolkit for creating graphical user interfaces. GTK supports [wide range of languages](https://www.gtk.org/language-bindings.php) including Python and Java. 

For this particular project, we have used GTK 3.0. More information about GTK can be found on [Gtk.org](https://www.gtk.org/)

### GUI Dependencies

Since we have used Ubuntu as the primary OS for Susereum development, the steps to install the GUI dependencies are as follows:

#### Install Python

```bash
    sudo apt-get -y install python
```

### #Install pip for Python

``` 
    bash
    sudo apt-get -y install python-pip python-dev build-essential 
    sudo pip install --upgrade pip
    sudo pip install --upgrade virtualenv
```

#### Install GTK and related libraries

``` 
    bash
    sudo apt-get install libgtk-3-dev 
    sudo apt install libgirepository1.0-dev
    sudo pip install toml
    sudo pip install matplotlib
    sudo pip install requests
```

### GUI Screens
Add the screens and explain a little about them.
You should get the following output:
![SSH](https://github.com/obahy/Susereum/wiki/images/ssh.png)

*Note: If you are not on the UTEP campus, please connect using a UTEP's VPN*


## Health Measure Module

## **Health Measure Functions to Assess Sustainability of Software**

**Purpose**

 Incentivize and quantify the health and sustainability of code contributions, and ultimately promote sustainable software development practices based on the following requirements:


1.  Occurrence of a code modification. When the codebase is modified, the network applies health measure functions to estimate the *improvement* or *declination* of the overall health of the codebase because of this modification.

2.  The specific measurement functions are applied to assess code health, and a resulting positive value indicates health *improvement* and a negative value indicates *declinations* in overall health.


**Function**

Covers all the conditions, validations, and calculations to estimate improvement or declination of the overall health of the project based on the following requirements:


1.  Receive the *Code Analysis* (Sourcemeter) file which evaluates the complete codebase of the project and contains the *Code* *Metrics (cm)*.

2.  Upload the Code Smells file which is previously setup for the
    specific project.

3.  Read each line in the *Code Analysis* file and evaluates each *Code Metric (cm)* against each corresponding *Code Smell* with the *Health* *(h)* functions.

4.  Reward each *Code Metric* *(cm)* with 100 units when it complies with the *Code Smell*.

5.  Penalize each *Code Metric* by subtracting units when it does not comply with the *Code Smell.*

6.  Build a quadratic function to penalize *Code Metrics* *(cm)* that
    are over the large *Code Smell (lcs)* set. Apply penalization up to
    two times the large *Code Smell (2\*lcs)* and anything over that
    sets the *health to zero (h = 0 when cm \> 2\*lcs)*

7.  Build a quadratic function to penalize *Code Metrics* *(cm)* that
    are under the small *Code Smell (scs)*. *Code Metrics (cm)* are
    always greater or equal to zero

8.  Get average of calculated health of all *Code Metrics* and repeat
    for the rest of *Code Smells* than apply.

9.  Get average of each calculated health of all *Code Smells* to get
    total *health* which represents the total health measure of the code base. Compare the health measure against the previous health measure of the project to assess health improvement or health declination.


**Health Measure Functions**

Use formulas to calculate and validate conditions of the *Code Metric* *(cm)* value, which are, less than the small *Code Smell  Metric (scm)* for penalization*,* greater than the large *Code Smell Metric (lcs)* for penalization*, or* none of them for reward. This is to calculate the *health* *(h)* of each line of evaluated code included by the code analysis.


1.  The reward constant (*rw*) stores 100. This value is the total of
    units rewarded for complying with the corresponding *Code Smell* parameters. It is also used to calculate the health function.

<p align="center">
<img src="https://latex.codecogs.com/gif.latex?rw&space;=&space;\&space;100" title="rw = \ 100" /></a>
</p>

2.  The *health* (*h*) variable is initialized with zero. It stores the
    calculated value of health code once the formula is applied.

<p align="center">
<img src="https://latex.codecogs.com/gif.latex?\&space;\&space;h&space;=&space;\&space;\&space;0" title="\ \ h = \ \ 0" />
</p>

3.  Condition for penalization when code metric is under small *Code Smell* (*cm \< scm*)

<p align="center">
<img src="https://latex.codecogs.com/gif.latex?h&space;=&space;\&space;rw&space;-&space;\&space;\&space;\frac{\left(&space;cm&space;-&space;\&space;scs&space;\right)^{2}}{\text{scs}^{2}}*rw" title="h = \ rw - \ \ \frac{\left( cm - \ scs \right)^{2}}{\text{scs}^{2}}*rw" />
</p>

4.  Condition for penalization when code metric is over large *Code
    Smell* *(cm \> lcs)*

<p align="center">
<img src="https://latex.codecogs.com/gif.latex?\&space;\&space;h&space;=&space;\&space;\&space;rw&space;-&space;\&space;\&space;\frac{\left(cm&space;-&space;\&space;lcs&space;\right)^{2}}{\text{lcs}^{2}}*rw" title="\ \ h = \ \ rw - \ \ \frac{\left(cm - \ lcs \right)^{2}}{\text{lcs}^{2}}*rw" />
</p>

5.  Condition for reward when none of the conditions for penalization are met then *cm* \>= *scm* and *cm* \<= *lcs*

<p align="center">
<img src="https://latex.codecogs.com/gif.latex?h&space;=&space;\&space;\&space;rw" title="h = \ \ rw" />
</p>


**Case**

a)  Code submission with a set of ten classes and *Code Metric* for
    *Code Smell* line of code (LOC).

b)  small *Code Smell (scs)* is set to 100 and large *Code Smell (lcs)*
    is set to 200.

c)  Where *cm* (10, 20, 50) are under small *Code Smell (scs)* it
    applies penalization formula.

d)  Where *cm* (300, 360, 400, 500) are over large *Code Smell (lcs)* it
    applies penalization formula.

e)  Where *cm* (100, 150, 200) are between *scs* and *lcs* it applies
    100 units reward.

f)  Get average of the ten health values to calculate the total health
    for that *Code Smell*.

![Health Case](https://github.com/obahy/Susereum/wiki/images/Healthcase1.png)

![Health Graph](https://github.com/obahy/Susereum/wiki/images/Healthgraph1.png)



**Accessing Susereum's Application Settings**
---------------------------------------------


### **Susereum GitHub account**


As of now, Susereum is not a public application, it is only available to 
the owner and current contributors.  For this reason, a new GitHub 
account was created specifically for Susereum. The credentials to access 
this account are the following:


```
Email: susereum@gmail.com
Password: rFmqNBlr8Gw6
```

### **GitHub App Settings**


To edit the GitHub App settings, you log in to the Susereum GitHub 
account, click the user icon in the top-right corner / settings / 
Developer settings / GitHub Apps and click Edit beside the Susereum app.


### **Permissions and Events**


In the Susereum GitHub app, you can specify what permissions, and events you want GitHub to notify you in your application. Below is a screenshot of some permissions that be activated.


![Permissions](https://github.com/obahy/Susereum/wiki/images/permissions.png)

![Event Subscribing](https://github.com/obahy/Susereum/wiki/images/subscribing.PNG)


Below is a list of Susereum's current permissions and events:

| **Permissions Name** |  **Access Level**|
|----------------------| ---------------------|
|Repository Contents  |  Read and Write|
| Repository Metadata  |  Read|
| Push                  | Subscribed to event |


One reason you might go into these settings is to install it on another 
sample repository by going to the Install App, clicking the Cog, 
choosing Only select repositories and then selecting any Susereum GitHub account’'s repositories.


You might also want to publish this app to the GitHub marketplace for 
any project to install by going to Advanced and Make public.


*Note: Anytime permissions are changed, all owners of repositories with 
Susereum installed will receive an email asking if they agree to 
Susereum’'s proposed permission changes. Until they accept the changes, 
Susereum can NOT listen to those events.*



**Helpful links**
-----------------


Here are some helpful links that will help you navigate through the 
Susereum product:

Video on how to edit Suseruem scripts on your local machine/device:

> <https://drive.google.com/open?id=1SA41HhLmiXrnO5CyacVwMkrxVZkzMJvx>