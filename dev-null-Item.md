# /dev/null

_(Inspired by Feed the Beast / Open Blocks)_


`/dev/null` is a special black bundle that automatically deletes unwanted items as you pick them up.
It serves as a configurable trash filter to keep your inventory clean while mining, farming, or exploring.

---

## Crafting

<img width="528" height="247" alt="image" src="https://github.com/user-attachments/assets/e3a0b778-a546-4f70-af14-486be0233dcb" />

---

## How It Works

* Keep the `/dev/null` **in your hotbar** to activate it.
  If it is in any other inventory slot, it has no effect.
* Place sample items **inside the bundle** to define what should be deleted.
  Items placed inside are not consumed — they serve as **filters**.
* When you would pick up a ground item matching one of the samples inside, the pickup is **cancelled**, and the item is **deleted instantly**.
* The match is based on full item similarity — including type, name, lore, and enchantments.
  Stack size does not matter.

> [!NOTE]
> This only affects items being **picked up from the ground**.
> It does **not** delete items gained through crafting, containers, or commands.

---

## Tips and Warnings

* Add only the exact items you want to delete. A renamed or enchanted variant will not match.
* If you filter a valuable item by mistake, **you cannot recover it** - deletion is immediate.

