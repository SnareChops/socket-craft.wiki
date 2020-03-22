Guilds are a feature designed to allow users to share connections and queries with other users in the same "Guild".

## Creating a Guild

To create a Guild a user will use the "Create Guild" button on the guild tab. This requires a unique name for the guild. This name will be used as the Primary Key for the guild. Validation should occur on blur of the name input to verify name is not already reserved. Guild names may be freed when a guild that is using the name is deleted.

During creation a user will have the option to set the Guild to "public" meaning that it is searchable by other users using the "Guild Search" feature.
> Note: Guild search is not available in MVP

## Guild Owner
Creating a guild will set that user as a member, leader, and owner of the guild. Only the guild owner may perform certain actions such as renaming and deleting the Guild.
> Renaming and deleting may not be available for MVP.

## Guild Membership
Users can be invited to a guild by username, and once invited a "Join" button will appear in their "Guild" tab. Users may also choose to "Ignore" the guild invite, removing the invited status from their account. Users may also be in more than one guild at a time, and be owner of multiple guilds.

## Guild settings

Once a Guild has been created Guild leaders may set a motto and crest for the Guild.
> Note: Uploading of guild Crests is not available in MVP, only externally hosted URLs to images.

Publicity settings of the guild and member invites / leader management may be configured in this section as well.

Guild Stash settings may also be configured here. The stash may be set to allow anyone to add items to the stash, or only leaders may add but any member can access and use the items in the stash.
> Stash item deletion is limited to leaders only

## Guild data
Guilds are stored in the table `guilds` with primary key of `name`
#### guilds
| name | motto | crest | public | owner |
|------|-------|-------|--------|-------|
| varchar(255) | varchar(255) | varchar(255) | bool (tinyint) | varchar(255) FK to `users` |

Guild members are stored in the `guild_members` join table
#### guild_members
| guild | user | leader | invited |
|-------|------|--------|---------|
| varchar(255) FK to `guilds` | varchar(255) FK to `users` | bool (tinyint) | bool (tinyint) |

## Guild Stash
After choosing a Guild to view in the "Guild" tab, they will be presented with multiple "stash tabs".

#### guild_stash_tabs
| key | guild | name | ordering | 
|-----|-------|------|----------|
| varchar(20) PK | varchar(255) FK to `guilds` | varchar(255) | int |
> Ordering is "weight based" meaning that larger numbers will make the tab "heavier" and will be further to the right

#### guild_stash_items
Polymorphic join table allowing any item to be stored in the stash, tracks x and y position in the grid.

| key | tab | x | y | type | item_key |
|-----|-----|---|---|------|----------|
| varchar(20) PK| varchar(20) FK `guild_stash_tabs` | tinyint | tinyint | ENUM('connection','query') | varchar(20) FK to item |
