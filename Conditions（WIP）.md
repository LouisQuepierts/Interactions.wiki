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
  
  ```

- ## BreakBlock  
  **Description**:  
  

  **Branches**:  
  - `block: <String>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## Chance  
  **Description**:  
  

  **Branches**:  
  - `chance: <Number>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## ContainsItem  
  **Description**:  
  

  **Branches**:  
  - `slot: <String>` - 
  - `item: <String>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## Damage  
  - #### AttackDamage
  - #### RecieveDamage
  **Description**:  
  

  **Branches**:  
  - `threshold:`  
    - `amount: <Number>` - 
    - `smaller: <Boolean>` - 
    - `equal: <Boolean>` - 
  - `damageCause: <String>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## Effects  
  - #### PlayerEffects
  - #### TargetEffects
  **Description**:  
  

  **Branches**:  
  - `effectType: <String>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## EffectsInfo  
  - #### PlayerEffectsInfo
  - #### TargetEffectsInfo
  **Description**:  
  

  **Branches**:  
  - `effectInfo:`  
  - `effectType: <String>` - 
    - `amplifierThreshold:`  
      - `amount: <Number>` - 
      - `smaller: <Boolean>` - 
      - `equal: <Boolean>` - 
    - `durationThreshold:`  
      - `amount: <Number>` - 
      - `smaller: <Boolean>` - 
      - `equal: <Boolean>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## EntityType  
  - #### AttackerEntityType
  - #### TargetEntityType
  **Description**:  
  

  **Branches**:  
  - `entityType: <String>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## Health  
  - #### PlayerHealth
  - #### TargetHealth
  **Description**:  
  

  **Branches**:  
  - `threshold:`  
    - `amount: <Number>` - 
    - `smaller: <Boolean>` - 
    - `equal: <Boolean>` - 
  - `compare: <Boolean>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## Interact  
  **Description**:  
  

  **Branches**:  
  - `interactionAction: <String>` - 
  - `block: <String>` - 
  - `blockFace: <String>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## OR  
  **Description**:  
  

  **Branches**:  
  
  **Example**:  
  ``` yml
  
  ```

- ## RidingEntityType  
  - #### AttackerRidingEntityType
  - #### PlayerRidingEntityType
  - #### TargetRidingEntityType
  **Description**:  
  

  **Branches**:  
  - `entityType: <String>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## TimeDelta  
  **Description**:  
  

  **Branches**:  
  - `name: <String>` - 
  - `threshold:`  
    - `amount: <Number>` - 
    - `smaller: <Boolean>` - 
    - `equal: <Boolean>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## Var  
  **Description**:  
  

  **Branches**:  
  - `varData:`  
    - `name: <String>` - 
    - `global: <Boolean>` - 
  - `value: <String>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## VarBoolean  
  **Description**:  
  

  **Branches**:  
  - `varData:`  
    - `name: <String>` - 
    - `global: <Boolean>` - 
  - `value: <String>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## VarString  
  **Description**:  
  

  **Branches**:  
  - `varData:`  
    - `name: <String>` - 
    - `global: <Boolean>` - 
  - `value: <String>` - 
  
  **Example**:  
  ``` yml
  
  ```

- ## WorldName  
  **Description**:  
  

  **Branches**:  
  - `name: <String>` - 
  
  **Example**:  
  ``` yml
  
  ```

