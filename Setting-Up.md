Here's a brief run-down on how to set up DiplomacyBot.

## Suggested Set-Up upon inviting the bot

Here are a few things you'd do after inviting the bot.

### (1) Server Setup and Set Country Roles

The bot can only make diplomacy channels for roles labeled as "countries". This is to ease the stress on the information stored in the database. If you have already made roles meant for countries, one of the first things you should do is use the `~set-country-roles` command on all of the roles that will need diplomacy channels sometime in the future. Note that this command can take multiple roles at once.

If you are still setting up roles in the server, the `~make-country-role` can help you make roles while simultaneously labeling them as "country roles", thus allowing you to use the `~make-diplo` command on them in the future.

You can also use the `~make-channel` command to help quickly set up private/public channels for your server's use. **Note that channels made using `~make-channel` are not "diplomatic" channels: you will not be able to use treaty commands in them!**

### (2) Set a Treaty Output Channel

Upon joining a server, the bot will set the default treaty output channel to the topmost channel that it can access. Every time a treaty is published, it will be posted in the treaty output channel. To set the treaty output channel to a desired channel, use the `~set-treaty-channel` command.

### (3) Set the Diplomacy and Archive Categories

By default, the bot will create diplomacy channels with no parent category and will archive channels by removing their parent category. To have the bot create diplomacy channels under a designated category, use the `~set-diplo-category` command. To have the bot archive channels under a designated category, use the `~set-archive-category` command.

## Diplomacy Channels

If representatives from two roles agree to open a diplomacy channel, a user with the `ManageChannels` and `ManageRoles` permissions can use the `~make-diplo` command to create a diplomacy channel for them. For example, if we wanted to make a diplomacy channel for `@France` and `@Britain` called the `Entente Cordiale`, we could run the command `~make-diplo Entente Cordiale @France @Britain`. The resulting diplomacy channel would be a private channel called `#entente-cordiale`, to which both the roles `@France` and `@Britain` have access.

To close a diplomacy channel, the channel can either be deleted or archived. To archive the channel a user with the `ManageChannels` permission can use the `~archive-channel` command to archive the diplomacy channel. Using the previous example, we could use `~archive-channel #entente-cordiale` to deny previous participants access to the channel and move it to the designated archive category.

## Treaties

Participants of a diplomacy channel may wish to negotiate a more formal agreement in the form of a treaty. To begin negotiations for a treaty, any member of the diplomacy channel can use the `~make-treaty` command to create a treaty within the channel. Anyone without access to the channel will not be able to see this treaty until it is published.

Treaties are implemented with the following mandatory components. A treaty cannot be published until it has all of the attributes below.

* Title (up to 240 characters).
* Date Signed
* Clauses (up to 50 clauses of up to 900 characters each).
* Signatories (up to 20 signatories)

You can change the title of the treaty using `~set-title`, the date using `~set-date`, and clauses using `~add-clause`, `~delete-clause`, `~set-clause` and/or `~insert-clause`. When a participant is satisfied with the content of a treaty, they can sign it on behalf of the country roles they possess using the `~sign-treaty` command. Doing so will add all of the country roles they possess that are also participants of the diplomacy channel to the **Signatories** section. Likewise, if a participant suddenly wants to withdraw their consent to a treaty, they can use the `~unsign-treaty` command to remove all of the country roles they possess from the **Signatories** section. While being drafted, the treaty can be viewed at any time using the `~view-treaty` command.

Once a treaty is ready to be published, a user with **Administrator** permissions may use the `~post-treaty` command to publish the treaty. **The treaty can no longer be edited beyond this point, save for being voided.** After a treaty is published, a new treaty can be negotiated in the diplomacy channel.

If at any time, a member of the diplomacy channel wishes to scrap the current treaty, they can use the `~cancel-treaty` command to forcibly delete the treaty that is currently undergoing negotiations. This is to allow users to abruptly break off diplomatic negotiations.
