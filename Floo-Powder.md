# Floo Powder

_(Inspired by Harry Potter)_

![gif](https://static.wikia.nocookie.net/harrypotter/images/1/11/Diagonally.gif/revision/latest?cb=20090609074852)

Floo Powder lets you bind a soul campfire to a name and then teleport to that exact campfire by dropping a charged powder while standing on a valid origin campfire.

---

## Basics

* There are three items involved:

  * **Floo Essence** (dropped by witches occasionally; may drop more than one).
  * **Unused Floo Powder** (craftable; recipe may be revealed when a witch drops _Floo Essence_).
  * **Floo Powder** (the charged variant that stores a destination and teleports you).

* **Campfire naming:** rename a **Soul Campfire** in an anvil before placing it. 
That custom name is recorded on place and becomes the campfire's **Floo name**.

* **Valid origin:** to initiate a teleport you must stand on a **Soul Campfire placed on top of a Lodestone**.

---

## Registering powder to a destination

0. Place a Lodestone
1. Place a **named Soul Campfire** on top.
2. Right-click that campfire with **Unused Floo Powder**.

   * The item converts into **Floo Powder** and stores:

     * the campfire's **name**,
     * its **world** and **coordinates**.
   * This costs player levels: **0.3 levels per powder** in the stack, **minimum 1 level** (rounded down). Ensure you have enough levels.

If the campfire was not placed with a name, registration is refused.

---

## Teleporting

1. Stand on a **Soul Campfire with a Lodestone underneath** (origin).
2. **Drop exactly one** piece of **Floo Powder** (the charged kind). Dropping more than one at a time does nothing.
3. If the stored destination exists and still has the **same name**, you are teleported to that campfire's location.

   * The dropped powder is **consumed** on success.
   * You take a small amount of damage and a brief nausea effect.
4. If teleporting fails (destination missing, renamed, or world unavailable), the powder can be picked up again.

> [!NOTE] 
> **Cross-world travel** works.
