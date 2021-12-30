# API
The class to use Hunter user methods is UserData

## Disclaimer:
These methods can be changed at any time without notice.

## Usage:

### Initialize UserData

```java
//example
@EventHandler
public void onPlayerJoin(PlayerJoinEvent event) {
    //Initialize the UserData
    UserData data = UserData.getUser(event.getPlayer().getUniqueID());
}
```

### Set

```java
//example
@EventHandler
public void onPlayerJoin(PlayerJoinEvent event) {
    //Initialize the UserData
    UserData data = UserData.getUser(event.getPlayer().getUniqueID());
    
    //Set player kills
    data.setKills(10);
    
    //Set player killstreak
    data.setKillstreak(50);
    
    //Set player bounty
    data.setBounty(304.12);
    
    //Set player presige
    data.setPrestige(10);

    //Set player multiplier
    data.setMultiplier(0.3);

    //Set player level
    data.setLevel(10);
 
    //Set player experience
    data.setExperience(30.3);
}
```

### Get
```java
//example
@EventHandler
public void onPlayerJoin(PlayerJoinEvent event) {
    //Initialize the UserData
    UserData data = UserData.getUser(event.getPlayer().getUniqueID());
    
    //Get player kills
    int kills = data.getKills();
    
    //Get player killstreak
    int killstreak = data.getKillstreak();
    
    //Get player bounty
    double bounty = data.getBounty();
    
    //Get player prestige level
    int prestige = data.getPrestige();

    //Get player multiplier
    double multiplier = data.getMultiplier();
   
    //Get player level
    int level = data.getLevel();
   
    //Get player experience
    double experience = data.getExperience();
}

```

### Player database
```java
//example
@EventHandler
public void onPlayerJoin(PlayerJoinEvent event) {
    //Initialize the UserData
    UserData data = UserData.getUser(event.getPlayer().getUniqueID());
    
    //Setup user. this method is called by default everytime the user joins
    data.setupUser();
    
    //Reset user
    data.reset();
    
    //Check if player exists (return boolean)
    if(data.playerExists()) {
    }

    //Check if player have a bounty
    if(data.haveBounty()) {
    }
}
```


