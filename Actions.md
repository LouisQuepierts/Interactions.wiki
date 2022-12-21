# Overview
- [ApplyDamage](#applydamage)
- [BlockDrop](#blockdrop)
- [DamageManipulate](#damagemanipulate)
  - [AttackDamageManipulate](#attackdamagemanipulate)
  - [RecieveDamageManipulate](#recievedamagemanipulate)
- [DurabilityManipulate](#recievedamagemanipulate)
- [FoodLevelManipulate](#foodlevelmanipulate)
  - [PlayerFoodLevelManipulate](#playerfoodlevelmanipulate)
  - [TargetFoodLevelManipulate](#targetfoodlevelmanipulate)
- [GiveItem](#giveitem)
- [GivePlayerEffects](#giveplayereffects)
- [RemovePlayerEffects](#removeplayereffects)
- [VarManipulate](#varmanipulate)
- [VarNumberManipulate](#varNumbermanipulate)

---

- ## ApplyDamage
  **Description**:  
  Apply the player the specified amount of damage.

  **Branches**:  
  - `amount: <Number>` - Amount that will be apply.
  - `percentage: <Boolean>` - Should base on the maximum health or not.
  - `damageCause: <String>` - Damage Cause :)

  **Example**:  
  ``` yml
  ApplyDamage:
    amount: 1.0d
    percentage: false
    damageCause: ENTITY_ATTACK
  ```
- ## BlockDrop
  **Description**:  
  Drop an/some item when block break by player.  

  **Branches**:  
  - `itemStack:`
    - `item: <String>` - The type of item in ItemStack.
    - `amount: <Number<Integer>>` - Amount that item will drop.
  - `isSet: <Boolean>` - Should the original item dropped by the block be replaced or not.

  **Example**:  
  ``` yml
  BlockDrop:
    itemStack:
      item: STONE
      amount: 2i
    isSet: false
  ```

- ## DamageManipulate
  - #### AttackDamageManipulate
  - #### RecieveDamageManipulate
  **Description**:  
  Add amount to result damage. 

  **Branches**:  
  - `amount: <Number>` - Amount that will be add.
  - `percentage: <Boolean>` - Should base on the damage

  **Example:**  
  ``` yml
  AttackDamageManipulate:
    amount: 1.0d
    percentage: false

  RecieveDamageManipulate:
    amount: 1.0d
    percentage: false
  ```

- ## DurabilityManipulate  
  **Description**:  
  Damages item in specified slot in player.

  **Branches**:  
  - `slot: <String>` - Slot the item in.
  - `amount: <Number>` - Amount will be subtract.
  - `percentage: <Boolean>` - Should base on the maximum durability of the item.
  
  **Example**:  
  ``` yml
  DurabilityManipulate:
    slot: HAND
    amount: 4.0d
    isSet: false
  ```
- ## FoodLevelManipulate  
  - #### PlayerFoodLevelManipulate
  - #### TargetFoodLevelManipulate
  **Description**:  
  Add amount to food level.

  **Branches**:  
  - `amount: <Number<Interger>>` - Amount will add.
  
  **Example**:  
  ``` yml
  PlayerFoodLevelManipulate:
  amount: 2i
  
  TargetFoodLevelManipulate:
  amount: 6i
  ```
- ## GiveItem  
  **Description**:  
  # Give item to a player.

  **Branches**:  
  - `itemStack:`  
    - `item: <String>` - The type of the item will give.
    - `amount: <Number<Integer>>` - The amount of item will give.
  
  **Example**:  
  ``` yml
  GiveItem:
    itemStack:
      item: DIAMOND
      amount: 4i
  ```

- ## GivePlayerEffects  
  **Description**:  
  Give effects to a player.
  You can give more than one kind of effect to the player.

  **Branches**:  
  - `potion:`  
    - `effectType: <String>` - Effect type will give.
    - `amplifier: <Number>` - The level of the effect will give.
    - `duration: <Number>` - The duration of the effect will give.
  
  **Example**:  
  ``` yml
  GivePlayerEffects:
    potion_A:
      effectType: SPEED
      amplifier: 2i
      duration: 60i
    potion_B:
      effectType: JUMP
      amplifier: 1i
      duration: 100i
  ```
- ## RemovePlayerEffects  
  **Description**:  
  Remove effects from a player.
  You can remove more than one kind of effect from player.

  **Branches**:  
  - `effectType: <String>` - Effect type will remove.
  
  **Example**:  
  ``` yml
  RemovePlayerEffects:
    effectType_A: POISION
    effectType_B: BLINDNESS
  ```
- ## VarManipulate  
  **Description**:  
  Set value for a var

  **Branches**:  
  - `varData:`  
    - `name: <String>` - Name of Var selected.
    - `global: <Boolean>` - Is global Var.
  - `var: <String>` - Value will set to the Var. (It will be renamed to "value" in next version)
  
  **Example**:  
  ``` yml
  VarManipulate:
    varData:
      name: StringVar
      global: false
    var: value
  ```

- ## VarNumberManipulate  
  **Description**:  
  Add amount to number var's value

  **Branches**:  
  - `varData:`  
    - `name: <String>` - Name of Var selected.
    - `global: <Boolean>` - Is global Var.
  - `amount: <Number>` - Amount will add to the Var.
  
  **Example**:  
  ``` yml
  VarNumberManipulate:
    varData:
      name: NumberVar
      global: true
    amount: -6i
  ```