# Path
**All configuration files need to be in the following paths:**  
`server/plugins/Interactions/config/.`

---

# Config Structure
**Each config needs to contain at least one of the following sections:**
- announcements
- actions

**Example:** 
``` yml
announcements:
  vars:
    global:
      VarName_1:
        type: STRING
        defualt: value
    personal:
      VarName_2:
        type: NUMBER
        defualt: 2.0d
actions:
  Action_1:
    key_1: value
    conditions:
      Condition_A:
        key_2: value
  Action_2:
    key_1: value
    conditions:
      Condition_A:
        key_2: value
      Condition_B:
        key_3: value
```

---

# Basic Data Types
**The basic data types in the config are divided into the following three types:**  
- String
- Number
- Boolean

When you use command `/its action <Name>` or `/its condition <Name>` to inquire the entry structure, the data type will show before branches.  

**Example**:  `/its action GiveItem`
``` yml
action_GiveItem:
  itemStack:
    item: STRING
    amount: NUMBER
```

---

# Actions
## Overview
- [ApplyDamage](https://github.com/LouisQuepierts/Interactions/wiki/Configuration#applydamage)
- BlockDrop
- AttackDamageManipulate
- RecieveDamageManipulate
- DurabilityManipulate
- PlayerFoodLevelManipulate
- TargetFoodLevelManipulate
- GiveItem
- GivePlayerEffects
- RemovePlayerEffects
- VarManipulate
- VarNumberManipulate

## Detail
### ApplyDamage
### BlockDrop
### AttackDamageManipulate
### RecieveDamageManipulate
### DurabilityManipulate
### PlayerFoodLevelManipulate
### TargetFoodLevelManipulate
### GiveItem
### GivePlayerEffects
### RemovePlayerEffects
### VarManipulate
### VarNumberManipulate