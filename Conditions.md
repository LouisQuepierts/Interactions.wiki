# Overview
- [Biome](#biome)
- [Block](#block)
  - [PlayerBlock](#playerblock)
  - [TargetBlock](#targetblock)
- [BreakBlock](#breakblock)
- [Chance](#chance)
- [ContainsItem](#containsitem)
- [Damage](#damage)
  - [AttackDamage](#attackdamage)
  - [ReceiveDamage](#recievedamage)
- [Effects](#effects)
  - [PlayerEffects](#playereffects)
  - [TargetEffects](#targeteffects)
- [EffectsInfo](#effectsinfo)
  - [PlayerEffectsInfo](#playereffectsinfo)
  - [TargetEffectsInfo](#targeteffectsinfo)
- [EntityType](#entitytype)
  - [AttackerEntityType](#attackerentitytype)
  - [TargetEntityType](#targetentitytype)
- [Health](#health)
  - [PlayerHealth](#playerhealth)
  - [TargetHealth](#targethealth)
- [Interact](#interact)
- [OR](#or)
- [RidingEntityType](#ridingentitytype)
  - [AttackerRidingEntityType](#attackerridingentitytype)
  - [PlayerRidingEntityType](#playerridingentitytype)
  - [TargetRidingEntityType](#targetridingentitytype)
- [TimeDelta](#timedelta)
- [Var](#var)
- [VarBoolean](#varboolean)
- [VarString](#varstring)
- [WorldName](#worldname)

---

- ## Extra Info
  If you want to get the inverse result of one condition, you can add an exclamation point before the name of the condition.

  **Example:**
  ``` yml
  !Interact:
    interactionAction: LEFT_CLICK_BLOCK
    block: BED_ROCK
    blockFace: DOWN
  ```

  About arrays, now is unavailable. We will try to deal with that in future.

---

- ## Biome  
  **Description**:  
  Whether the offset position is the specified biome.

  **Branches**:  
  - `biome: <String>` - Biome Name.  
  - `vector:` - Offset Position.
    - `x: <Number>`  
    - `y: <Number>`  
    - `z: <Number>`  
  
  **Example**:  
  ``` yml
  Biome:
    biome: OCEAN
    vector:
      x: 3
      y: 0
      z: 6
  ```

- ## Block  
  - #### PlayerBlock
  - #### TargetBlock
  **Description**:  
  Whether the block in the offset position is the specified type.

  **Branches**:  
  - `block: <String>` - Block Type.
  - `vector:` - Offset Position.
    - `x: <Number>`  
    - `y: <Number>`  
    - `z: <Number>`  
  
  **Example**:  
  ``` yml
  Block:
    block: GRAVEL
    vector:
      x: 0
      y: -1
      z: 0
  ```

- ## BreakBlock  
  **Description**:  
  Whether the block destroyed by the player is the specified type.

  **Branches**:  
  - `block: <String>` - The block type.
  
  **Example**:  
  ``` yml
  BreakBlock:
    block: STONE
  ```

- ## Chance  
  **Description**:  
  Set the possibility the action will execute.
  1.0 is 100%.

  **Branches**:  
  - `chance: <Number<Double|Float>>` - The possibility the action will execute.
  
  **Example**:  
  ``` yml
  Chance:
    chance: 0.6f
  ```

- ## ContainsItem  
  **Description**:  
  Whether the items in specified slot in player's inventory is the specified type.

  **Branches**:  
  - `slot: <String>` - The slot will detect.
  - `item: <String>` - Item type.
  
  **Example**:  
  ``` yml
  ContainsItem:
    slot: HAND
    item: IRON_SWORD
  ```

- ## Damage  
  - #### AttackDamage
  - #### RecieveDamage
  **Description**:  
  Did damage at or below a certain threshold and matches the specified type.

  **Branches**:  
  - `threshold:`  
    - `amount: <Number>` - The threshold.
    - `smaller: <Boolean>` - Should smaller than the threshold or not.
    - `equal: <Boolean>` - Should equals to the number. (x >= 0 or x <= 0)
  - `damageCause: <String>` - Damage cause.
  
  **Example**:  
  ``` yml
  AttackDamage:
    threshold:
      amount: 2.0d
      smaller: false
      equal: false
    damageCause: ENTITY_ATTACK

  RevieveDamage:
    threshold:
      amount: 5.0d
      smaller: false
      equal: false
    damageCause: ENTITY_ATTACK
  ```

- ## Effects  
  - #### PlayerEffects
  - #### TargetEffects
  **Description**:  
  Whether has specified effects.

  **Branches**:  
  - `effectType: <String>` - The effect type.
  
  **Example**:  
  ``` yml
  PlayerEffects:
    effectType_A: SPPED
    effectType_B: JUMP

  TargetEffects:
  effectType_A: POISION
  effectType_B: BLINDNESS
  ```

- ## EffectsInfo  
  - #### PlayerEffectsInfo
  - #### TargetEffectsInfo
  **Description**:  
  Whether has specified effects and at or below a certain threshold

  **Branches**:  
  - `effectInfo:`  
    - `effectType: <String>` - Effect type
      - `amplifierThreshold:` - Effect level
        - `amount: <Number<Integer>>` - Level
        - `smaller: <Boolean>` - Should smaller than the threshold or not.
        - `equal: <Boolean>` - Should equals to the number. (x >= 0 or x <= 0)
      - `durationThreshold:` - Effect duration
        - `amount: <Number<Integer>>` - Time (Ticks)
        - `smaller: <Boolean>` - Should smaller than the threshold or not.
        - `equal: <Boolean>` - Should equals to the number. (x >= 0 or x <= 0)
  
  **Example**:  
  ``` yml
  PlayerEffectsInfo:
    effectInfo_A:
      effectType: JUMP
      amplifierThreshold:
        amount: 1i
        smaller: false
        equal: true
      durationThreshold:
        amount: 80i
        smaller: true
        equal: true
    effectInfo_B:
      ...

  TargetEffectsInfo:
    effectInfo_A:
      effectType: BLINDNESS
      amplifierThreshold:
        amount: 0i
        smaller: false
        equal: true
      durationThreshold:
        amount: 80i
        smaller: true
        equal: true
    effectInfo_B:
      ...
  ```

- ## EntityType  
  - #### AttackerEntityType
  - #### TargetEntityType
  **Description**:  
  Whether the entity is the specified type

  **Branches**:  
  - `entityType: <String>` - Entity type name.
  
  **Example**:  
  ``` yml
  AttackerEntityType:
    entityType: ZOMBIE
  
  TargetEntityType:
    entityType: CREEPER
  ```

- ## Health  
  - #### PlayerHealth
  - #### TargetHealth
  **Description**:  
  Whether the health at or below a certain threshold

  **Branches**:  
  - `threshold:`  
    - `amount: <Number>` - Health threshold
    - `smaller: <Boolean>` - Should smaller than the threshold or not.
    - `equal: <Boolean>` - Should equals to the number. (x >= 0 or x <= 0)
  - `compare: <Boolean>` - If true, only compare the value and amount.
  
  **Example**:  
  ``` yml
  PlayerHealth:
    threshold:
      amount: 2.5d
      smaller: false
      equal: true
    
  TargetHealth:
    threshold:
      amount: 2.5d
      smaller: false
      equal: true
  ```

- ## Interact  
  **Description**:  
  When player interact with a block

  **Branches**:  
  - `interactionAction: <String>` - The way interacts.
  - `block: <String>` - Block type that interacted.
  - `blockFace: <String>` - The face of the Block that interacted.
  
  **Example**:  
  ``` yml
  Interact:
    interactionAction: LEFT_CLICK_BLOCK
    block: DIAMOND_BLOCK
    blockFace: UP
  ```

- ## OR  
  **Description**:  
  Meet any condition.

  **Branches**:  
  - `conditions: <CONDITION>` - The conditions.
  **Example**:  
  ``` yml
  OR:
    conditions:
      Condition_A:
        xxx: xxx
      Condition_B:
        yyy: yyy
  ```

- ## RidingEntityType  
  - #### AttackerRidingEntityType
  - #### PlayerRidingEntityType
  - #### TargetRidingEntityType
  **Description**:  
  Whether the entity being ridden is the specified type

  **Branches**:  
  - `entityType: <String>` - The type of the entity being ridden.
  
  **Example**:  
  ``` yml
  AttackerRidingEntityType:
    entityType: HORSE

  PlayerRidingEntityType:
    entityType: HORSE

  TargetRidingEntityType:
    entityType: HORSE
  ```

- ## TimeDelta  
  **Description**:  
  Whether the time since the last time the Action was triggered at or below a certain threshold.

  **Branches**:  
  - `name: <String>` - Namespace of the timer.
  - `threshold:`  
    - `amount: <Number>` - Time amount. (Ticks)
    - `smaller: <Boolean>` - Should smaller than the threshold or not.
    - `equal: <Boolean>` - Should equals to the number. (x >= 0 or x <= 0)
  
  **Example**:  
  ``` yml
  TimeDelta:
    name: Timer
    threshold:
      amount: 200l
      smaller: false
      equal: true
  ```

- ## Var  
  **Description**:  
  Whether the specified var's value is matches the specified value
  NOT suggest using it.

  **Branches**:  
  - `varData:`  
    - `name: <String>` - Var Name.
    - `global: <Boolean>` - Is it a global Var.
  - `value: <String>` - Value you want the var matches.
  
  **Example**:  
  ``` yml
  Var:
    varData:
      name: VarName
      global: false
    var: value
  ```

- ## VarBoolean  
  **Description**:  
  Whether the specified Boolean var is matches the specified value.

  **Branches**:  
  - `varData:`  
    - `name: <String>` - Var Name.
    - `global: <Boolean>` - Is it a global Var.
  - `value: <String>` - Boolean value you want to matches. (It will be fix in next version)
  
  **Example**:  
  ``` yml
  VarBoolean:
    varData:
      name: BooleanVarName
      global: true
    var: (true / false)
  ```

- ## VarString  
  **Description**:  
  Whether the specified string var is matches the specified value

  **Branches**:  
  - `varData:`  
    - `name: <String>` - Var Name.
    - `global: <Boolean>` - Is it a global Var.
  - `value: <String>` - Value you want the var matches.
  
  **Example**:  
  ``` yml
  VarString:
    varData:
      name: StringVarName
      global: false
    var: value
  ```

- ## WorldName  
  **Description**:  
  Whether the player's world is the specified name

  **Branches**:  
  - `name: <String>` - World name.
  
  **Example**:  
  ``` yml
  WorldName:
    name: name
  ```

