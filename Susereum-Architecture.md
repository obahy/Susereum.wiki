## Code Analysis Module

## GitHub Module
### GitHub Apps
Susereum interacts with GitHub through a Github App. Public GitHub Apps may be installed on any GitHub repository by the owner of that repository. To search for public GitHub Apps, a user may go to the [GitHub Marketplace](https://github.com/marketplace). As of right now, the Susereum GitHub App is not public and only the createor of the app may install it on their repositories.

The official Susereum GitHub account is susereum@gmail.com. Please contact Susereum's lead developers if you require the credentials to this account.

For a tutorial on how to create and setup a GitHub App, please see the official GitHub Developer guide [Building Your First GitHub App](https://developer.github.com/apps/building-your-first-github-app/)

### GitHub Repositories with Susereum installed
Since the Susereum GitHub App is not currently public, the only repositories with the app installed are repositories made by the official Susereum GitHub account. These repositories are used to simulate any GitHub software repository that is interested in using Susereum to track its health measures.

For convenience sake, the GitHub integration team’s personal GitHub accounts have been added as the collaborators on these sample repositories. This allows them to easily push new code changes to those repositories to test that Susereum can successfully listen to those pushes.

### Susereum GitHub App Settings
To edit the GitHub App settings, you log in to the Susereum GitHub account, click the user icon in the top-right corner / settings / Developer settings / GitHub Apps and click Edit beside the Susereum app.
#### Permissions and Events
In the Susereum GitHub app, you can specify what permissions, and events you want GitHub to notify you in your application. Below is a screenshot of some permissions that can be activated.
![Permissions](https://github.com/obahy/Susereum/wiki/images/permissions.png)
![Event Subscribing](https://github.com/obahy/Susereum/wiki/images/subscribing.png)
Below is a list of Susereum’s current permissions and events:
Permissions Name|Access Level
-|-
Repository Contents|Read and Write
Repository Metadata | Read
Push | Subscribed to event

One reason you might go into these settings is to install it on another sample repository. You can do this by going to the Install App, clicking the Cog, choosing Only select repositories and then selecting any Susereum GitHub account’s repositories.

You might also want to publish this app to the GitHub marketplace for any project to install by going to Advanced and Make public.

Another reason you may want to edit the GitHub App Settings is to modify the permissions it has. For example, if we want to listen to whenever a new collaborator joins a project, maybe to prompt them to install the Susereum blockchain client, we would go to Permissions & webhooks, give the app Organized members read-only access and at the bottom subscribe to the Member event.

*Note: Anytime permissions are changed, all owners of repositories with Susereum installed will receive an email asking if they agree to Susereum’s proposed permission changes. Until they accept the changes, Susereum can NOT listen to those events.*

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
* Peered - A bidirectional relationship that forms the base case for application-level message passing (gossip).

### Family Transaction
Data model and transaction language are implemented in a transaction family. The Family transaction process all transactions, and it is in charge of validating the data and format within them.

The Family Transaction Module consists of three core families each family handles different business logic:
1. [code-smell](https://github.com/obahy/Susereum/wiki/Susereum-Transaction-Family-Specification)
2. [health-measure](https://github.com/obahy/Susereum/wiki/Susereum-Transaction-Family-Specification)
3. [suse](https://github.com/obahy/Susereum/wiki/Susereum-Transaction-Family-Specification)

Susereum is built on top of Hyperledger Sawtooth v1.0.5. For more details regarding the three sub-modules and the internal functions of the blockchain you can consult the official documentation of [Hyperledger Sawtooth](https://sawtooth.hyperledger.org/docs/core/releases/latest/contents.html)
