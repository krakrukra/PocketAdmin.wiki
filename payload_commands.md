The commands used in payload files are mostly the same as in existing [ducky script](https://github.com/hak5darren/USB-Rubber-Ducky/wiki/Duckyscript),
originally made for the USB rubber ducky. All commands must be placed at the start  
of the line and end with a newline character. Any symbol in a payload script that  
is not ASCII-printable causes the rest of the line to be ignored.  
Pre-configuration commands, which are "HID\_ONLY\_MODE", "VID ", "PID ",  
"USE_FINGERPRINTER", "USE_LAYOUT " are documented in a separate [wiki page](https://github.com/krakrukra/PocketAdmin/wiki/preconfig_commands),  
and placed in a separate file.  

Here are the differences/extentions to ducky script:  

1. "DELAY " command first waits extra time until host had sent at least 1 read  
command to MSD interface (in MSD+HID configuration) and received at least  
1 report from HID interface (all configurations), and only then waits for  
a specified number of milliseconds. This is done to help payloads run at the  
very first insertion, even into a completely new machine. The problem is, it  
might take many seconds before host will do its initializations (e.g. install  
drivers). This way you dont have to put huge delays at the start of the payload,  
and the "DELAY " command only waits for GUI elements to update.  

2. "STRING " command only accepts ASCII-printable characters, max length of the  
string is 400 characters. By default a US-compatible keyboard layout is expected.  
If you have a different layout you need to change this by "USE_LAYOUT "  
pre-configuration command, otherwise symbols from script might not be typed correctly.  
If you want to type a string in a different language and you have a US-compatible  
layout, you should set your GUI to use your desired language and then use "STRING "  
command with ASCII symbols that are bound to the same physical keys as the symbols  
you are trying to print. For example, if GUI is configured to have RU input,  
"STRING Dtkjcbgtl CNTKC" command will result in "Велосипед СТЕЛС" string typed.  
(because you have to press the same key to type 'l' or 'д', same key for 'k' or 'л', etc)  

3. Single ASCII-printable character commands are available, which will type  
out that character. The appropriate modifiers (left SHIFT and right ALT keys)  
are applied automatically. That is, both "m" and "M" commands send the same  
keycode, but for "M" SHIFT modifier will be used. That means you must use lowercase  
letters for key combos such as "GUI r" ("GUI R" is the same as "GUI SHIFT r").  
You can, however, add more modifiers, like this: "CTRL SHIFT t" or "GUI CTRL M"  

4. "KEYCODE " command is available, in case you want to send a keystroke by HID keycode  
(e.g. you might want to print out a non ascii-printable character). It can take decimal  
or hex number as argument, but hex values must have a 0x prefix. The acceped keycode  
values are from 0 to 101 (decimal). It is possible to use modifier keys with it,  
for example: "CTRL SHIFT KEYCODE 23" or "RALT KEYCODE 0x30"  

5. You can use up to 4 modifier key commands on one line, but they only take  
effect if followed by a a press key command or newline. "GUI ", "WINDOWS ",  
"CTRL ", "CONTROL ", "SHIFT ", "ALT " commands apply left modifier keys,  
for right modifier keys use "RCTRL ", "RSHIFT ", "RALT ", "RGUI " instead.  
If you want a modifier key pressed, but no keycode sent along with it, always  
keep a spacebar after the keyword, such as "CTRL ", "ALT " not "CTRL", "ALT"  
examples: "CTRL ALT DELETE", "CONTROL SHIFT t" or "ALT "  

6. Commands "DEFAULT\_DELAY", "DEFAULTDELAY", "DELAY ", "REPEAT\_SIZE ", "REPEAT ",  
take numeric arguments (decimal numbers). Length of these decimal strings can not  
be more than 6 symbols. That means "DELAY 1234567" is not valid, but "DELAY 123456" is.  

7. "REPEAT " command can repeat a block of commands (max block size = 400 characters).  
"REPEAT\_SIZE " command specifies the number of commands in this block, for example  
the following script will execute 3 commands right before REPEAT for 11 times (once  
normally + repeated 10 times):  
"REPEAT\_SIZE 3"  
"STRING this command block of 3 commands is repeated"  
"ENTER"  
"DELAY 300"  
"REPEAT 10"  
  
Below is a complete list of available payload commands:  
  
special functionality commands:  
"REM "  
"REPEAT_SIZE "  
"DEFAULT_DELAY "  
"DEFAULTDELAY "  
"DELAY "  
"STRING "  
"REPEAT "  
  
modifier key commands:  
"GUI "  
"WINDOWS "  
"CTRL "  
"CONTROL "  
"SHIFT "  
"ALT "  
"RGUI "  
"RCTRL "  
"RSHIFT "  
"RALT "  
  
press key commands:  
"KEYCODE "  
"MENU"  
"APP"  
"ENTER"  
"RETURN"  
"DOWN"  
"LEFT"  
"RIGHT"  
"UP"  
"DOWNARROW"  
"LEFTARROW"  
"RIGHTARROW"  
"UPARROW"  
"PAUSE"  
"BREAK"  
"CAPSLOCK"  
"DELETE"  
"END"  
"ESC"  
"ESCAPE"  
"HOME"  
"INSERT"  
"NUMLOCK"  
"PAGEUP"  
"PAGEDOWN"  
"PRINTSCREEN"  
"SCROLLLOCK"  
"SPACE"  
"SPACEBAR"  
"TAB"  
"F1"  
"F2"  
"F3"  
"F4"  
"F5"  
"F6"  
"F7"  
"F8"  
"F9"  
"F10"  
"F11"  
"F12"  
  
\+ single ASCII-printable character  
commands ("a", "b", "G", "/", etc)  
