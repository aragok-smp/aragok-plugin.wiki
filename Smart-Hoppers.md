# Smart Hopper

A smart hopper is a hopper that reads special filter bundles you place inside it and decides for each incoming item to **accept**, **deny**, or **delete** it. 

> [!TIP]
> A short particle effect shows the last action: _Green _= Accept, _Angry Villager_ = Deny, Soul Fire = Delete Item

---

## Setup

1. Place a **smart hopper**.
2. Open its inventory:

   * **Slot 0** (top-left) is the **input buffer**. It is ignored by the filter logic.
   * **Slots 1–4** are for **filters**. Put **accept / deny / delete** filter bundles here.
3. Put one or more **pattern items** *inside* each filter bundle to describe what it should match.
4. Fill the right-hand side of the filters (this prevents clutter when the first slot is full)

Filters are checked **in slot order** (left-to-right, top-to-bottom).

<img height="100" alt="image" src="https://github.com/user-attachments/assets/f781cf23-4e49-4ce8-8603-0f70bdcb1ebb" />

---

## How matching works

For each pattern item inside a filter bundle:

* **Type must match** (same material).
* If the **pattern has enchantments**, the incoming item must have **those enchantments** at the **same or higher level**.
  If the pattern **has no enchantments**, any item of that type matches (enchanted or not).
* An **empty bundle** means **wildcard** and matches **everything**.

Enchanted books are supported (stored enchants count for matching).

You do **not** need to name or tag pattern items; only type and (if present) enchantments are considered.

> [!IMPORTANT]
> **Delete matches only previously **denied** items**.
---

## Priorities and defaults (*new behavior*)

* The **first filter** sets the **baseline**:

  * First = **accept** → default is **deny** (whitelist style).
  * First = **deny** → default is **accept** (blacklist style).
  * First = **delete** → default is **accept**; delete can still trigger on its own (see below).

* As filters are evaluated in order:

  * **accept** → current decision becomes **accept**.
  * **deny** → current decision becomes **deny**.
  * **delete** → if current decision is **deny**, it **deletes** the item immediately.
    If **delete** is the **first** filter and matches, it **deletes** immediately as well.

* If no filter matched at all, the **baseline** (set by the first filter) decides the outcome.

---

## What filters do

* **accept** — marks the item as accepted.
* **deny** — marks the item as denied.
* **delete** — if the item is currently accepted, it is deleted immediately.

**Order matters.** A later accept can override an earlier deny, and vice versa. A delete removes the item as soon as it matches while the current state is accepted.

---

## What happens to items

* **accept**: transfers like a normal hopper.
* **deny**: transfer/pickup is cancelled; the item stays where it is.
* **delete**: yoinks that item out of the dimension.

---

## Crafting

### Smart Hopper (_shapeless_)

<table><tr>
<td>

* 1× Hopper
* 1× Comparator
* 1× Quartz

</td>
<td><img height="100" alt="image" src="https://github.com/user-attachments/assets/519ebe8b-633b-4101-b227-bb7d52934a57" /></td>
</tr></table>

### Filters (_shaped_)

#### Accept Filter

<table><tr>
<td>

* 4x Iron Ingot
* 1x Green Dye
* 1x Redstone
* 1x Hopper
* 1x Comparator
* 1x Quartz

</td>
<td><img height="100" alt="image" src="https://github.com/user-attachments/assets/2745b384-cd29-4b06-8550-415fca50ec2d" /></td>
</tr></table>

> [!NOTE]
> After some balancing adjustments, you only need **Green Dye**, a **Hopper** and one **Comparator**.

#### Deny Filter

<table><tr>
<td>

* 4x Iron Ingot
* 1x Red Dye
* 1x Redstone
* 1x Hopper
* 1x Observer
* 1x Quartz

</td>

<td><img height="100" alt="image" src="https://github.com/user-attachments/assets/7b7c3ed2-2dcc-4542-a868-98cb97c2752f" /></td>
</tr></table>

> [!NOTE]
> After some balancing adjustments, you only need **Red Dye**, a **Hopper** and one **Observer**.

#### Delete Filter

<table><tr>
<td>

* 4x Iron Ingot
* 1x Purple Dye
* 1x Redstone
* 1x Hopper
* 1x Comparator
* 1x TNT

</td>
<td><img height="100" alt="image" src="https://github.com/user-attachments/assets/fbc1dad8-6518-415e-903b-a7c1903bf49b" /></td>
</tr></table>

> [!NOTE]
> After some balancing adjustments, you only need **Purple Dye**, a **Hopper** and one **TNT**.

---

> [!NOTE]
> **Use smart hoppers sparingly.** 
> They do extra checks and copies per item.