# Aura

Technical Unreal Engine action RPG demo focused on building a scalable GAS-driven combat framework in C++.

## Overview

video link（動画リンクはこちら）:https://drive.google.com/file/d/1U8Pzw9jaagjPvDIiQGQrYl3sD9pvAALz/view?usp=drive_link

`Aura` is a top-down fantasy action RPG demo built as a gameplay systems project rather than a content-heavy game sample. The main goal is to show how a modern Unreal Engine combat character can be assembled around the Gameplay Ability System, with clean separation between abilities, attributes, input, AI, UI, and persistence.

This demo lets the player control a hero character in a combat loop: move through the world, target enemies, cast different types of abilities, apply damage and debuffs, gain experience, level up, unlock or upgrade skills, and preserve progression through a save/load flow. Enemies are driven by AI behaviors and participate in the same combat pipeline, so the project works as a compact end-to-end RPG framework instead of a single isolated mechanic.

<img width="2441" height="1088" alt="ad16f5f5-f1bc-4e35-bd59-5c17701660a7" src="https://github.com/user-attachments/assets/facb8a5f-f75a-4b38-9b15-26569bd6628b" />


The codebase is especially useful for studying how GAS can serve as the backbone of an ARPG:

- player and enemy combat both flow through a shared ability/attribute model
- gameplay tags are used as the language for inputs, slots, states, and effects
- combat math is moved into execution calculations and attribute logic
- progression systems connect XP, level growth, spell points, attribute points, and ability status
- the UI layer listens to gameplay state instead of owning gameplay logic
- save data preserves both player progression and world/map state

In practice, this means the demo is not just "a character with a few spells." It is closer to a small technical slice of an RPG architecture, covering the full path from input -> ability activation -> combat resolution -> feedback/UI -> persistence.

This project combines:

- Gameplay Ability System for combat, attributes, cooldowns, debuffs, and progression
- Enhanced Input for tag-driven ability input binding
- AI behavior trees for enemy decision making
- Niagara for combat and passive ability VFX
- MVVM-based UI for load screen and gameplay widgets
- SaveGame-based persistence for player state, abilities, and world state

## Engine / Modules

- Engine: Unreal Engine `5.6` (`Aura_Learn.uproject`)
- Language: `C++`
- Key modules:
  - `GameplayAbilities`
  - `GameplayTags`
  - `GameplayTasks`
  - `EnhancedInput`
  - `AIModule`
  - `NavigationSystem`
  - `Niagara`
  - `UMG`
  - `ModelViewViewModel`
  - `MotionWarping`

## Core Technical Highlights

### 1. GAS-Centric Architecture

- Custom `UAuraAbilitySystemComponent` manages:
  - startup abilities
  - passive abilities
  - ability slot/equip flow
  - attribute/spell point spending
  - input tag dispatch
  - replicated client/server ability state updates
- Custom `UAuraAttributeSet` defines:
  - primary attributes
  - vital attributes
  - secondary combat stats
  - elemental/physical resistances
- Custom execution and calculation classes:
  - `UExecCalc_Damage`
  - `UMMC_MaxHealth`
  - `UMMC_MaxMana`

### 2. Tag-Driven Gameplay

- Centralized gameplay tags are used for:
  - abilities
  - input slots
  - status/state transitions
  - damage/debuff categories
- This keeps combat logic, UI state, and input routing loosely coupled.

### 3. Network-Aware RPG Systems

- Ability upgrades and equip operations use server RPCs
- Passive effect visuals use multicast updates
- Attributes are replicated with `OnRep_*` handlers
- GAS owner/avatar setup follows multiplayer-safe patterns through `PlayerState` and character ownership

### 4. Combat and Character Progression

- Ability classes include projectile, beam, summon, melee, passive, and AoE-style spells
- Damage pipeline supports:
  - armor / penetration
  - crit / crit resistance
  - block
  - resistance-based mitigation
  - debuff application
- Player progression includes:
  - XP and level growth
  - attribute points
  - spell points
  - ability unlock / equip / upgrade flow

### 5. Input, Movement, and Targeting

- `AAuraPlayerController` combines:
  - Enhanced Input
  - click-to-move / autorun
  - cursor trace targeting
  - world interaction highlighting
  - damage text presentation
  - magic circle targeting feedback

### 6. AI and Encounter Logic

- Enemy logic uses:
  - custom AI controller
  - behavior tree integration
  - attack task
  - nearest-player service
- Spawn flow is supported through enemy spawn point / spawn volume actors.

### 7. UI and Save/Load Flow

- HUD/widget controller pattern separates UI data from presentation
- MVVM is used for the load screen flow
- Save system persists:
  - player stats
  - learned/equipped abilities
  - current map / spawn tag
  - serialized world actor state
