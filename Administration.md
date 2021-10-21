# Join the admin team!

We welcome you help with administering the real-time inference system. If you'd like to get involved, please [check out the on-boarding info for the Orcasound open source community]() and let us know you'd like to help maintain the system.

Once on-boarded, your first step will be to read the information in the wiki (here) and discuss any questions with existing administrators. Once you have a handle on how the system works, we can grant appropriate access to cloud-services so you can begin helping.

The OrcaHello project is based in Azure and most of the communication about the project occurs via Teams (default tools during Microsoft hackathons). Other aspects of Orcasound open source projects, including the management of the "swarm" of hydrophone nodes and the live-listening web app designed for community scientists, are deployed beyond Azure and are administered via general Orcasound communication tools. 

# Administrator handbook

## Overview of the system (last update 15 Oct 2021)
Here is a schematic of the OrcaHello system: 

![OrcaHello schematic showing data flow through the machine learning pipeline to moderation & notification components.](https://github.com/orcasound/aifororcas-livesystem/blob/main/Docs/Images/SystemOverview.png)

In a nutshell, some administration may be required for each pictured component of OrcaHello:
1. Pulling audio data streamed from Orcasound hydrophones as quickly as possible (involves coordination with the broader Orcasound administrative community);
2. Predicting when orca calls occur in the data stream (involves keeping model running, strategizing with data scientists and working with moderators to improve models)
3. Maintaining the databases and storage of model outputs (including training data from other Orcasound projects like the [Pod.Cast annotation tool]())

An overall responsibility of administrators is to monitor the costs of the OrcaHello system relative to the credits granted to the project by [Microsoft's AI for Earth program](https://www.microsoft.com/en-us/ai/ai-for-earth) via an Azure subscription.

## Common administrative tasks

### Troubleshoot the live system

1. Ensure the containers are running. (In Azure, view `container instances` -> look for something like `live-inference-system-aci-allhydrophones...` -> State should be `running` )

2. Make sure Orcasound data is reaching the Azure blob (look in e.g. `livemlaudiospecstorage.blob.core.windows.net/audiowavs` )

3. Check to see that new rows have recently been added to the CosmoDB database

View Azure CosmoDB databases -> 

Example queries:
* SELECT * FROM c WHERE c.timestamp LIKE "%2021-10-02%"
* SELECT * FROM c WHERE c.comments LIKE "%transients%" <- matches all records with comment that includes the string "transients"

4. 



### Add new admin

### Restart ACI container(s)

### Add a hydrophone location

### Add a moderator

### Manage moderator email list

### Manage subscriber email list(s)

