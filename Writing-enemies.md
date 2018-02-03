### Abstract

Enemies, and other Mobiles OBjects (MOBs) such as NPCs are a bit different than maps or static objects like destructibles. Since their behaviour relies heavily on randomness or one-time decision making. Their behaviour is simulated **asymmetrically**. Only one client is chosen to be enemy **master** and other clients get only remote puppets called **slaves** whose movement and actions are synchronised with the master. In turn slaves **notify** master when they get hurt.

### Enemy script template

```lua
-- TODO
```
### Example

```lua
-- TODO
```