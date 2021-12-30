Prestige inventory configurtion file name format: prestige_<number>.yml  
Number = prestige level  
If the prestige inventory configuration does not exist for a specific prestige level, the one closest to it will be used
## Prestige Inventory example
```yaml
name: "&a&lInventory (%prestige_inventory%-%prestige_inventory_roman%)/%prestige%-%prestige_roman%"
copy and dont touch: true
animation:
  enabled: false
navigation:
  cancel:
    item: ANVIL
    title: "&8&l» &e&lExit &8&l«"
    amount: 1
    lores: [ ]
    show all attributes: false
    glow: false
    slot: 4
    animated: true
    animation: "wave"
    colors:
      - "#48D1CC"
      - "#778899"
      - "#55FF55"
      - "#FF1493"
    commands: [ ]
    commands cooldown:
      RIGHT: 10
      LEFT: 10
      MIDDLE: 10
  back:
    item: PAPER
    title: "&8&l» &e&lBack &8&l«"
    amount: 1
    lores: [ ]
    show all attributes: false
    glow: false
    slot: 2
    animated: true
    animation: "wave"
    colors:
      - "#48D1CC"
      - "#778899"
      - "#55FF55"
      - "#FF1493"
    commands: [ ]
    commands cooldown:
      RIGHT: 10
      LEFT: 10
      MIDDLE: 10
  next:
    item: BOOK
    title: "&8&l» &e&lNext &8&l«"
    amount: 1
    lores: [ ]
    show all attributes: false
    glow: false
    slot: 6
    animated: true
    animation: "wave"
    colors:
      - "#48D1CC"
      - "#778899"
      - "#55FF55"
      - "#FF1493"
    commands: [ ]
    commands cooldown:
      RIGHT: 10
      LEFT: 10
      MIDDLE: 10
custom item:
  navigation:
    '0':
      item: CHAIN
      title: "&8Test navigation item"
      lores:
        - ""
        - ""
      glow: false
      show attributes: false
      amount: 1
      animated: true
      animation: "wave"
      colors:
        - "#F3F8FA"
        - "#A2CCE3"
        - "#68A4C4"
        - "#32627B"
        - "#1E4356"
      commands:
        RIGHT:
          - "broadcast right %player%"
        LEFT:
          - "broadcast left %player%"
        MIDDLE:
          - "broadcast middle %player%"
      commands cooldown:
        RIGHT: 10
        LEFT: 10
        MIDDLE: 10
  gui:
    '1':
      item: EXPERIENCE_BOTTLE
      title: "&c&lPrestige"
      lores:
        - "Multiplier %multiplier%"
        - "Prestige %prestige%"
        - "Next Prestige 1"
        - "Next Multiplier 1.2"
        - "Purchase next prestige level for $200000"
      glow: false
      show attributes: false
      amount: 1
      animated: true
      animation: "wave"
      colors:
        - "#F3F8FA"
        - "#A2CCE3"
        - "#68A4C4"
        - "#32627B"
        - "#1E4356"
      actions:
        TAKE:
          - 200000
        PRESTIGE:
          - 1
          - false
        MULTIPLIER:
          - 1.2
      commands:
        RIGHT:
          - "killstreakmain transaction %player% 200000 prestige 1 0.2 true"
        LEFT: [ ]
        MIDDLE: [ ]
      commands cooldown:
        RIGHT: 10
        LEFT: 0
        MIDDLE: 0
      frames:
        '1':
          item: PAPER
    '5':
      item: DIAMOND
      title: "&c&lSell or Purchase a Diamond"
      lores:
        - "Sell Price $100"
        - "Purchase Price $150"
      glow: false
      show attributes: false
      amount: 1
      animated: true
      animation: "wave"
      colors:
        - "#F3F8FA"
        - "#A2CCE3"
        - "#68A4C4"
        - "#32627B"
        - "#1E4356"
      commands:
        RIGHT:
          - "killstreakmain transaction %player% 100 sell diamond1"
        LEFT:
          - "killstreakmain transaction %player% 150 buy diamond1"
        MIDDLE: [ ]
      commands cooldown:
        RIGHT: 10
        LEFT: 10
        MIDDLE: 0
      frames:
        '1':
          item: PAPER
```

### Actions (Beta)
each item in the prestige inventory can have specific actions, if one action fails the others will not run.  
An example to prestige your player for 200000$ and set his multiplier to 1.2 you can do that:
```yaml
  gui:
    '1':
      item: EXPERIENCE_BOTTLE
      title: "&c&lPrestige"
      lores:
        - "Multiplier %multiplier%"
        - "Prestige %prestige%"
        - "Next Prestige 1"
        - "Next Multiplier 1.2"
        - "Purchase next prestige level for $200000"
      glow: false
      show attributes: false
      amount: 1
      animated: true
      animation: "wave"
      colors:
        - "#F3F8FA"
        - "#A2CCE3"
        - "#68A4C4"
        - "#32627B"
        - "#1E4356"
      actions:
        TAKE:
          - 200000
        PRESTIGE:
          - 1
          - false
        MULTIPLIER:
          - 1.2
      commands:
        RIGHT: [ ]
        LEFT: [ ]
        MIDDLE: [ ]
      commands cooldown:
        RIGHT: 0
        LEFT: 0
        MIDDLE: 0
      frames:
        '1':
          item: PAPER
```

### Transaction command
You can use the transaction command to do almost the same as inventory actions.  
To prestige and add multiplier to a player you check this example:
```yaml
  gui:
    '1':
      item: EXPERIENCE_BOTTLE
      title: "&c&lPrestige"
      lores:
        - "Multiplier %multiplier%"
        - "Prestige %prestige%"
        - "Next Prestige 1"
        - "Next Multiplier 1.2"
        - "Purchase next prestige level for $200000"
      glow: false
      show attributes: false
      amount: 1
      animated: true
      animation: "wave"
      colors:
        - "#F3F8FA"
        - "#A2CCE3"
        - "#68A4C4"
        - "#32627B"
        - "#1E4356"
      actions: [ ]
      commands:
        RIGHT:
          - "killstreakmain transaction %player% 200000 prestige 1 0.2 true"
        LEFT: [ ]
        MIDDLE: [ ]
      commands cooldown:
        RIGHT: 10
        LEFT: 0
        MIDDLE: 0
      frames:
        '1':
          item: PAPER
```
Command: `/hunter transaction <player> <funds> prestige <prestige> <multiplier> <global>`  
`<funds>` Funds to be taken (double, example: 200000.20)  
`<prestige>` Prestige levels to be added (integer, example: 1)  
`multiplier` Multiplier to be added (double, example: 0.2)  
`<global>` Send a global message or not (true/false)  

Command: `/hunter transaction <player> <funds> buy <value>`  
`<funds>` Funds to be taken (double, example: 200000.20)  
`<value>` Item name from items.yml (string, example: test)  

Command: `/hunter transaction <player> <funds> sell <value>`  
`<funds>` Funds to be given (double, example: 200000.20)  
`<value>` Item name from items.yml (string, example: test)  