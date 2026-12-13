# MKX Access

Screen reader support for **Mortal Kombat X** (Steam, PC). MKX Access reads the
game's menus aloud through your screen reader ([NVDA](https://www.nvaccess.org/), JAWS, Narrator and
others, or the Windows voice when none is running): menu items and their
descriptions, option names with their values, character and variation select,
move lists, damage and combos in fights, and popup messages. It also replaces Steam's unreadable invite window with a spoken friend list, and announces invites you receive so you can accept them from the game. It also reads Test Your Luck (the number of modifiers and each slot reel as it stops) and Kombat History (every stat on each tab, the character history list and progression rewards). In the Kollection's Character Viewer it reads each character's full biography, and a trigger press reads the description on any screen that offers to scroll one. In King of the Hill it reads each player in the theater (name, wins, losses, streak, ping), the theater's buttons, and the respect vote.

In fights it plays sounds you can tune: health warnings at 75, 50 and 25 percent,
an X-ray ready sound, an enhanced move sound, hit level sounds (low, mid, high and
overhead, in choosable packs), ducking sounds when a fighter crouches and stands
(also in packs), a proximity sound that speeds up as the fighters close in (centered
or following your opponent), and a hum that grows louder as a fighter nears a wall.
An accessibility menu (F3, or hold Back and press Y) sets your screen reader, the
volume of each sound and the readout options.

In the Krypt (still being worked on) it says what is up, down, left and right after
each step, and has an object scanner, a guide beacon, directions and auto walk.

It updates itself: when a new version is out, it installs it after you close the
game, keeping your settings and sounds, and then offers to tell you what's new.

It reads the story mode subtitles aloud as each line comes up (with the game's
Subtitles option on), and its fight sounds go quiet while a cutscene plays.

It describes story mode: in the cutscenes it says what happens on screen, in all
twelve chapters, and announces each new chapter (Story descriptions in the
accessibility menu turns it on or off).

On character select and in the Kollection it describes what each fighter and
costume looks like: automatically after 3 seconds, on a key press only (Shift+F6,
or hold Back and click the right stick), or off, in a quick or detailed version.
Story and fighter descriptions come in English and Spanish.

It can speak Spanish: Mod language in the accessibility menu chooses automatic
(follows the game's language in Steam), English or Español. The installer, the
feedback window and the readme (LEEME.txt) come in Spanish too.

In practice mode it reads frame data: each move's full frame data in the move list,
and after each of your attacks the measured start-up and advantage on hit or block
("start-up 11, plus 24 on hit"), detailed or plus and minus only.

Status: version 1.1.2. Feedback is very welcome; see
[Reporting problems](#reporting-problems).

## Install

1. Download **[MKXAccess.zip](https://github.com/ItsTBlaze/MKX-accessibility/raw/main/download/MKXAccess.zip)**.
   This link always gets the newest version (currently 1.1.2).
2. Unzip it, and make sure Mortal Kombat X is closed.
3. Open the unzipped MKXAccess folder and run **Install** (at the top; everything
   else is in the Mod files folder). It finds the game on its own, asks you to paste
   the game's folder if it can't, and tells you when it's done. Windows may ask whether to run a file from the
   internet: choose **Run**, or **More info** then **Run anyway**.
4. Start your screen reader, then start the game. About 2 seconds after the game window appears
   you will hear "MKX Access" followed by the version number and "loaded".

From 1.1 on, updates install by themselves (Updates in the accessibility menu: install
when the game closes, check and tell me, or off). Coming from 1.0, download the zip
and run its Install once. To remove the mod, run **Uninstall** from the same folder.

If Install can't find the game, copy the files by hand: in Steam, right-click
Mortal Kombat X, choose **Manage**, then **Browse local files**, open **Binaries**,
then **Retail**, and copy everything inside the zip's **Mod files** folder there.

## Hotkeys

These only work while the game window is in front.

| Key | Action |
| --- | --- |
| F2 | Krypt: look around |
| F3 | Open or close the accessibility menu (controller: hold Back and press Y) |
| F4 | Krypt: next object (Shift+F4 previous, Ctrl+F4 guide on or off, Ctrl+Shift+F4 where to go) |
| F5 | Repeat the last thing spoken (Shift+F5 in the Tutorial: the current instruction again; controller: hold Back and click the right stick) |
| F6 | Read everything on the current screen (while typing a room name or message: read what you typed). Shift+F6 on character select or in the Kollection: describe the fighter or costume (controller: hold Back and click the right stick) |
| F7 | Auto read of new text: each press goes to the next choice, off, everywhere, or everywhere except during fights |
| F8 | Mute or unmute the mod |
| F9 | Say which version of the mod is running (Shift+F9 send feedback, Ctrl+F9 mark this moment) |
| F10 | Turn damage numbers on or off (hit levels and combo counts stay) |
| Ctrl+F10 | Turn the hit and combo readout on or off (damage numbers alone still say the damage) |
| Ctrl+Shift+F10 | Turn frame data in practice on or off |
| F11 | Next Steam friend to invite (Shift+F11 previous, Ctrl+F11 send the invite). On the invite screen, also D-pad down / up and A on the controller. When a friend invites you, Ctrl+F11 or the controller's Back button accepts |

## Sounds

Every sound is a `.wav` file in the `MKXAccess Sounds` folder next to the mod, and
any of them can be replaced (any 16-bit `.wav`, mono or stereo, any sample rate).
Hit level sounds and ducking sounds come in packs: each folder in
`MKXAccess Sounds\Hit sounds` (low, mid, high, overhead) or `MKXAccess Sounds\Ducking sounds`
(duck, rise) is a pack you can choose in the accessibility menu, so you can add your own.
Install adds missing sounds but never replaces one that has been customized. The
fight sounds were made by TBlaze.

## Reporting problems

Choose **Send feedback** in the accessibility menu, or press Shift+F9 in the game. Pick
a category, say what happened, and press Enter; your version, settings and log go
along. Ctrl+F9 marks the moment something goes wrong. After a crash, run
**MKXAccess Feedback** in the Retail folder before playing again.

You can also open an [issue](../../issues). Please attach `MKXAccess.log` from the
Retail folder; it's overwritten every time the game starts.

## Notes

- Steam version only. On a different build the mod says "could not hook this game
  version" and stays out of the way instead of crashing.
- Best used offline. The mod only reads text and doesn't change gameplay, but keep
  mods out of ranked online matches.
- Compatible with [MKXHook](https://github.com/ermaccer/MKXHook): either project's
  `dinput8.dll` loads both.

## How it works

The game ships with its debug symbols (`MK10.pdb`), which name its internal
functions. MKX Access hooks the functions that put text on screen
(`UITextItem::setText`, `Scaleform::GFx::Value::SetText` and friends) and the ones
that move menu focus (`UIFocusElementWidget::GainFocus`, the grid cursor, and the
"GainFocus" animation every menu plays). Each text label has a path such as
`_root.mainMenuShift.mainMenu.menuLines.lineItem2.menuItem.centerJust.text`. When
focus moves, the mod finds the labels belonging to the focused item, adds any text
that changed with it (descriptions, frame data), turns button codes like
`[Down][Away][FK]` into words, and sends the result to the screen reader.

`src/dinput8.c` is a small loader that forwards DirectInput to Windows and loads
every `.asi` file next to it.

## Building

Needs clang and lld (LLVM 18 works). No Windows SDK is required:

```
./build.sh
```

`test/harness.c` replays an `MKXAccess.log` through the speech logic on
Linux/macOS, so changes can be checked without running the game:

```
clang -fshort-wchar -w -O1 -o test/harness test/harness.c
./test/harness MKXAccess.log
```

`tools/repack_msf.py` rewrites `MK10.pdb` with a 4 KB block size so
`llvm-pdbutil` can read it.

## Credits

- Made by TBlaze.
- KHRattleHead: collaborator and tester.
- Thanks to YourSins for testing, feedback and suggestions.
- The proximity sound following your opponent was inspired by the MK9 mod by
  Anthony002 (BlindChallenger).
- [MKXHook](https://github.com/ermaccer/MKXHook) by ermaccer, whose work confirmed
  the game's addresses.
- NVDA controller client by NV Access (LGPL 2.1).
- [Prism](https://github.com/ethindp/prism) by Ethin Probst (MPL 2.0), for Narrator,
  the Windows voice and other screen readers.
