# Plugin System added!

Within this Update, we've added a Plugin System.

But how does it work and what can I do with it?

## How does it work?
For the Plugin System you simply need to change and search the variable "plugins" inside the `user/validation/app3.ini`

```ini
plugins = "true"
```
by default it is
```ini
plugins = "false"
```

Now the Plugins are enabled.
Plugins are automatically loaded, since the `check.php` file is the trigger for it.
```php
<?php
[...]
$plugin_file = parse_ini_file("user/validation/app3.ini");
[...]
if($plugin_file["plugins"] == "true") {
    include_once "plugin_introduction.php";
    load_plugins();
};
```
But what does what?
| Line of Code                                                 | What it does                               |
|--------------------------------------------------------------|--------------------------------------------|
| $plugin\_file = parse\_ini\_file\("user/validation/app3\.ini") | It loads the INI file                    |
| if\($plugin\_file\["plugins"\] == "true"\)                   | Checks, that "plugins" is set to "true"    |
| include\_once "plugin\_introduction\.php"                    | Loads the "plugin\_introduction\.php" file |
| load\_plugins\(\);                                           | The function loads all plugins             | 

So you've may noticed the "plugin_introduction.php" file.
This file is important, because it also checks again.
```php
<?php


$ini = parse_ini_file("user/validation/app3.ini");  # Loads INI file                                   

if($ini["plugins"] == "true") {       # Checks again, that the variable is set to "true"                                                  
    if(file_exists("plugins/") == true) {       # Checks that "plugins" folder exists                                        
        if(file_exists("plugins/plugins.php") == true) {     # Checks that the "plugins/plugins.php" file exists                           
            include "plugins/plugins.php";      # Loads the "plugins/plugins.php" file                                       

            function load_plugins() {    # Creates a function to load the plugins                                              
                global $plugin;
                foreach($plugin as $na) {
                    include_once $na;
                };
                
            };
            
        } else {
            echo "Missing plugins.php file!\n";
        }
    } else {
        echo "There's no Plugin Folder!\n";
    }
} else {
    echo "Plugins are disabled.";
}
?>
```

All in all, it is not much code for the Plugin System itself, as it just checks if there are the folders and files and correct set variables.


***


But now you also spot another file: The "plugins.php" file, inside the "plugins" folder.

This file only stores all plugins you have in an array.
```php
$dir = dirname(__FILE__) . "/";

$plugin = [
   "testmod" => "$dir" . "testmod/index.php"
];

?>
```
It also contains an instruction on how to enable Plugins.

The also added "testmod" only gives you an introduction on how to create a simple Plugin that only outputs their own name.