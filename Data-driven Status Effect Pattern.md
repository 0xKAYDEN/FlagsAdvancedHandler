# Data-Driven Status Effect Pattern (Tick-Based)

## Overview

This document describes a **Data-Driven, Tick-Based Status Effect Pattern** commonly used in MMORPG and real-time game servers.

The core idea is to represent temporary effects (Buffs / Debuffs / States) as **data**, not hard-coded logic. Each effect defines:

* How it is identified
* When it started
* How long it lasts
* What happens when it expires

The game loop only *interprets* this data every tick.

---

## Why This Pattern?

Traditional implementations rely heavily on `if / else` or `switch` statements:

```csharp
if (player.HasCyclone)
{
    if (now > cycloneStart + 20)
        RemoveCyclone();
}
```

This approach becomes unmaintainable as the number of effects grows.

This pattern solves that by:

* Removing condition-heavy logic
* Making effects easy to add or modify
* Improving readability and scalability
* Enabling high-performance server logic

---

## Pattern Classification

This technique can be described as:

* **Data-Driven Design**
* **Table-Driven Programming**
* **Behavioral Design Pattern**
* **Functional Strategy Pattern**
* **Tick-Based Effect System**

Although not a classic GoF pattern, it is widely used in modern game engines and MMORPG servers.

---

## Core Concept

Each effect is described using a simple immutable data structure:

```csharp
record ExpiringEffect(
    ulong Flag,
    Func<GameClient, Time32> GetStamp,
    Action<GameClient> OnExpire,
    int DurationSeconds
);
```

### Field Explanation

| Field             | Description                                           |
| ----------------- | ----------------------------------------------------- |
| `Flag`            | Identifies whether the effect is active on the entity |
| `GetStamp`        | Returns the timestamp when the effect started         |
| `OnExpire`        | Logic executed when the effect expires                |
| `DurationSeconds` | Effect lifetime in seconds                            |

---

## Effect Table (Data Definition)

All effects are declared in a single table:

```csharp
static readonly ExpiringEffect[] Effects =
{
    new(
        Flags.Cyclone,
        c => c.CycloneStamp,
        c => c.Entity.RemoveFlag(Flags.Cyclone),
        20
    ),

    new(
        Flags.Superman,
        c => c.SupermanStamp,
        c => c.Entity.RemoveFlag(Flags.Superman),
        30
    )
};
```

Adding a new effect requires **no changes** to the tick logic.

---

## Tick Processing Logic

This logic is executed periodically by the server loop:

```csharp
void TickPlayerEffects(GameClient client, Time32 now)
{
    foreach (var effect in Effects)
    {
        if (client.Entity.ContainsFlag(effect.Flag) &&
            now > effect.GetStamp(client).AddSeconds(effect.DurationSeconds))
        {
            effect.OnExpire(client);
        }
    }
}
```

### What Happens Each Tick?

1. Iterate over all defined effects
2. Check if the player has the effect
3. Compare current time with expiration time
4. Execute expiration logic if needed

---

## Applying an Effect

Effects are activated by setting the flag and timestamp:

```csharp
void ActivateCyclone(GameClient client)
{
    client.Entity.AddFlag(Flags.Cyclone);
    client.CycloneStamp = Time32.Now;
}
```

No additional logic is required elsewhere.

---

## Advantages

* **Highly Scalable** – hundreds of effects without code complexity
* **Low Allocation** – no per-effect objects
* **Data-Oriented** – ideal for high-tick servers
* **Easy Maintenance** – behavior defined in one place
* **MMORPG Proven** – used in real production servers

---

## Common Extensions

This pattern can be extended to support:

* `OnApply` callbacks
* `OnTick` (Damage over Time)
* Stackable effects
* Scriptable effects (JSON / DB-driven)
* ECS-based architectures

---

## When to Use This Pattern

✔ MMORPG servers
✔ Real-time multiplayer games
✔ Skill and buff systems
✔ Anti-cheat timers
✔ Cooldown and state tracking

---

## Summary

This pattern replaces hard-coded logic with a **declarative, data-driven approach**. It enables clean, scalable, and performant handling of temporary effects in modern game servers.

It is a practical example of how functional programming concepts enhance traditional OOP designs in high-performance systems.


