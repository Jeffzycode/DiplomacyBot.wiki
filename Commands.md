If you've found an error in one of the commands, please open an Issue.

If you've encountered a `Critical Error`, please send me a message on discord.

The bot's prefix is `~`, and a space must separate each argument. Note that the `\n` character will automatically be filtered out from all of the arguments.

For a general guide on how to use the bot, go to the **Setting Up** page in the right directory.

## General

**`~delete-roles @ROLE1 @ROLE2 ...`**

**Permissions Required:** `ManageRoles`

Deletes the provided roles.

**`~delete-channels #CHANNEL1 #CHANNEL2 ...`**

**Permissions Required:** `ManageChannels`

Deletes the provided channels.

**`~ping`**

**Permissions Required:** `None`

Pings the bot. Useful for finding when the bot is offline.

**`~role-info @ROLE`**

**Permissions Required:** `None`

Displays some basic info about the given role, such as if it is a country role or not.

**`~channel-info #CHANNEL`**

**Permissions Required:** `None`

Displays some basic info about the given channel, such as if it is a diplomatic channel or not.

**`~server-info`**

**Permissions Required:** `None`

Displays some stats about the server in general.

## Server Setup

**`~make-country-role <ROLE_NAME> <#RRGGBB:OPTIONAL>`**

**Permissions Required:** `ManageRoles`

Creates a role of the desired color (if supplied) and sets it as a country role. The color must be a hex color code in the form `#RRGGBB`. If no color is provided, a random color is used.

**`~make-channel <CHANNEL_NAME> @ROLE1:OPTIONAL @ROLE2:OPTIONAL ...`**

**Permissions Required:** `ManageRoles, ManageChannels`

Creates a channel with the supplied name. If roles are provided, the channel is restricted to the supplied roles. Otherwise, the channel is public.

**`~set-role-color @ROLE <##RRGGBB>`**

**Permissions Required:** `ManageRoles`

Sets the mentioned role's color to the color corresponding to the supplied hex color code. The hex color code must be in the form `#RRGGBB`.

**`~set-parent #CHANNEL <CATEGORY_ID>` OR `~set-parent #CHANNEL #CHILD`**

**Permissions Required:** `ManageChannels`

Changes the channel's parent category to the category whose ID was supplied, or the parent of the supplied channel. To get the ID of a category, use Discord Developer Mode, right-click the desired category and click `Copy ID`.

**`~set-country-roles @ROLE1 @ROLE2 ...`**

**Permissions Required:** `ManageRoles`

Sets each of the mentioned roles as Country roles. This needs to be done before the roles can be added to a diplomacy channel.

**`~unset-country-roles @ROLE1 @ROLE2 ...`**

**Permissions Required:** `ManageRoles`

Sets each of the mentioned roles as non-Country roles. Note that this will not remove the roles' permissions in existing diplomacy channels.

**`~set-treaty-channel #CHANNEL`**

**Permissions Required:** `ManageChannels`

Sets the channel where the bot will post treaties to the supplied channel.

**`~set-diplo-category #CHILD` or `~set-diplo-category <CATEGORY_ID>`**

**Permissions Required:** `ManageChannels`

All future diplomacy channels will be created under the same category as the provided Child channel, or all future diplomacy channels will be created under the category with the given ID. To get the ID of a category, use Discord Developer Mode, right-click the desired category and click `Copy ID`.

**`~set-archive-category #CHILD` or `~set-archive-category <CATEGORY_ID>`**

**Permissions Required:** `ManageChannels`

Diplomacy channels archived using `~archive-channel` will be sent to the same category as the provided Child channel, or the category with the given ID. To get the ID of a category, use Discord Developer Mode, right-click the desired category and click `Copy ID`.

## Diplomacy

**`~make-diplo <CHANNEL_NAME> @ROLE1 @ROLE2 ...`**

**Permissions Required:** `ManageRoles, ManageChannels`

Creates a diplomacy channel with the given name (without the `<>`) with the given roles. All provided roles must be countries (see `~set-country-roles`), and the channel name may include spaces but may not exceed 100 characters.

**`~force-add @ROLE #CHANNEL`**

**Permissions Required:** `ManageChannels, ManageRoles`

Adds the provided role to the provided diplomacy channel. The provided role must be a country role, and the provided channel must be a channel created using the `~make-diplo` command.

**`~force-remove @ROLE #CHANNEL`**

**Permissions Required:** `ManageChannels, ManageRoles`

Removes the provided role from the provided diplomacy channel. The provided role must be a country role, and the provided channel must be a channel created using the `~make-diplo` command. The provided role will also be denied access from the diplomacy channel.

**`archive-channel #CHANNEL`**

**Permissions Required:** `ManageChannels`

Archives a diplomacy channel. The channel will be set to private, and the channel will be moved to the designated archive category if it exists.

## Treaties

**`~make-treaty <TITLE:OPTIONAL>`**

**Permissions Required:** `None`

Must be sent in a diplomacy channel. Creates a new treaty in the diplomacy channel where this command was sent from. The title can include spaces, but cannot surpass 240 characters.

**`~set-title <TITLE>`**

**Permissions Required:** `None`

Must be sent in a diplomacy channel. Sets the title of the treaty currently in the diplomacy channel. The title can include spaces, but cannot surpass 240 characters.

**`~set-date <DATE:YYYY-MM-DD>`**

**Permissions Required:** `None`

Must be sent in a diplomacy channel. Sets the date of the treaty in the diplomacy channel. The date must be in the form `YYYY-MM-DD`. For example, to set the treaty's date to `July 20th, 1940`, one would use the command `~set-date 1940-07-20`.

**`~cancel-treaty`**

**Permissions Required:** `None`

Must be sent in a diplomacy channel. Deletes the treaty in the diplomacy channel.

**`~add-clause <CLAUSE>`**

**Permissions Required:** `None`

Must be sent in a diplomacy channel. Adds the provided clause to the end of clauses in the treaty tied to the diplomacy channel. The clause may include spaces, but may not be above 900 characters. Furthermore, the total number of clauses in a treaty may not surpass 50.

**`~delete-clause <NUMBER>`**

**Permissions Required:** `None`

Must be sent in a diplomacy channel. Deletes the `k`-th clause, where `k` is the number provided, with subsequent clauses being shifted up. Clauses are 1-indexed.

**`~set-clause <NUMBER> <CLAUSE>`**

**Permissions Required:** `None`

Must be sent in a diplomacy channel. Sets the `k`-th clause to the provided clause, where `k` is the number provided. The clause may include spaces, but may not be above 900 characters. Clauses are 1-indexed.

**`~insert-clause <NUMBER> <CLAUSE>`**

**Permissions Required:** `None`

Must be sent in a diplomacy channel. Inserts a clause into the `k`-th position in the treaty, where `k` is the number provided. Clauses are 1-indexed. The clause may include spaces, but may not be above 900 characters. Furthermore, the total number of clauses in a treaty may not surpass 50.

**`~add-signatory @ROLE`**

**Permissions Required:** `Administrator`

Must be sent in a diplomacy channel. Forcibly adds a participant of the diplomacy channel as a signatory of the treaty tied to the diplomacy channel. 

**`~remove-signatory @ROLE`**

**Permissions Required:** `Administrator`

Must be sent in a diplomacy channel. Forcibly removes a signatory from the treaty tied to the diplomacy channel.

**`~sign-treaty`**

**Permissions Required:** `None`

Must be sent in a diplomacy channel. Signs the treaty tied to the diplomacy channel on behalf of all of the roles possessed by the user.

**`~unsign-treaty`**

**Permissions Required:** `None`

Must be sent in a diplomacy channel. Removes signatories from the treaty tied to the diplomacy channel on behalf of all of the roles possessed by the user.

**`~view-treaty <ID:OPTIONAL>`**

**Permissions Required:** `None`

If an ID is provided, displays the treaty with the given ID. Otherwise, attempts to display the treaty tied to the diplomacy channel in which the command was sent.

**`~post-treaty`**

**Permissions Required:** `Administrator`

Must be sent in a diplomacy channel. Publishes the treaty tied to the diplomacy channel. If a treaty output channel exists, the treaty will be displayed there. The treaty will subsequently be given an ID to allow for future access and will be deleted from the diplomacy channel.

**`~void-treaty <ID>`**

**Permissions Required:** `Administrator`

Voids the treaty with the given ID. Sends a confirmation message in the treaty output channel if it exists.

**`~get-treaties @ROLE1:OPTIONAL @ROLE2:OPTIONAL ...`**

**Permissions Required:** `Administrator`

Displays a list of published treaties signed by all of the provided roles. If no roles are provided, then displays a list of all of the published treaties from the server.

