Quick Start
===========
This is a quick guide designed to get you acquainted with the MoonDrop Bot Framework.

### Contents ###
1. [Installation](#installation)
2. [Events](#events)
3. [main.lua](#main)

## Installation ##
To install the framework, clone it anywhere on your machine. This your new project directory.
```
git clone https://github.com/Apprehentice/MoonDrop.git
```

MoonDrop depends on the [middleclass](https://github.com/kikito/middleclass/) class library and [LuaSocket](https://github.com/diegonehab/luasocket/). You can download either of these from their respective repositories or through luarocks
```
luarocks install middleclass
luarocks install luasocket
```

Once downloaded, place middleclass and LuaSocket at the root of your project directory. MoonDrop will load them from here.

Middleclass is packaged with MoonDrop as it is a pure Lua library, however LuaSocket is OS dependent and should be built for your system.