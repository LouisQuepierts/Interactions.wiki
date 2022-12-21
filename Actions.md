# Overview
- [ApplyDamage](#applydamage)
- [BlockDrop](#blockdrop)
- [AttackDamageManipulate](#attackdamagemanipulate)
- [RecieveDamageManipulate](#recievedamagemanipulate)
- [DurabilityManipulate](#recievedamagemanipulate)
- [PlayerFoodLevelManipulate](#playerfoodlevelmanipulate)
- [TargetFoodLevelManipulate](#targetfoodlevelmanipulate)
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

- ## AttackDamageManipulate
- ## RecieveDamageManipulate
- ## DurabilityManipulate
- ## PlayerFoodLevelManipulate
- ## TargetFoodLevelManipulate
- ## GiveItem
- ## GivePlayerEffects
- ## RemovePlayerEffects
- ## VarManipulate
- ## VarNumberManipulate