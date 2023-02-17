# Add a so-called dictionary (a collection of common words in a language)

The easiest way to get the dictionary is to use aspell.
First, install aspell itself and the language you want.

For example on Ubuntu:
```sh
# English dictionary
sudo apt install aspell aspell-en
```

Next, run following command to get a dictionary file for this plugin (plain text).

```sh
aspell -d <lang> dump master | aspell -l <lang> expand > my.dict
```

If you want to switch between multiple languages, I recommend using `switcher` and `spelllang`.

```lua
dict.switcher({
  spelllang = {
    en = "/path/to/english.dict",
    de = "/path/to/germany.dict"
  },
})
```

To switch between dictionaries, what you need is to set `spelllang`.

```vim
:set spelllang=de
```

# Editing files that have fixed keywords (some kind of configuration file, etc.)

For example, dein.vim (Shougo's ware) can be written plugin configuration for each in the toml file, and the keywords are fixed.
Therefore, it would be convenient to prepare the following dictionary file and use it in `dein.toml`.

```
hook_add
hook_source
... etc.
```

```lua
require("cmp_dictionary").switcher({
  filepath = {
    ["dein.*%.toml"] = "/path/to/dein.dict"
  },
})
```