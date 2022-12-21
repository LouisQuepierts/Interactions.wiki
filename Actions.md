# Overview
- [ApplyDamage](#applydamage)
- [BlockDrop](#blockdrop)
- [DamageManipulate](#damagemanipulate)
  - [AttackDamageManipulate](#attackdamagemanipulate)
  - [RecieveDamageManipulate](#recievedamagemanipulate)
- [DurabilityManipulate](#recievedamagemanipulate)
- [FoodLevelManipulate](#foodlevelmanipulate)
- [GiveItem](#giveitem)
- [GivePlayerEffects](#giveplayereffects)
- [RemovePlayerEffects](#removeplayereffects)
- [VarManipulate](#varmanipulate)
- [VarNumberManipulate](#varnumbermanipulate)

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
- ## FoodLevelManipulate
- ## GiveItem
- ## GivePlayerEffects
- ## RemovePlayerEffects
- ## VarManipulate
- ## VarNumberManipulate