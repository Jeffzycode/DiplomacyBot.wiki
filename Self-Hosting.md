If you wish to host the bot yourself, or even play around with adding some extra features, then this is the page for you. If you are looking for the ideal way to set up the bot in your server after inviting it, please go to the **Setting Up** page using the links on the right side of the page.

For windows users, use the command prompt to perform the required commands.

## Preliminary Installations

1. Install Node.js with version `>= 16.9.0` and npm.

2. Clone the directory.

`git clone https://github.com/Jeffzycode/DiplomacyBot.git`

3. Enter the directory.

`cd DiplomacyBot`

4. Install the necessary packages using the `npm install` command.

`npm install`

## Set up DynamoDB

DiplomacyBot uses AWS DynamoDB to store information such as treaties and channels. With an AWS free tier account, DynamoDB gives 25GB of storage and 25 Read/Write units for free. If you are well-versed with setting up DynamoDB, feel free to deviate from the instructions in this category.

5. Create an AWS Account.

### Setting up IAM

6. Click `Services` and click `Identity and Access Management`. Then, click `Policies` in the left sidebar. Click `Create Policy`.

7. Under the `Services` dropdown, select `DynamoDB`.

8. Under the `Actions` dropdown, select `All DynamoDB Actions`

9. Under the `Resources` dropdown, select `All Resources`.

**Note: I am aware that this could be considered bad practice. The only permission essential to the bot at this time is Table. This step is to make setting up DynamoDB easier.** 

10. Click `Next`. Add any tags that you'd like (these are mainly for organizing policies, and are not essential), and click `Next`.

11. Name the policy, write a short description if you'd like, and click `Create Policy`.

12. On the left sidebar, click `Users` and then click `Add Users`

13. Give the user any username that you'd like, and select `Access Key` for the AWS credential type. Then, click `Next`.

14. Click `Attach Existing Policies Directly`, and click the policy that you created in steps 6 through 11. Then, click `Next`.

15. Add any tags that you'd like (these are mainly for organizing policies, and are not essential), and click `Next`.

16. Review that you've followed the previous steps correctly, and click `Next`.

17. Copy down the `ACCESS KEY` and `SECRET ACCESS KEY` somewhere safe. You'll need them in a future step, and you will not be able to access these again.

### Setting up Tables

18. Click `Services` and click `DynamoDB`.

19. Click `Create Table`. Name the table `servers`. The partition key will be called `id`, and will be a String. Keep the default settings, add any tags you'd like, and click `Create Table`.

**Feel free to deviate from the default settings if you are comfortable. In the default settings, AWS will provision read/write units based on the rate at which they are used. I recommend using this option to prevent you from being charged in cases of high usage.**

20. Repeat step 19 to create tables called `diploChannels`, `countryRoles`, and `treaties`.

## Creating `.env`

By this point, you've finished setting up DynamoDB. The last step is to create a `.env` file with the bot's credentials.

21. Return to the directory `DiplomacyBot` and create a file called `.env`. Copy the template below into the `.env` file and edit in the necessary credentials.

```
DISCORD_TOKEN = The Bot's Token.
PFIX = "~"
AWS_ACCESS_KEY_ID = The Access Key ID from step 17.
AWS_SECRET_ACCESS_KEY = The Secret Access Key from step 17.
AWS_DEFAULT_REGION = The region you are using for DynamoDB (click the dropdown on the top right, next to your username).
MAX_TOTAL_TREATIES = 500
MAX_CLAUSE_LENGTH = 900
MAX_CLAUSES = 50
MAX_TREATY_TITLE_LENGTH = 240
MAX_SIGNATORIES = 20
DISCORD_MAX_MESSAGE_CHARS = 2000
MAX_CHANNEL_TITLE_LENGTH = 100
BOT_DEV_ID = Your own ID
BOT_NAME = What you want the bot to refer to itself as.
```

**Do not publish the .env file.**

22. Start the bot using `node .` in your terminal.

## Synchronization

You may have noticed a few restricted commands in the `DMCommands` folder. Though the bot is designed to keep real-time data from the servers in sync with the data it stores in the database, the databases could sometimes become out of sync with servers, which could be a factor behind `Critical Error` being returned. To run a full synchronization check, DM the bot the following command: `~force-sync-cycle`.

If you are curious as to how data is synchronized, entries stored in various tables in the database will point to other entries that it is related to, so that data can be easily accessed and verified. A map of these pointers can be found below.

![image](https://user-images.githubusercontent.com/80059336/211053983-2afca80b-9552-46d7-bffa-d1d5a4efd8c6.png)

The arrow pointing from `treaties` to `countryRoles` is highlighted in red as it is never synced. This is to prevent treaties from breaking after participating roles are deleted.

When a `~force-sync-cycle` is called, the bot will perform three checks. The first check is called **syncAllServers**, which syncs discord itself with the `servers` database, and its pointers to other databases. First, it iterates through each entry in the `servers` table, checking if it is still a member of the given server, and deleting entries for servers that it is no longer a part of. Then, it iterates through each server it is a part of, creating entries in the `servers` table that haven't been created. Next, for each country role and diplomacy channel in the `servers` table, the bot checks if there exists a corresponding role and channel in the discord server: if there does not, the corresponding entry is purged from the `countryRoles` and `diploChannels` database if they exist. The bot will also check that the list of country roles, diplomacy channels, and treaties recorded in the server's entry in the `servers ` database exist in the other three databases, deleting records if necessary. This is the slowest check of the three.

The second check is called **syncClean**. The bot will iterate through entries in the `countryRoles`, `diploChannels`, and `treaties` databases to check if they are recorded in their designated server. If they are not pointed to by the entry of their corresponding server in the `servers` table, or the entry points to a server that doesn't exist, the entry is deleted.

The third check is called **syncRolesChannels**. This last check ensures that all the entries in the `countryRoles`, `diploChannels`, and `treaties` databases point to each other correctly, purging records that are not reciprocated or are directed at invalid entries.

When all three checks finish, the bot will send you a confirmation message.

To perform either of these three checks individually, use the `~force-sync-all-servers`, `~force-clean`, and `force-sync-roles-channels` commands in DMs with the bot. Please note that your discord token must match the one you provide in the `BOT_DEV_ID` field in the `.env` file.