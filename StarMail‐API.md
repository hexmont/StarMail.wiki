1. <a href="#quick-start">Quick start</a>
2. <a href="#usage">Common Usage</a>

## <a NAME="quick-start">Quick start</a>

1. <a href="#download">Downloading the API</a>
2. <a href="#instance">Getting an instance of the API</a>

### <a NAME="download">Downloading the API</a>

The Star Mail plugin jar contains the API. If you do not already have the jar, you can download the latest version [here](https://www.spigotmc.org/resources/starmail-reloaded.119106/).

### <a NAME="instance">Getting an instance of the API</a>

First check if the plugin is loaded using the following code: 

```
Plugin plugin = Bukkit.getServer().getPluginManager().getPlugin("StarMail");
if(plugin != null && plugin.isEnabled()){
    ...
}
```

After making sure Star Mail is loaded, you can access the API using:

`StarMailAPI starMailAPI = StarMail.getStarMailAPI();`

## <a NAME="usage">Common Usage</a>

1. <a href="#send">Sending Mail</a>

### <a name="send">Sending Mail</a>

To send mail to a player use:

```
ItemStack diamonds = new ItemStack(Material.DIAMOND, 64);
Mail mail = new Mail(diamonds, "your secret admirer");
starMailAPI.sendMail(player.getUniqueId(), mail);
```