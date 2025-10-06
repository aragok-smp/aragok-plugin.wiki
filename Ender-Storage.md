# Ender Storage

_(Inspired by Feed the Beast / Ender Storage)_

The **Resonant Ender Storage** is a special container that links to others of its kind using a three-color code.
Any two _Resonant Ender Chests_ with the same color combination share the same contents.

<img width="1067" height="360" alt="image" src="https://github.com/user-attachments/assets/715e2db0-8601-429b-a84d-16140f81d629" />

---

## Crafting and Basic Use

A Resonant Ender Chest is crafted from:

* 4x obsidian
* 1x amethyst shard
* 1x blaze rod
* 1x eye of ender
* 1x netherite scrap

Once placed, the chest behaves visually like an Ender Chest but with three colored stripes on its lid.

You can recolor each stripe by **sneak-right-clicking** on it with any dye.
The order of colors matters: **Left – Middle – Right** determines its unique storage channel.
You may recolor freely until the first time the chest is opened.

> [!NOTE]
> **When opened for the first time, the chest’s color combination becomes **locked** permanently** for balancing reasons.

---

## Storage Behavior and Restrictions

* Each color combination represents a **shared virtual inventory** of 27 slots.
  All chests with the same colors open the same inventory and update instantly for everyone viewing it.

* **Multiple players** can open the same channel at the same time.
  Any changes appear live for all viewers.

* Storage is **linked globally by color**, not by player.
  Anyone who crafts a chest and uses your color code can access its contents.
  **Protect your chests or use uncommon color patterns if you want privacy.**

* The inventory exists **only virtually**.
  It is not a physical container in the world and **cannot be accessed or drained by hoppers, droppers, or any automation block**.
  The chest is a portal to the shared inventory, not a block entity that holds items locally.

* Breaking the chest **does not drop** the item back.
  The storage remains tied to its color code, so you can craft another chest with the same code to reopen it elsewhere.
  Plan carefully before placing it.

---

## Security and Good Practices

* Treat your color combination like a passcode.
  If others know or can see your colors, they can open the same inventory and take items.

* To change your "channel," craft a new chest, assign new colors, and move your items manually from the old channel to the new one.

* Because chests do not drop when broken, think of them as **anchors** rather than portable containers.
  Use them in secure bases or with trusted players.
