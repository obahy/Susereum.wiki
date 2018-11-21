**Susereum Developer’s Guide**
==============================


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


-   Sawtooth


    -   Use the following link for the steps to install Sawtooth on
        Ubuntu 16:
        <https://sawtooth.hyperledger.org/docs/core/releases/latest/app_developers_guide/ubuntu.html>


    -   For more details regarding the internal functions of the blockchain,
        you can consult the official documentation of [Hyperledger Sawtooth]
        (https://sawtooth.hyperledger.org/docs/core/releases/latest/contents.html)

|  **Python Module** |  **Required Libraries**|
|-------------------| -----------------------------------------|
|GitHub            |  toml, requests                          |
| Sawtooth          |  toml, yaml                              |
| Code Analysis     |  pandas                                  |
| GUI               |  Gtk 3.0, PyGObject, requests, matplotlib|


*Note: script "\"**install.sh**\" under ServerSideScripts can run on 
Ubuntu to install
 the required libraries*

### Family Transaction
The data model and transaction language are implemented in a transaction family. The Family transaction processes all transactions, and it is responsible for validating the data its format.

The Family Transaction Module consists of three core families each family handles different business logic:
1. [Code Smells](https://github.com/obahy/Susereum/wiki/Susereum-Transaction-Family-Specification)
2. [Health Measures](https://github.com/obahy/Susereum/wiki/Susereum-Transaction-Family-Specification)
3. [Suse](https://github.com/obahy/Susereum/wiki/Susereum-Transaction-Family-Specification)


**Accessing Susereum’'s Application Settings**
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


Below is a list of Susereum’'s current permissions and events:

| **Permissions Name** |  **Access Level**|
|----------------------| ---------------------|
|Repository contents  |  Read and Write|
| Repository metadata  |  Read|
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


**Running Susereum**
--------------------


You will need to run the server from two different terminals. The first 
one is for the proxy to connect to the server, and the other is for the 
server listening in the proxy.


### **Starting the Team Viewer Server**


In the Susereum’'s Github App Settings, you will notice the Homepage URL and Webhook URL have a smee URL.  Note: *Please keep in mind if you want to run the server out of campus please use a VPN to connect to  UTEP’s 's IP address.*


On your terminal/command prompt SSH command into the server by entering:

```
    ssh [practicum2018\@129.108.7.2](about:blank)
    password:practicum2018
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
  npm install \--global smee-client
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
mentioned “ "Starting the Server Section”" and navigate to the same 
directory. (Connect to the server once again).


**Setting up Environment Variables**
------------------------------------


Now you need to enter some environment variables. You may want to save these in a text file somewhere in your computer for easy access.


Enter the following commands:

```
  export GITHUB\_APP\_IDENTIFIER**=**18490
```


Note: *the ID can be found in the About section of the GitHub App 
general settings page*

```
  export GITHUB\_WEBHOOK\_SECRET**=**”"practicum2018"\"
  export GITHUB\_PRIVATE\_KEY**=**\`awk \'{printf \"%s\\\\n\", \$0}\' private-key.pem\`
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
    GITHUB\_PRIVATE\_KEY=---\-\-\-\--BEGIN RSA PRIVATE KEY-----
   \-\-\-\--
    Blah blah blah key stuff
    \---\-\-\-\--END RSA PRIVATE KEY-----\-\-\-\--
```

**Running scripts**
-------------------


Now anytime somebody pushes to the SampleProject1 and SampleProject2 repositories, that gitApiListener.py should run.


Type the following:

```
  python scriptname.py 3000
```

Note*: We write 3000 since our proxy is on port 3000*


**Helpful links**
-----------------


Here are some helpful links that will help you navigate through the 
Susereum product:



How to edit Suseruem scripts on your local machine/device:

<https://drive.google.com/open?id=1SA41HhLmiXrnO5CyacVwMkrxVZkzMJvx>


Link to clone Susereum project for developers who wish to modify and 
view the code base:

<git\@github.com:obahy/Susereum.git>