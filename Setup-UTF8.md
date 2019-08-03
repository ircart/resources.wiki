UTF-8 character encoding must be setup by your operating system & IRC client in order to properly display the characters used in some art.

# Operating System
Execute the following commands:
```
echo "LANG=en_US.UTF-8" > /etc/locale.conf
echo "en_US.UTF-8 UTF-8" > /etc/locale.gen
locale-gen
```

Place the following lines in your ~/.bashrc file:
```
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
```

Now just run `source ~/.bashrc` to make the changes take affect.

If you are using [GNU screen](https://www.gnu.org/software/screen/), make sure that `defutf8 on` is in your ~/.screenrc file.

# Client
## IRSSI
```
/set term_charset utf-8
/set recode_autodetect_utf8 ON
/set recode_fallback ISO-8859-15
/set recode_out_default_charset ISO-8859-15
/set recode_transliterate ON
/set recode ON
```

## HexChat/xChat
##### UTF-8
Edit your network and change "Character set" to "UTF-8 (Unicode)" for all of your networks.

##### Font
Navigate to Settings->Preferences->Interface->Text box and set the font to monospace normal size 9.

##### Colors
Locate your colors.conf file in either the AppData (Windows) or ~/.xchat2 (Linux) directory and replace the first 16 lines with the follow:
```
color_0 = ffff ffff ffff
color_1 = 0000 0000 0000
color_2 = 0000 0000 7f7f
color_3 = 0000 9393 0000
color_4 = ffff 0000 0000
color_5 = 7f7f 0000 0000
color_6 = 9c9c 0000 9c9c
color_7 = fcfc 7f7f 0000
color_8 = ffff ffff 0000
color_9 = 0101 fcfc 0000
color_10 = 0000 9393 9393
color_11 = 0101 ffff ffff
color_12 = 0000 0000 fcfc
color_13 = ffff 0000 ffff
color_14 = 7f7f 7f7f 7f7f
color_15 = d2d2 d2d2 d2d2
```

## WeeChat
UTF-8 is enabled by default on Weechat.