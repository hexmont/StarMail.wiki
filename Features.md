- [Dynmap](#map)

- [Mail Items](#mail)
  - [Letters](#letters)
  - [Packages](#packages)
  - [Tracking & Expirations](#tracking)

- [Mailbox](#mailbox)
  - [Behavior](#behavior)
  - [Notifications](#notifications)
  - [Globalbox](#globalbox)
  - [Email](#email)

- [Postbox](#postbox)

- [Warehouse](#warehouse)

- [Blacklist](#blacklist)

# <a name="map">Dynmap</a>

Star Mail is compatible with Dynamp. Dynmap is a web based map for Minecraft servers. You can download it [here](https://www.spigotmc.org/resources/dynmap.274/). Dynmap behaviour can be edited in the integrations.yml file.

To learn more about configuring your Dynmap, go to the configuration page [here](https://gitlab.com/swordo/starmail/wikis/setup/configuration#integrations).

![dyn](https://github.com/user-attachments/assets/09a8010e-1feb-4b59-bade-3ad85c25f19d)
![dynmap-2-opt](https://github.com/user-attachments/assets/1204d3a6-6a85-44c6-9369-9a2f2d2c96f5)

# <a name="mail">Mail Items</a>

By default, players can send three types of mail: letters, written books, and packages. However, players with the mail.custom permission can send any item as mail.

**<a name="letters">Letters</a>**

Letters will only be enabled in setups using Minecraft 1.14 and up. Letters are similar to books, but can be crafted for cheaper. Unlike books, letter can not be placed in lecterns or used in other crafting recipes, such as those for copying written books.

Letters use the new custom model data to work with the Star Mail resource pack downloadable [here](https://gitlab.com/swordo/starmail/-/wikis/misc/Resource-Pack).

**<a name="packages">Packages</a>**

Packages are used to send groups of items in the mail. Packages come in three types: crates, chests, and gifts. Right click with an empty package to open up a menu. Place the items you want to send in the menu, then click on the seal button. Once the package is sealed, the items will be tracked using the tracking number on the item.

Right click on a sealed package to open a menu. Click on any string to cut it and open the package. Once opened, all the items can be collected by clicking on the fishing pole, or by closing the menu. Once the package is empty, it will be consumed in a poof of smoke.

![seal-opt](https://github.com/user-attachments/assets/19a82ee0-f99f-4e95-a754-ade249697bbb)

Packages can also be used to decorate. Right click on an empty package while sneaking to place it! Sealed packages can not be placed.

### <a name="tracking">Tracking & Expirations</a>

Information about both packages and sent mail are tracked and stored while the server is offline. To prevent large amounts of data from building up, a tracking expiration is used. This prevents inactive mail from taking up lots of space. By default, mail and packages are tracked for 30 days. The number of days until expiration is configurable in the config.yml file.

![pack-opt](https://github.com/user-attachments/assets/45f52f16-8e5f-4151-a521-992f65d4e42a)

# <a name="mailbox">Mailbox</a>

### <a name="behavior">Behavior</a>

To register a mailboxes, players simply need to place a mailbox block. By default, each player can register one mailbox. Clicking on your mailbox will open a menu for viewing and collecting received mail. 

![mailbox-self-555](https://github.com/user-attachments/assets/8eeb3679-158f-4102-8400-d5496d83d467)

Clicking on another player's mailbox will open a menu. Insert a valid mail item and click the arrow to send mail. 

![mailbox-other-555](https://github.com/user-attachments/assets/b6952dc7-b2f3-4611-8443-87ad37493697)

The menu will not open if the instant send option has been enabled in the config. Instead, clicking on another player's mailbox will instantly send valid mail items. Clicking on another player's mailbox without an item will display the owner of the mailbox.

### <a name="notifications">Notifications</a>

Mailboxes will will send the owning player notifications when mail is received and shortly after joining. Players can disable these notifications in the mailbox menu.

### <a name="globalbox">Globalbox</a>

The globalbox is a globally usable mailbox. Interacting with a globalbox will open the mail collection menu.

### <a name="email">Email</a>

Star Mail makes it possible to access and send mail from anywhere. Players with sufficient permission can send mail using the /sento [player] command. The /mail command will open a virtual mailbox to access sent mail.

# <a name="postbox">Postbox</a>

The postbox is a block that allows players to send mail to any other player. The post box comes in 5 varieties: BLUE, GREEN, RED, SPACE, and DEFAULT.

![postboxes](https://github.com/user-attachments/assets/25f94663-57bf-4cdb-a3e1-8361f09d14b5)

Interacting with the block will open a menu. The menu has three pages. The first page is titled "Insert Mail". On this page, the user must place valid mail items in the empty slots. After doing so, the user can move on to the next page.

![postbox-1](https://github.com/user-attachments/assets/c83efdd6-27ce-4042-b83f-2c2b4e8a0536)

The second page is titled "To: ". On this page, the user must use the keyboard to type out the target player's username. The closest online player's name will be suggested. Once the target user is typed or suggested, the user can move on to the final page.

![postbox-2](https://github.com/user-attachments/assets/2224de52-0f57-4f01-8cae-2f0671f71802)

The final page is titled "Send Mail". On this page, the user must click on one of the arrows to send the mail. After doing so, a short animation will play and the user will be taken back to the first page.

![postbox-3](https://github.com/user-attachments/assets/b85d44b8-77d1-45a6-a412-dc28ad2a7ec4)

# <a name="warehouse">Warehouse</a>

The warehouse stores mail entries that can be sent to players using the /warehouse send command. Storing a package in the warehouse will prevent the tracking number from expiring as long as the package remains in the warehouse. Admins can edit a warehouse entry by using the /warehouse edit command. The command will open a menu.

![warehouse](https://github.com/user-attachments/assets/516f058a-e574-4b9d-9c4e-8987d2be6e1a)

**Item Page:**

The Item page allows the user to change the item stored in the warehouse.

**Contents Page:**

The Contents page will only appear if the entry item is a sealed package. Updating the package's content will change the contents for all existing packages with the same tracking number. It will also update the content lore on any package being sent from the warehouse. Existing packages will not have their lore updated.

**Style Page:**

The Style page will only appear if the entry item is a sealed package or written letter. Selecting a different style will update the name of sealed packages without a custom name.

**From Page:**

The From page is used to change the name that appears after the "From: " text in the recipient's mailbox. Any item with a custom name can be used to update the text.

# <a name="blacklist">Blacklist</a>

From version 2.1.0, StarMail introduces the Blacklist feature!

With this system, you'll be able to ban specific items from being sent via email. The blacklist is configured in the file located at StarMail/plugins/blacklist.yml. Inside this file, you'll find a list of attributes identify a specified banned item.

For each line in the blacklist, it will be possible to ban up to 3 attributes: name, type or description. it is possible to select them using the pipe character. Here are some examples:

`/blacklist add type|name`

`/blacklist add type`

`/blacklist add name|description`

`...`


Specifically, any item that will have the match with all the listed attributes will be banned.

**Example 1:**
If I were to ban the NAME attribute of the item named “Axe,” then all items named “Axe” will be banned.

**Example 2:**
If I were to ban the TYPE attribute of the item having type “DIAMOND_AXE”, then all items having type “DIAMOND_AXE” will be banned.

The same reasoning applies if more attributes were specified.

Translated with DeepL.com (free version)