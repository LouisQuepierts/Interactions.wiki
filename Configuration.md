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
## Overview
**The basic data types in the config are divided into the following three types:**  
- [String](#string)
- [Number](#number)
- [Boolean](#boolean)

When you use command `/its action <Name>` or `/its condition <Name>` to inquire the entry structure, the data type will show before branches.  

**Example**:  `/its action GiveItem`
``` yml
action_GiveItem:
  itemStack:
    item: STRING
    amount: NUMBER
```

## Detail
- ### String
  There are not too many restrictions.   
  If there is a usage error or a special type of restriction,   
  it will be prompted with yellow text in the console after reload.

- ### Number
  Type Number is consists of `float`, `double`, `integer`, and `long`.  

  **In the absence of sub-type symbol**:  
  - The number with decimal point will casting to `double`.
  - The number without decimal point will casting to `integer`.

  **Sub-type symbols**: 
  - `f` represented `float`
  - `d` represented `double`
  - `i` represented `integer`
  - `l` represented `long`

  **Example**:  
  ``` yml
  double: 1.0d
  float: 1.0f
  integer: 1i
  long: 1l
  ```

- ### Boolean
  Just `true` or `false`.