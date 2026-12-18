Axoli Quiet Trask
for Star Wars: Knights of the Old Republic (KOTOR 1)

What it does
On the Endar Spire, Trask Ulgo restarts his tutorial conversation 20 seconds after
each "Okay." reply to one of his lessons, until that step is done. This mod removes
that timer. All of his dialogue, lessons and story steps are unchanged: the footlocker
still triggers his equipment line, and equipping still adds him to the party.

Accessibility: removes a repeating conversation that interrupts players who navigate
by audio.

Install
This mod contains no installer. Use your own copy of either:
  HoloPatcher  https://github.com/NickHugi/PyKotor/releases  (also on Deadly Stream)
  TSLPatcher   https://www.nexusmods.com/kotor/mods/2
Point the patcher at this folder (the one holding tslpatchdata) and at your KOTOR folder.
It patches Trask's conversation inside your own modules\end_m01aa_s.rim. Start a new game.
Installing it twice does no harm: it only clears the same five fields again.

Uninstall
Restore modules\end_m01aa_s.rim from the backup the patcher made (HoloPatcher also leaves
an uninstall script).

Works with other mods
- Axoli Endar Spire Skip: install in either order. Both patch the same conversation
  inside the module, and their changes stack.
- The Axoli accessibility mod: it already quiets Trask by itself, and works with this
  installed.
- Another mod that puts its own Trask conversation (end_trask01.dlg) in Override takes
  priority over the module, and then this change won't apply.

Licence
Everything in this download was written for this mod and is dedicated to the public
domain under CC0 1.0 (LICENSE_CC0-1.0.txt): changes.ini, info.rtf and this readme.
No game files are included.

Made by the Axoli project.
