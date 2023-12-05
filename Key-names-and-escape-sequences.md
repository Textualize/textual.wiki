# Introduction

In late summer and autumn 2023 we conducted [a reasonably comprehensive review of terminal emulators and the escape sequences they produce for various keys](https://github.com/Textualize/textual/issues/3440); this was primarily done with [a tool that helped record recognised triggered keys as well as unknown sequences](https://github.com/Textualize/textual-key-recorder) (using [a small hook inside Textual to get the unknown sequences](https://github.com/Textualize/textual/pull/3485)).

# General findings

The most common issue found amongst the terminals [was modified <kbd>F3</kbd>](https://github.com/Textualize/textual/issues/3440#issuecomment-1759245890), which was [subsequently handled](https://github.com/Textualize/textual/pull/3519). Aide from that, no other clear issue was seen. Things that did stand out though was that:

- Pretty much every terminal tested had *some* keys that had sequences currently unknown to Textual.
- Few, if any, had any significant overlap between terminals.
- Some forms of modified function key were off limits on macOS, mainly due to those key combinations having default meanings there.

# Terminal notes

The following is the notes recorded while looking at each terminal/environment combination.

## Alacritty - Darwin

Ctrl+number keys is just the number.

Higher Ctrl+Shift+Fn keys work okay, lower ones don't. macOS getting in the way?


<details>
<summary>Expected keys (14)</summary>

### <kbd>ctrl</kbd>+<kbd>0</kbd>

Just 0


### <kbd>ctrl</kbd>+<kbd>1</kbd>

Just 1

### <kbd>ctrl</kbd>+<kbd>2</kbd>

Just 2

### <kbd>ctrl</kbd>+<kbd>3</kbd>

Just 3

### <kbd>ctrl</kbd>+<kbd>4</kbd>

Just 4

### <kbd>ctrl</kbd>+<kbd>5</kbd>

Just 5

### <kbd>ctrl</kbd>+<kbd>6</kbd>

Just 6

### <kbd>ctrl</kbd>+<kbd>7</kbd>

Just 7

### <kbd>ctrl</kbd>+<kbd>8</kbd>

Just 8

### <kbd>ctrl</kbd>+<kbd>9</kbd>

Just 9

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter

### <kbd>insert</kbd>

Doesn't do anything


</details>

<details>
<summary>Unknown keys (2)</summary>

### <kbd>\x1b[1;2R</kbd>

Shift f3

### <kbd>\x1b[1;5R</kbd>

Ctrl+f3


</details>

<details>
<summary>Triggered keys (1)</summary>

### <kbd>ctrl</kbd>+<kbd>@</kbd>

Was triggered by ctrl+space


</details>

## Apple_Terminal (450) - Darwin

Ctrl and home/end just result in home/end.

Shift home/end/pageup/pagedown seem to navigate the terminal scrollback history, even in a fullscreen application.

Shift up and down just result in up and down.

Shift f1 through f4 just cause a terminal bell, with nothing else appearing to turn up in the terminal.

No ctrl and function key combination does anything; most just terminal bell.

No ctrl and number combination does anything; they all seem to just terminal bell.

Overall, keys that aren't handled seem to sound the terminal bell.


<details>
<summary>Expected keys (18)</summary>

### <kbd>ctrl</kbd>+<kbd>down</kbd>

Just does down

### <kbd>ctrl</kbd>+<kbd>end</kbd>

Just end

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>home</kbd>

Just home

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter

### <kbd>ctrl</kbd>+<kbd>pagedown</kbd>

Just does page up.

### <kbd>ctrl</kbd>+<kbd>pageup</kbd>

Just does page down.

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>2</kbd>

Does ctrl+@ AKA NUL

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>end</kbd>

Seems to scroll the terminal history buffer

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>home</kbd>

Seems to scrol the terminal history buffer

### <kbd>ctrl</kbd>+<kbd>up</kbd>

Just does up.

### <kbd>shift</kbd>+<kbd>down</kbd>

Just down

### <kbd>shift</kbd>+<kbd>end</kbd>

Seems to scroll the terminal history buffer

### <kbd>shift</kbd>+<kbd>home</kbd>

Seems to scroll the terminal history buffer

### <kbd>shift</kbd>+<kbd>pagedown</kbd>

Seems to scroll the terminal history buffer

### <kbd>shift</kbd>+<kbd>pageup</kbd>

Seems to scroll the terminal history buffer.

### <kbd>shift</kbd>+<kbd>up</kbd>

Just up


</details>

## contour (0.3.12.262) - Darwin

Control and number keys just seem to do the number itself.

Shift up and down don't seem to do anything.

F3 doesn't work.


<details>
<summary>Expected keys (10)</summary>

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter

### <kbd>f3</kbd>

Does nothing

### <kbd>shift</kbd>+<kbd>down</kbd>

Does nothing

### <kbd>shift</kbd>+<kbd>end</kbd>

Does nothing

### <kbd>shift</kbd>+<kbd>home</kbd>

Does nothing

### <kbd>shift</kbd>+<kbd>pagedown</kbd>

Does nothing

### <kbd>shift</kbd>+<kbd>pageup</kbd>

Does nothing

### <kbd>shift</kbd>+<kbd>up</kbd>

Does nothing


</details>

<details>
<summary>Unknown keys (3)</summary>

### <kbd>\x1bO2P</kbd>

Shift f2

### <kbd>\x1bO2Q\t\t</kbd>

Ignore this, just an accidental press of shift f2 followed by some tabs.

### <kbd>\x1bO2S</kbd>

Shift f4


</details>

<details>
<summary>Triggered keys (1)</summary>

### <kbd>ctrl</kbd>+<kbd>c</kbd>

This was triggered by Enter on the numeric keypad.


</details>

## GNOME Terminal - Linux

F11 and Ctrl+F11 toggle fullscreen mode.

<details>
<summary>Expected keys (3)</summary>

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter


</details>

<details>
<summary>Unknown keys (2)</summary>

### <kbd>\x1b[1;2R</kbd>

Shift f3

### <kbd>\x1b[1;5R</kbd>

Ctrl+f3


</details>

## Hyper (3.4.1) - Windows

Shift pageup/down seem to do a version of a history buffer scrollback; but behaves weirdly in a Textual app.

Ctrl and number keys do nothing.

Ctrl+, opens a text editor with the configuration.

Ctrl+Shift+F5 is a full reload of the terminal; killing your application (and whole session).


<details>
<summary>Expected keys (4)</summary>

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter

### <kbd>f11</kbd>

Toggles full screen mode


</details>

<details>
<summary>Unknown keys (7)</summary>

### <kbd>\x1b[1;2R</kbd>

Shift f3

### <kbd>\x1b[1;5R</kbd>

Ctrl+f3

### <kbd>\x1bd</kbd>

Pressed ctrl+home

### <kbd>\x1bw\t\t</kbd>

Apparently fallout from pressing ctrl+home and trying to get control back.

### <kbd>\x1bw</kbd>

Also after pressing ctrl+home, then escape.

### <kbd>\x1bd\t</kbd>

Pressing ctrl+end seems to result in a B (uppercase) followed by this.

### <kbd>\x1b[1;6R</kbd>

Ctrl+shift+f3, I seem to recall.


</details>

## iTerm.app (3.4.20) - Darwin

Few core changes made to how iTerm handles keys.

Control and section sign results in a '0'.

Control and Fn do nothing (actually they seem to do things in my desktop, so an OS thing?).


<details>
<summary>Expected keys (5)</summary>

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter

### <kbd>ctrl</kbd>+<kbd>pagedown</kbd>

Scrolls the terminal itself

### <kbd>ctrl</kbd>+<kbd>pageup</kbd>

Scrolls the terminal itself


</details>

<details>
<summary>Unknown keys (1)</summary>

### <kbd>\x1b[1;2R</kbd>

Shift F3.


</details>

## Kitty - Darwin

Control and number keys don't produce ctrl+0 through ctrl+9, generally producing other things.

Control, shift and number keys don't produce anything at all.

Out of the box Ctrl+Shift+Fn seems to be reserved by kitty for some default bindings.

Lots of ctrl+cmd+ combinations seem to generate sequences, ctrl+cmd+, is used by kitty out of the box.

<details>
<summary>Expected keys (26)</summary>

### <kbd>ctrl</kbd>+<kbd>0</kbd>

Just 0

### <kbd>ctrl</kbd>+<kbd>1</kbd>

Just 1

### <kbd>ctrl</kbd>+<kbd>2</kbd>

Ctrl+@

### <kbd>ctrl</kbd>+<kbd>3</kbd>

Produces escape

### <kbd>ctrl</kbd>+<kbd>4</kbd>

Ctrl+backslash

### <kbd>ctrl</kbd>+<kbd>5</kbd>

Ctrl+right_square_bracket

### <kbd>ctrl</kbd>+<kbd>6</kbd>

ctrl+circumflex_accent

### <kbd>ctrl</kbd>+<kbd>7</kbd>

ctrl+underscore

### <kbd>ctrl</kbd>+<kbd>8</kbd>

backspace

### <kbd>ctrl</kbd>+<kbd>9</kbd>

Just 9

### <kbd>ctrl</kbd>+<kbd>h</kbd>

This registers as `backspace`.

### <kbd>ctrl</kbd>+<kbd>i</kbd>

This registers a tab.

### <kbd>ctrl</kbd>+<kbd>m</kbd>

This registers as `enter`.

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>0</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>1</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>2</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>3</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>4</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>5</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>6</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>7</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>8</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>9</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>delete</kbd>

Seems to wipe the terminal, for some reason. Moving around again makes it draw back in.

### <kbd>insert</kbd>

Pressing insert does nothing.

### <kbd>shift</kbd>+<kbd>insert</kbd>

This doesn't register anything.


</details>

<details>
<summary>Unknown keys (30)</summary>

### <kbd>\x1b[13;2~</kbd>

This was shift F3

### <kbd>\x1b[13;5~</kbd>

This was ctrl+F3

### <kbd>\x1b[1;9P11</kbd>

I missed where this came from

### <kbd>\x1b[167;5u</kbd>

This is ctrl+§

### <kbd>\x1b[97;9u</kbd>

Not sure how I got this one; It was while I was annotating another key so I think it may have happened while inside the dialog.

Actually, it can't have been while I was in the dialog, beause it's only when we're in the key recording widget that this is a thing?

On the third hand... the unknown sequence capture code is in place all the time. Perhaps I should remove it when not in the relevant widget?


### <kbd>\x1b[13;6~</kbd>

Ctrl+shift+f3

### <kbd>\x1b[3;13~</kbd>

Ctrl+cmd+del

### <kbd>\x1b[1;13H</kbd>

ctrl+cmd+home

### <kbd>\x1b[1;13F</kbd>

ctrl+cmd+end

### <kbd>\x1b[5;13~</kbd>

ctrl+cmd+pgup

### <kbd>\x1b[6;13~</kbd>

ctrl+cmd+pgdn

### <kbd>\x1b[49;13u</kbd>

ctrl+cmd+1

### <kbd>\x1b[50;13u</kbd>

ctrl+cmd+2

### <kbd>\x1b[51;13u</kbd>

ctrl+cmd+3

### <kbd>\x1b[52;13u</kbd>

ctrl+cmd+4

### <kbd>\x1b[53;13u</kbd>

ctrl+cmd+5

### <kbd>\x1b[54;13u</kbd>

ctrl+cmd+6

### <kbd>\x1b[55;13u</kbd>

ctrl+cmd+7

### <kbd>\x1b[56;13u</kbd>

ctrl+cmd+8

### <kbd>\x1b[57;13u</kbd>

ctrl+cmd+9

### <kbd>\x1b[48;13u</kbd>

ctrl+cmd+0

### <kbd>\x1b[45;13u</kbd>

ctrl+cmd+-

### <kbd>\x1b[61;13u</kbd>

ctrl+cmd++

### <kbd>\x1b[91;13u</kbd>

ctrl+cmd+[

### <kbd>\x1b[93;13u</kbd>

ctrl+cmd+]

### <kbd>\x1b[92;13u</kbd>

ctrl+cmd+\

### <kbd>\x1b[39;13u</kbd>

ctrl+cmd+'

### <kbd>\x1b[59;13u</kbd>

ctrl+cmd+;

### <kbd>\x1b[47;13u</kbd>

ctrl+cmd+/

### <kbd>\x1b[46;13u</kbd>

ctrl+cmd+.


</details>

<details>
<summary>Triggered keys (5)</summary>

### <kbd>ctrl</kbd>+<kbd>backslash</kbd>

This was produced by ctrl+4.

### <kbd>ctrl</kbd>+<kbd>underscore</kbd>

Produced by ctrl+7.

### <kbd>ctrl</kbd>+<kbd>circumflex_accent</kbd>

Produced by ctrl+6.

### <kbd>ctrl</kbd>+<kbd>f1</kbd>

This doesn't work; no key press is registered.

### <kbd>ctrl</kbd>+<kbd>f8</kbd>

Pressing ctrl+f8 doesn't register a key.


</details>

## rio (0.0.22) - Darwin

Anything to do with function keys seems to produce unicode characters rather than escape seqeunces.


<details>
<summary>Expected keys (3)</summary>

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter


</details>

<details>
<summary>Unexpected keys (16)</summary>

### <kbd></kbd>

Ctrl+home

### <kbd></kbd>

Ctrl+end

### <kbd></kbd>

Ctrl+pgup

### <kbd></kbd>

Ctrl+pgdn

### <kbd></kbd>

f1

### <kbd></kbd>

f2

### <kbd></kbd>

f3

### <kbd></kbd>

f4

### <kbd></kbd>

f5

### <kbd></kbd>

f6

### <kbd></kbd>

f7

### <kbd></kbd>

f8

### <kbd></kbd>

f9

### <kbd></kbd>

f10

### <kbd></kbd>

f11

### <kbd></kbd>

f12


</details>

## rio (0.0.26) - Darwin

Ctrl+fn keys don't appear to do anything.

Ctrl+number emits just the number.

<details>
<summary>Expected keys (12)</summary>

### <kbd>ctrl</kbd>+<kbd>delete</kbd>

Emits shift+ instead

### <kbd>ctrl</kbd>+<kbd>down</kbd>

Emits shift+ instead

### <kbd>ctrl</kbd>+<kbd>end</kbd>

Emits shift+ instead

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>home</kbd>

Emits shift+ instead.

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>left</kbd>

Emits shift+ instead.

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter

### <kbd>ctrl</kbd>+<kbd>pagedown</kbd>

Emits shift+ instead

### <kbd>ctrl</kbd>+<kbd>pageup</kbd>

Emits shift+ instead

### <kbd>ctrl</kbd>+<kbd>right</kbd>

Emits shift+ instead

### <kbd>ctrl</kbd>+<kbd>up</kbd>

Emits shift+ instead


</details>

<details>
<summary>Unexpected keys (1)</summary>

### <kbd></kbd>

Shift+opt+k


</details>

<details>
<summary>Unknown keys (3)</summary>

### <kbd>\x1b[1;2R</kbd>

Shift+f3

But I need to update Textual and this should then work.

### <kbd>\x1b[2;2~\t\t</kbd>

Ignore

### <kbd>\x1b[2;2~</kbd>

Shift+insert


</details>

<details>
<summary>Triggered keys (10)</summary>

### <kbd>shift</kbd>+<kbd>insert</kbd>

This was actually ctrl+insert

### <kbd>shift</kbd>+<kbd>delete</kbd>

Ctrl+delete too, it seems

### <kbd>shift</kbd>+<kbd>home</kbd>

ctrl+home too

### <kbd>shift</kbd>+<kbd>end</kbd>

ctrl+end too

### <kbd>shift</kbd>+<kbd>pageup</kbd>

ctrl+pageup too

### <kbd>shift</kbd>+<kbd>pagedown</kbd>

ctrl+pagedn too

### <kbd>shift</kbd>+<kbd>left</kbd>

ctrl+left too

### <kbd>shift</kbd>+<kbd>right</kbd>

ctrl+right too

### <kbd>shift</kbd>+<kbd>up</kbd>

ctrl+up too

### <kbd>shift</kbd>+<kbd>down</kbd>

ctrl+down too


</details>

## Tabby - Darwin

Ctrl Fn keys seem to do nothing.

Pressing Ctrl+Shift together seems to pop up some sort of tab description.

<details>
<summary>Expected keys (5)</summary>

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter

### <kbd>shift</kbd>+<kbd>pagedown</kbd>

Does nothing

### <kbd>shift</kbd>+<kbd>pageup</kbd>

Does nothing


</details>

<details>
<summary>Unknown keys (2)</summary>

### <kbd>\x1b[1;2R</kbd>

Shift f3

### <kbd>\x1b\r\t\t\t\t\t\t</kbd>

Not sure what I pressed to kick this off, but then I was tabbing a few times afterwards.


</details>

<details>
<summary>Triggered keys (2)</summary>

### <kbd>ctrl</kbd>+<kbd>right_square_bracket</kbd>

Invoked by ctrl+5 too.

### <kbd>ctrl</kbd>+<kbd>backslash</kbd>

Actually pressed ctrl+4


</details>

## Terminator - Darwin

Running under XQuartz.

F1 pulls up the help for the terminal (in a web browser).
F11 toggles full screeen.
Shift+F10 pulls up a context menu (perhpas an XQuartz thing?)
Ctrl+PgUp/Dn don't seem to do anything.
Many Ctrl+Shift+<letter> keys are reserved for use by the emulator itself (c+s+Q quits, for example)


<details>
<summary>Expected keys (5)</summary>

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter

### <kbd>f1</kbd>

Loads help in the web browser

### <kbd>f11</kbd>

Toggles full screen


</details>

## textual-web (0.5.4) - Darwin

Ctrl+Fn keys don't seem to work at all.

Shift pgup/pgdn don't work.

Ctrl pgup/pgdn change tabs (in Chrome anyway, no special configuration).

Ctrl and number keys don't result in those expected names; but some give other keys.

Ctrl shift and pgdn/pgup does nothing.

<details>
<summary>Expected keys (9)</summary>

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter

### <kbd>ctrl</kbd>+<kbd>pagedown</kbd>

Changes tabs in the browser

### <kbd>ctrl</kbd>+<kbd>pageup</kbd>

Changes tabs in the browser

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>pagedown</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>pageup</kbd>

Does nothing

### <kbd>shift</kbd>+<kbd>pagedown</kbd>

Doesn't work

### <kbd>shift</kbd>+<kbd>pageup</kbd>

Doesn't work


</details>

<details>
<summary>Unknown keys (2)</summary>

### <kbd>\x1b[1;2R</kbd>

Shift+f3

### <kbd>\x1b[1;6R</kbd>

Ctrl+shift+f3


</details>

<details>
<summary>Triggered keys (4)</summary>

### <kbd>ctrl</kbd>+<kbd>w</kbd>

Caused by opt-backspace

### <kbd>ctrl</kbd>+<kbd>right_square_bracket</kbd>

Ctrl+5

### <kbd>ctrl</kbd>+<kbd>circumflex_accent</kbd>

Ctrl+6

### <kbd>ctrl</kbd>+<kbd>@</kbd>

Ctrl+shift+2


</details>

## urxvt - Darwin

Shift+pgup/dn seem to scroll the scrollback buffer.

Ctrl+shift puts the terminal into "Keycap picture insert mode", which then lets you type in all sorts of other characters! See things like `upwards_white_arrow`, etc.


<details>
<summary>Expected keys (3)</summary>

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter


</details>

<details>
<summary>Unknown keys (35)</summary>

### <kbd>\x1b[23$</kbd>

Shift-F11

### <kbd>\x1b[24$</kbd>

Shift-F12

### <kbd>\x1b[11^</kbd>

Ctrl+F1

### <kbd>\x1b[12^</kbd>

Ctrl+F2

### <kbd>\x1b[13^</kbd>

Ctrl+F3

### <kbd>\x1b[14^</kbd>

Ctrl+F4

### <kbd>\x1b[15^</kbd>

Ctrl+F5

### <kbd>\x1b[17^</kbd>

Ctrl+F6

### <kbd>\x1b[18^</kbd>

Ctrl+F7

### <kbd>\x1b[19^</kbd>

Ctrl+F8

### <kbd>\x1b[20^</kbd>

Ctrl+F9

### <kbd>\x1b[21^</kbd>

Ctrl+F10

### <kbd>\x1b[23^</kbd>

Ctrl+F11

### <kbd>\x1b[24^</kbd>

Ctrl+F12

### <kbd>\x1b[3$</kbd>

Shift+delete

### <kbd>\x1b[7$</kbd>

Shift+home

### <kbd>\x1b[8$</kbd>

Shift+end

### <kbd>\x1b[3^</kbd>

Ctrl+del

### <kbd>\x1b[7^</kbd>

Ctrl+home

### <kbd>\x1b[8^</kbd>

Ctrl+end

### <kbd>\x1b[5^</kbd>

Ctrl+pgup

### <kbd>\x1b[6^</kbd>

Ctrl+pgdn

### <kbd>\x1bOm</kbd>

Shift+minus on the numeric keypad

### <kbd>\x1bOk</kbd>

Shift+plus on the numeric keypad

### <kbd>\x1bOw</kbd>

Shift+home/7 on the numeric keypad

### <kbd>\x1bOx</kbd>

Shift+8 on the numeric keyboard

### <kbd>\x1bOo</kbd>

Shift+/ on the numeric keypad.

### <kbd>\x1bOj</kbd>

Shift+* on the numeric keypad

### <kbd>\x1b[a</kbd>

Shift+up

### <kbd>\x1b[b</kbd>

Shift+down

### <kbd>\x1b[d</kbd>

Shift+left

### <kbd>\x1b[c</kbd>

Shift+right

### <kbd>\x1bOa</kbd>

Ctrl+up

### <kbd>\x1bOb</kbd>

Ctrl+down

### <kbd>\x1bOu</kbd>

Shift+5 on the numeric keypad


</details>

<details>
<summary>Triggered keys (4)</summary>

### <kbd>ctrl</kbd>+<kbd>@</kbd>

Ctrl+2

### <kbd>ctrl</kbd>+<kbd>backslash</kbd>

Ctrl+4

### <kbd>ctrl</kbd>+<kbd>circumflex_accent</kbd>

Ctrl+6

### <kbd>ctrl</kbd>+<kbd>underscore</kbd>

Ctrl+7


</details>

## urxvt - Linux

<details>
<summary>Unknown keys (12)</summary>

### <kbd>\x1b[3$</kbd>

Shift delete

### <kbd>\x1b[7$</kbd>

Shift home

### <kbd>\x1b[8$</kbd>

Shift end

### <kbd>\x1b[d</kbd>

Shift left

### <kbd>\x1b[c</kbd>

Shift right

### <kbd>\x1b[3^</kbd>

ctrl del

### <kbd>\x1b[7^</kbd>

Ctrl home

### <kbd>\x1b[8^</kbd>

Ctrl end

### <kbd>\x1b[5^</kbd>

Ctrl pgup

### <kbd>\x1b[6^</kbd>

Ctrl pgdn

### <kbd>\x1b[23$</kbd>

Shift f11

### <kbd>\x1b[24$</kbd>

Shift f12


</details>

## WezTerm (20230712-072601-f4abf8fd) - Darwin

Ctrl+Fn do things on my desktop, so likely a macOS default.


<details>
<summary>Expected keys (7)</summary>

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Results in backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Results in enter

### <kbd>shift</kbd>+<kbd>escape</kbd>

Just produces escape

### <kbd>shift</kbd>+<kbd>insert</kbd>

Does not work

### <kbd>shift</kbd>+<kbd>pagedown</kbd>

Does not work

### <kbd>shift</kbd>+<kbd>pageup</kbd>

Does not work


</details>

<details>
<summary>Unknown keys (16)</summary>

### <kbd>\x1b[1;2R</kbd>

Shift f3

### <kbd>\x1b§</kbd>

Opt+secton sign

### <kbd>\x1b1</kbd>

Opt+1

### <kbd>\x1b2</kbd>

Opt+2

### <kbd>\x1b§\t</kbd>

Ignore, just noise from testing

### <kbd>\x1b§\t\t\t\t</kbd>

Ignore, just noise from testing

### <kbd>\x1b3</kbd>

Opt+3

### <kbd>\x1b4</kbd>

Opt+4

### <kbd>\x1b5</kbd>

Opt+5

### <kbd>\x1b6</kbd>

Opt+6

### <kbd>\x1b7</kbd>

Opt+7

### <kbd>\x1b8</kbd>

Opt+8

### <kbd>\x1b9</kbd>

Opt+9

### <kbd>\x1b0</kbd>

Opt+0

### <kbd>\x1b-</kbd>

Opt+minus

### <kbd>\x1b=</kbd>

Opt+=


</details>

<details>
<summary>Triggered keys (1)</summary>

### <kbd>ctrl</kbd>+<kbd>@</kbd>

Ctrl+space was pressed


</details>

## Windows Terminal - Windows

F11 toggles full screen (at least without any config changes).

Only some Ctrl+Fn keys work. It's not clear what the pattern is; perhaps used by the terminal?

Some keys work fine but generate an unexpected ctrl+@ before them; this is a known issue.

Ctrl+Shift+number seems to be used for opening ip fresh tabs; perhaps hot-keyed shells?


<details>
<summary>Expected keys (12)</summary>

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>down</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>end</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>home</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>insert</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>pagedown</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>pageup</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>up</kbd>

Nothing

### <kbd>ctrl</kbd>+<kbd>v</kbd>

Does nothing (detectable). Presumably this is paste?

### <kbd>f11</kbd>

This seems to be used by the terminal to toggle fullscreen mode.


</details>

<details>
<summary>Unknown keys (2)</summary>

### <kbd>\x1b[1;2R</kbd>

Shift F3

### <kbd>\x1b[1;5R</kbd>

Ctrl+F3


</details>

<details>
<summary>Triggered keys (6)</summary>

### <kbd>backslash</kbd>

This was the section sign, but I imagine this is a Windows vs Mac keyboard issue.

### <kbd>ctrl</kbd>+<kbd>backslash</kbd>

Fired by ctrl+4

### <kbd>escape</kbd>

Fired by ctrl+3 too.

### <kbd>ctrl</kbd>+<kbd>right_square_bracket</kbd>

Fired by ctrl+5

### <kbd>ctrl</kbd>+<kbd>circumflex_accent</kbd>

Fired by ctrl+6

### <kbd>ctrl</kbd>+<kbd>underscore</kbd>

Fired by ctrl+7


</details>

## XTerm(378) - Darwin

shift and pgup/pgdn do nothing.
ctrl and shift and pgup/pgdn do nothing.

Ctrl+Fn don't seem to do anything.

<details>
<summary>Expected keys (17)</summary>

### <kbd>ctrl</kbd>+<kbd>0</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>1</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>2</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>3</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>4</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>5</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>6</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>7</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>8</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>9</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>h</kbd>

Backspace

### <kbd>ctrl</kbd>+<kbd>i</kbd>

Tab

### <kbd>ctrl</kbd>+<kbd>m</kbd>

Enter

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>pagedown</kbd>

Does nothing

### <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>pageup</kbd>

Does nothing

### <kbd>shift</kbd>+<kbd>pagedown</kbd>

Does nothing

### <kbd>shift</kbd>+<kbd>pageup</kbd>

Does nothing


</details>

<details>
<summary>Unknown keys (4)</summary>

### <kbd>\x1b[28;2~</kbd>

After pressing shift+delete

### <kbd>\x1b[1;5R</kbd>

Ctrl+F3 (fixed in later Textual).

### <kbd>\x1b[28;6~</kbd>

ctrl+shift+insert


### <kbd>\x1b[28;5~</kbd>

Ctrl+insert


</details>

<details>
<summary>Triggered keys (2)</summary>

### <kbd>f15</kbd>

This was Insert

### <kbd>ctrl</kbd>+<kbd>underscore</kbd>

Actually ctrl+/


</details>

# Unknown sequences

The following is a breakdown of sequences encountered, which were unknown to Textual. Some of these may go on to be handled following this writeup. The main guidance we'll follow here is that a *new* binding name that might not be common to all terminals should be avoided (because it may encourage developers to bind keys that aren't very portable, thus resulting in a degraded user experience); on the other hand, if an escape sequence is encountered for a particular terminal that maps to a very common binding, unless we can find a good reason to not do so (so checking for any sort of sequence clash would be a good idea here), we should add support for that sequence.

| Sequence | Notes | Handled Via |
| - | - | - |
| `\x1bd` | Pressed ctrl-home (Hyper (3.4.1)-Windows) |  |
| `\x1bw` | Also after pressing ctrl-home, then escape. (Hyper (3.4.1)-Windows) |  |
| `\x1b[28;2~` | After pressing shift-delete (XTerm(378)-Darwin) |  |
| `\x1b[28;6~` | ctrl-shift-insert<br> (XTerm(378)-Darwin) |  |
| `\x1b[28;5~` | ctrl-insert (XTerm(378)-Darwin) |  |
| `\x1b[23$` | shift-F11 (urxvt-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| | shift-f11 (urxvt-Linux) | |
| `\x1b[24$` | shift-f12 (urxvt-Linux) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| | shift-F12 (urxvt-Darwin) | |
| `\x1b[11^` | ctrl-F1 (urxvt-Darwin) | [#3737](https://github.com/Textualize/textual/pull/3737) |
| `\x1b[12^` | ctrl-F2 (urxvt-Darwin) | [#3737](https://github.com/Textualize/textual/pull/3737) |
| `\x1b[14^` | ctrl-F4 (urxvt-Darwin) | [#3737](https://github.com/Textualize/textual/pull/3737) |
| `\x1b[15^` | ctrl-F5 (urxvt-Darwin) | [#3737](https://github.com/Textualize/textual/pull/3737) |
| `\x1b[17^` | ctrl-F6 (urxvt-Darwin) | [#3737](https://github.com/Textualize/textual/pull/3737) |
| `\x1b[18^` | ctrl-F7 (urxvt-Darwin) | [#3737](https://github.com/Textualize/textual/pull/3737) |
| `\x1b[19^` | ctrl-F8 (urxvt-Darwin) | [#3737](https://github.com/Textualize/textual/pull/3737) |
| `\x1b[20^` | ctrl-F9 (urxvt-Darwin) | [#3737](https://github.com/Textualize/textual/pull/3737) |
| `\x1b[21^` | ctrl-F10 (urxvt-Darwin) | [#3737](https://github.com/Textualize/textual/pull/3737) |
| `\x1b[23^` | ctrl-F11 (urxvt-Darwin) | [#3737](https://github.com/Textualize/textual/pull/3737) |
| `\x1b[24^` | ctrl-F12 (urxvt-Darwin) | [#3737](https://github.com/Textualize/textual/pull/3737) |
| `\x1b[3$` | shift-delete (urxvt-Darwin) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| | shift-delete (urxvt-Linux) | |
| `\x1b[7$` | shift-home (urxvt-Darwin) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| | shift-home (urxvt-Linux) | |
| `\x1b[8$` | shift-end (urxvt-Linux) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| | shift-end (urxvt-Darwin) | |
| `\x1b[3^` | ctrl-del (urxvt-Linux) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| | ctrl-del (urxvt-Darwin) | |
| `\x1b[7^` | ctrl-home (urxvt-Darwin) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| | ctrl-home (urxvt-Linux) | |
| `\x1b[8^` | ctrl-end (urxvt-Linux) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| | ctrl-end (urxvt-Darwin) | |
| `\x1b[5^` | ctrl-pgup (urxvt-Linux) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| | ctrl-pgup (urxvt-Darwin) | |
| `\x1b[6^` | ctrl-pgdn (urxvt-Linux) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| | ctrl-pgdn (urxvt-Darwin) | |
| `\x1bOm` | shift-minus on the numeric keypad (urxvt-Darwin) | [#3769](https://github.com/Textualize/textual/pull/3769) |
| `\x1bOk` | shift-plus on the numeric keypad (urxvt-Darwin) | [#3769](https://github.com/Textualize/textual/pull/3769) |
| `\x1bOw` | shift-home/7 on the numeric keypad (urxvt-Darwin) | [#3769](https://github.com/Textualize/textual/pull/3769) |
| `\x1bOx` | shift-8 on the numeric keyboard (urxvt-Darwin) | [#3769](https://github.com/Textualize/textual/pull/3769) |
| `\x1bOo` | shift-/ on the numeric keypad. (urxvt-Darwin) | [#3769](https://github.com/Textualize/textual/pull/3769) |
| `\x1bOj` | shift-* on the numeric keypad (urxvt-Darwin) | [#3769](https://github.com/Textualize/textual/pull/3769) |
| `\x1b[a` | shift-up (urxvt-Darwin) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| `\x1b[b` | shift-down (urxvt-Darwin) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| `\x1b[d` | shift-left (urxvt-Darwin) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| | shift-left (urxvt-Linux) | |
| `\x1b[c` | shift-right (urxvt-Darwin) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| | shift-right (urxvt-Linux) | |
| `\x1bOa` | ctrl-up (urxvt-Darwin) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| `\x1bOb` | ctrl-down (urxvt-Darwin) | [#3739](https://github.com/Textualize/textual/pull/3739) |
| `\x1bOu` | shift-5 on the numeric keypad (urxvt-Darwin) | [#3769](https://github.com/Textualize/textual/pull/3769) |
| `\x1b§` | Opt+secton sign (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b1` | Opt+1 (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b2` | Opt+2 (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b3` | Opt+3 (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b4` | Opt+4 (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b5` | Opt+5 (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b6` | Opt+6 (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b7` | Opt+7 (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b8` | Opt+8 (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b9` | Opt+9 (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b0` | Opt+0 (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b-` | Opt+minus (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b=` | Opt+= (WezTerm (20230712-072601-f4abf8fd)-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[1;9P11` | I missed where this came from (Kitty-Darwin) |  |
| `\x1b[167;5u` | This is ctrl-§ (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[97;9u` | Not sure how I got this one; It was while I was annotating another key so I think it may have happened while inside the dialog.<br><br>Actually, it can't have been while I was in the dialog, beause it's only when we're in the key recording widget that this is a thing?<br><br>On the third hand... the unknown sequence capture code is in place all the time. Perhaps I should remove it when not in the relevant widget?<br> (Kitty-Darwin) |  |
| `\x1b[3;13~` | ctrl-cmd-del (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[1;13H` | ctrl-cmd-home (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[1;13F` | ctrl-cmd-end (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[5;13~` | ctrl-cmd-pgup (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[6;13~` | ctrl-cmd-pgdn (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[49;13u` | ctrl-cmd-1 (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[50;13u` | ctrl-cmd-2 (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[51;13u` | ctrl-cmd-3 (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[52;13u` | ctrl-cmd-4 (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[53;13u` | ctrl-cmd-5 (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[54;13u` | ctrl-cmd-6 (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[55;13u` | ctrl-cmd-7 (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[56;13u` | ctrl-cmd-8 (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[57;13u` | ctrl-cmd-9 (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[48;13u` | ctrl-cmd-0 (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[45;13u` | ctrl-cmd-- (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[61;13u` | ctrl-cmd-+ (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[91;13u` | ctrl-cmd-[ (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[93;13u` | ctrl-cmd-] (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[92;13u` | ctrl-cmd-\ (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[39;13u` | ctrl-cmd-' (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[59;13u` | ctrl-cmd-; (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[47;13u` | ctrl-cmd-/ (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[46;13u` | ctrl-cmd-. (Kitty-Darwin) | [#3800](https://github.com/Textualize/textual/pull/3800) |
| `\x1b[2;2~` | shift-insert (rio (0.0.26)-Darwin) |  |
| `\x1bO2P` | shift-f2 (contour (0.3.12.262)-Darwin) |  |
| `\x1bO2S` | shift-f4 (contour (0.3.12.262)-Darwin) |  |
