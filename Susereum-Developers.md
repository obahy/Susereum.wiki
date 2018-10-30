# Susereum Developer's Setup Guide
If you are planning to contribute code to the Susereum project, please review the contributing guide: [Contributing Guide](https://github.com/obahy/Susereum/wiki/Susereum-Contributing-Guide)

Supported operating systems: Ubuntu 16.04

Information regarding Susereum Architecture [Susereum Architecture](https://github.com/obahy/Susereum/wiki/Susereum-Architecture)

The following steps will guide throughout the process of getting the necessary components to contribute to the Development of Susereum. The first component that we will address is the Sawtooth Blockchain Module. Then we will discuss the Github module and its components.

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
    got clone https://github.com/obahy/Susereum.git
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

### Step Four: Create pubic key
Each node in the Susereum network needs a pair of keys. We will create a pair for our user and a pair for the validator.
```bash
    sawtooth keygen (create usuer pair keys)
    sawadm keygen   (cresate validator pair keys)
```

### Step Five: Start Susereum
For this step we will have to open multiple terminal.
* open 6 terminals and follow step three
* start REST API
    - go to the first terminal and run: `sawtooth sawtooth-rest-api -v`
* start validator`
    - go to the second terminal and run: `sawtooth sawtooth-validator -vv`
* start all processor families, each processor family needs to run on its own terminal
    - got to the next terminal and run:
        - `cd bin/`
        - `python3 code_smell-tp -v`
    - got to the next terminal and run:
        - `cd bin/`
        - `python3 health-tp -v`
    - got to the next terminal and run:
        - `cd bin/`
        - `python3 suse-tp -v`

Susereum's Developers can use the command line interface of each processor family to test and validate their changes. Details of all command line interfaces can be found at: [CLI Command Reference](https://github.com/obahy/Susereum/wiki/Susereum-CLI_Reference)

More information regarding sawtooth installation and components can be found in Sawtooth Documentation: [Sawtooth Documentation](https://sawtooth.hyperledger.org/docs/core/releases/latest/contents.html)

## Github Module
### Running Susereum GitHub script
In order for Susereum to listen to events from any repository that has it installed, the Susereum server requires a script to be running that is listening to those events.

GitHub Apps require a webhook URL to listen to GitHub events. For the Susereum GitHub app, this is the GitHub listening script. However, to protect our server we use a proxy as the webhook url. This proxy listens to webhooks from GitHub and forwards them to the GitHub listening script on the server.

#### Step 1: Remoting into Susereum server
To remote into the Susereum server to start the scripts, open a terminal/command prompt and run the following command. Please contact Susereum's lead developers if you require the password to this server.
`ssh practicum2018@129.108.7.2`

If it is your first time logging into the server, you will be asked if you want to accept the connection please type Yes. You will only have to do this once on your computer.

You should get the following output:
![SSH](https://github.com/obahy/Susereum/wiki/images/ssh.png)

*Note: If you are not on the UTEP campus, please use a UTEP VPN to connect to the server's IP address*

#### Step 2: Running the Smee Proxy
First remote into the Susereum server.

Navigate to where the GitHub script is located:
`cd ~/Desktop/Github`

Run the Smee client:
`smee -u https://smee.io/XviEAcJZCaJ9jnW`

You should get the following output:
```
Forwarding https://smee.io/XviEAcJZCaJ9jnW to http://127.0.0.1:3000/
Connected https://smee.io/XviEAcJZCaJ9jnW
```

The proxy is now running, leave this in the background.

#### Step 3: Running the GitHub Listening Script
Again, remote into the Susereum server.

##### Setting up Environment Variables
The GitHub listening script requires some environment variables to authenticate itself. The GITHUB_APP_IDENTIFIER and GITHUB_WEBHOOK_SECRET are already loaded on every Susereum server terminal.

Navigate to where the Private Key is located:
`cd ~/Desktop/Github`

Export the GITHUB_PRIVATE_KEY variable:
``export GITHUB_PRIVATE_KEY=`awk '{printf "%s\\n", $0}' private-key.pem` ``

To verify that your environment variables are set up correctly, you can enter:
`env`
If your private key was stored you should see something similar to this:
```
GITHUB_PRIVATE_KEY=-----BEGIN RSA PRIVATE KEY-----
						Blah blah blah key stuff
						-----END RSA PRIVATE KEY-----
```
##### Running the Script
Still in ~/Desktop/Github, run the following command:
`python gitApiListener.py 3000`
The 3000 tells the script to listen on port 3000, because that is the port that the Smee proxy is forwarding to.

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

##### Results
Now, look back at those terminals/command prompts where you ran the smee proxy and python GitHub listening script in, you should start seeing some activity.

On the Smee proxy terminal:
![Smee Proxy Test](https://github.com/obahy/Susereum/wiki/images/smee_proxy_test.png)
On the GitHub script terminal:
![GitHub Script Test](https://github.com/obahy/Susereum/wiki/images/github_script_test.png)

### Step 4: Editing the script
1. SSH into the Susereum server
`ssh practicum2018@129.108.7.2`
2. Navigate to the script
`cd ~/Desktop/Github`
3. Edit the script. There are multiple methods of editing the script, including `nano`, `vim`, `emacs`, etc. We will assume the developer is familiar with vim.
`vim gitApiListener.py`

Please see [https://developer.github.com/v3/activity/events/types/](https://developer.github.com/v3/activity/events/types/) for a list of webhook events that may be subscribed to and their associated payloads.

*Note: From the [Building Your First GitHub App](https://developer.github.com/apps/building-your-first-github-app/) tutorial, the script is originally written in Ruby. This is because GitHub is written in Ruby, and their Octokit library is for Ruby scripts. The Susereum GitHub script uses Python for consistency with the rest of the project and the current developers prefer it. Therefore, the script contains extra functions that validate webhook events received from GitHub, and authenticate requests to GitHub to change or create new files.*

### Troubleshooting
* Port 3000 is already being used
This means that another process is currently running in the background using that port. This probably means that a terminal was left running the githubListeningScript.rb and did not terminate it correctly. To terminate it, make sure you are using the same user account that was used to run the script in the first place (probably practicum2018). Run “$ ps -A | grep python” which gives you a list of all the python scripts running with their PIDs. Take note of the PID for the script you want to kill and then run `pkill -9 <PID>`. You can run the ps command again to make sure the script was killed, so it shouldn’t show up anymore. You should now be able to run the githubListener.py.
* remote: Permission to susereum/SampleProject1.git denied to “your github username”
You are not a collaborator on the current project you want to make changes to.
