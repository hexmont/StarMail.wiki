# <a name="commands">Commands</a>
- <a href="#box">/box</a>
- <a href="#boxes">/boxes</a>
- <a href="#breakboxes">/breakboxes</a>
- <a href="#globalbox">/globalbox</a>
- <a href="#letter">/letter</a>
- <a href="#mail">/mail</a>
- <a href="#pack">/pack</a>
- <a href="#postbox">/postbox</a>
- <a href="#sendto">/sendto</a>
- <a href="#starmail">/starmail</a>
- <a href="#warehouse">/warehouse</a>
- <a href="#blacklist">/blacklist</a>

> This list breaks each command down by word. <br><br> The [ ] brackets are used to show variables, or what you need to fill in. <br> The {bleh/blah/bluh} is used to show that the input can be multiple words.

### <a name="box">/box</a>
- /box 
  - [type] - get mailbox
    - [player] - give player a mailbox
      - [amount] - give player multiple mailboxes
  - list - list all mailbox types

### <a name="boxes">/boxes</a>
- /boxes - list all mailbox locations

### <a name="breakboxes">/breakboxes</a>
- /breakboxes - break all mailboxes

### <a name="globalbox">/globalbox</a>
- /globalbox 
  - [type] - get globalbox
    - [player] - give player a globalbox
      - [amount] - give player multiple globalboxes
  - list - list all globalbox types

### <a name="letter">/letter</a>
- /letter 
  - [type] - get letter
    - [player] - give player a letter
      - [amount] - give player multiple letters
  - list - list all letter types

### <a name="mail">/mail</a>
- /mail - open a virtual mailbox

### <a name="pack">/pack</a>
- /pack 
  -[type] - get package
    - [player] - give player a package
      - [amount] - give player multiple packages
  - list - list all package types

### <a name="postbox">/postbox</a>
- /postbox 
  - [type] - get postbox
    - [player] - give player a postbox
      - [amount] - give player multiple postboxes
  - list - list all postbox types

### <a name="starmail">/starmail</a>
- /starmail - display Star Mail commands

### <a name="warehouse">/warehouse</a>
- /warehouse
  - help - show warehouse help
  - send [player] [type] - send mail to player
  - save - save hand item to warehouse
    - [name] - save hand item to warehouse
  - rename [old] [new] - rename warehouse entry
  - edit [type] - edit warehouse entry
  - delete [type] - delete warehouse entry
  - list - list all warehouse entries

### <a name="blacklist">/blacklist</a>
- /blacklist
  - help - show blacklist help
  - add - add the held item to the blacklist
  - list - show the codes in the blacklist
  - remove - remove the held item to the blacklist
  - reload - reload the in-game configuration lists, to match the file one

# <a name="permissions">Permissions</a>
- <a href="#general">General Nodes</a>
- <a href="#block">Block Nodes</a>
- <a href="#craft">Crafting Nodes</a>
- <a href="#email">Email Nodes</a>
- <a href="#blacklistperm">Blacklist Nodes</a>

### <a name="general">General Nodes</a>
- **mail.\*** : grants all Star Mail permissions
- **mail.custom** : allows any item to be sent as mail
- **mail.loot** : grants access to summon commands
- **mail.boxes.[amount]** : allows player to register up to [amount] mailboxes
- **mail.warehouse** : grants access to warehouse commands
- **mail.cooldown.[seconds]** : grants a shorter mail send cooldown.

### <a name="block">Block Nodes</a>
- **mail.block.\*** : allows use of all blocks
- **mail.block.mailbox** : allows use of the mailbox block
- **mail.block.globalbox** : allows use of all global mailbox block
- **mail.block.postbox.\*** : allows use of postbox block

### <a name="craft">Crafting Nodes</a>
- **mail.craft.\*** : grants access to all crafting recipes
- **mail.craft.letter** : allows letter crafting
- **mail.craft.box** : allows mailbox crafting
- **mail.craft.package.\*** : grants access to crafting all packages
- **mail.craft.package.crate** : allows crate crafting
- **mail.craft.package.chest** : allows chest crafting
- **mail.craft.package.gift** : allows gift crafting

### <a name="email">Email Nodes</a>
- **mail.email.\*** : grants all email permissions
- **mail.email.send** : grants access to /sendto
- **mail.email.box** : grants access to /mailbox

### <a name="blacklistperm">Blacklist Nodes</a>
- **mail.blacklist** : grants all blacklist management permissions

# <a name="crafting">Crafting</a>

- [Letter and Quill](#letter-and-quill)
- [Dyed Letter](#dyed-letter)
- [Mailbox](#mailbox)
- [Dyed Mailbox](#dyed-mailbox)
- [Crate](#crate)
- [Chest](#chest)
- [Gift](#gift)
- [Dyed Gift](#dyed-gift)

> Any color wool can be used interchangeably in the following recipes.

### <a name="letter-and-quill">Letter and Quill</a><sup><a href="#" target="_top">[top]</a><sup>

![letter-and-quill](https://github.com/user-attachments/assets/e56291bf-8173-4cbf-b136-1b4341b612ac)

### <a name="dyed-letter">Dyed Letter</a><sup><a href="#" target="_top">[top]</a><sup>

![letters](https://github.com/user-attachments/assets/201e751d-f4ce-44ae-b997-36c9d655e4ae)

### <a name="mailbox">Mailbox</a><sup><a href="#" target="_top">[top]</a><sup>

![box](https://github.com/user-attachments/assets/91e8b0eb-34dc-40ce-8335-03d823ebcb62)

### <a name="dyed-mailbox">Dyed Mailbox</a><sup><a href="#" target="_top">[top]</a><sup>

![boxes](https://github.com/user-attachments/assets/3da5d212-f70b-4131-b7c8-5ffb29cf59de)

### <a name="crate">Crate</a><sup><a href="#" target="_top">[top]</a><sup>

![crates](https://github.com/user-attachments/assets/e696bc74-c6c0-41b5-996c-f65ecedaf708)

### <a name="chest">Chest</a><sup><a href="#" target="_top">[top]</a><sup>

![chests](https://github.com/user-attachments/assets/855d4f8b-4e8a-4cde-8b59-4c308ecbc81d)

### <a name="gift">Gift</a><sup><a href="#" target="_top">[top]</a><sup>

![gift](https://github.com/user-attachments/assets/26959371-a9a1-4aeb-b03f-5ef43db49199)

### <a name="dyed-gift">Dyed Gift</a><sup><a href="#" target="_top">[top]</a><sup>

![gifts](https://github.com/user-attachments/assets/7e27a0a0-5ede-4c93-8025-e0c2a367df94)