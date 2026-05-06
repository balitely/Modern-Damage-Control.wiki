# 医疗包 / Medical Kits

本页面介绍各类急救包和医疗包，它们能提供多种治疗效果的组合。  
This page covers various first aid kits and medical kits, which provide a combination of healing effects.

所有医疗包的使用方式均为**长按右键**（使用动画），松开后生效。  
All medical kits are used by **holding right-click** (use animation) and releasing to apply the effect.

> 医疗包通常具有耐久度，每次使用消耗 1 点耐久。部分医疗包在使用时还会额外消耗耐久以触发特定的治疗效果（如止血、清创等）。  
> Medical kits typically have durability, consuming 1 durability per use. Some kits may consume additional durability when triggering specific effects (e.g., stopping bleeding, debridement).

---

## 📋 物品列表 / Item List

### 1. 强生全用途急救包 / Johnson First Aid Kit (`johnson_first_aid_kit`)

- **用途 / Purpose**：基础急救包，治疗轻微出血或感染。  
  Basic first aid kit, treats minor bleeding or infection.
- **使用时间 / Use Duration**：100 tick（5 秒）。  
  100 ticks (5 seconds).
- **效果 / Effect**：
  - 恢复 2 点生命值（1 颗心）。  
    Restores 2 health (1 heart).
  - 优先治疗效果（按顺序检测并治疗第一个匹配的）：  
    Prioritized treatment (checks in order, treats the first match):
      1. 治疗**轻微出血** / Treats **Minor Bleeding**
      2. 治疗**感染**（仅当安装 Spore 模组时，清除 `spore:mycelium_ef` 效果）  
         Treats **Infection** (if Spore mod is installed, removes `spore:mycelium_ef`)
- **耐久 / Durability**：10 点耐久，每次使用消耗 1 点耐久。  
  10 durability, consumes 1 per use.
- **特殊机制 / Special**：如果触发了治疗效果，会额外消耗 1 点耐久（即每次有效治疗共消耗 2 点耐久）。  
  If a treatment effect is triggered, an additional 1 durability is consumed (total 2 per effective use).
- **修复 / Repair**：无法修复。  
  Unrepairable.

---

### 2. 冒险医疗山地背包客急救包 / Adventure Medical Kit (`adventure_medical_kit`)

- **用途 / Purpose**：治疗大出血或轻微出血。  
  Treats major or minor bleeding.
- **使用时间 / Use Duration**：100 tick（5 秒）。  
  100 ticks (5 seconds).
- **效果 / Effect**：
  - 恢复 3 点生命值（1.5 颗心）。  
    Restores 3 health (1.5 hearts).
  - 优先治疗效果：  
    Prioritized treatment:
      1. 治疗**大出血** / Treats **Major Bleeding**
      2. 治疗**轻微出血** / Treats **Minor Bleeding**
- **耐久 / Durability**：8 点耐久，每次使用消耗 1 点耐久。  
  8 durability, consumes 1 per use.
- **特殊机制 / Special**：触发治疗效果时额外消耗 1 点耐久。  
  Triggering a treatment consumes an additional 1 durability.
- **修复 / Repair**：无法修复。  
  Unrepairable.

---

### 3. My Medic 个人急救包专业版 / My Medic Pro Kit (`my_medic_pro_kit`)

- **用途 / Purpose**：提供止痛效果，并治疗大出血、轻微出血或感染。  
  Provides pain suppression, and treats major bleeding, minor bleeding, or infection.
- **使用时间 / Use Duration**：120 tick（6 秒）。  
  120 ticks (6 seconds).
- **效果 / Effect**：
  - 恢复 2 点生命值（1 颗心）。  
    Restores 2 health (1 heart).
  - 给予 **止痛（Pain Suppression）** 效果，持续 120 秒。  
    Applies **Pain Suppression** for 120 seconds.
  - 优先治疗效果（三选一）：  
    Prioritized treatment (one of the following):
      1. 治疗**大出血** / Treats **Major Bleeding**
      2. 治疗**轻微出血** / Treats **Minor Bleeding**
      3. 治疗**感染**（Spore 模组） / Treats **Infection** (Spore mod)
- **耐久 / Durability**：7 点耐久，每次使用消耗 1 点耐久。  
  7 durability, consumes 1 per use.
- **特殊机制 / Special**：触发治疗效果时额外消耗 1 点耐久。  
  Triggering a treatment consumes an additional 1 durability.
- **修复 / Repair**：无法修复。  
  Unrepairable.

---

### 4. Surviveware 小型急救包 / Surviveware Small Kit (`surviveware_small_kit`)

- **用途 / Purpose**：治疗轻微出血或感染。  
  Treats minor bleeding or infection.
- **使用时间 / Use Duration**：80 tick（4 秒）。  
  80 ticks (4 seconds).
- **效果 / Effect**：
  - 恢复 3 点生命值（1.5 颗心）。  
    Restores 3 health (1.5 hearts).
  - 优先治疗效果：  
    Prioritized treatment:
      1. 治疗**轻微出血** / Treats **Minor Bleeding**
      2. 治疗**感染**（Spore 模组） / Treats **Infection** (Spore mod)
- **耐久 / Durability**：6 点耐久，每次使用消耗 1 点耐久。  
  6 durability, consumes 1 per use.
- **特殊机制 / Special**：触发治疗效果时额外消耗 1 点耐久。  
  Triggering a treatment consumes an additional 1 durability.
- **修复 / Repair**：无法修复。  
  Unrepairable.

---

### 5. 北美救援快速反应包 执法版 / NAR Rapid Response Kit (`nar_rapid_response_kit`)

- **用途 / Purpose**：高级救援包，提供止痛效果，并治疗大出血、轻微出血或一处严重创伤。  
  Advanced rescue kit, provides pain suppression, and treats major bleeding, minor bleeding, or one severe trauma.
- **使用时间 / Use Duration**：140 tick（7 秒）。  
  140 ticks (7 seconds).
- **效果 / Effect**：
  - 恢复 4 点生命值（2 颗心）。  
    Restores 4 health (2 hearts).
  - 给予 **止痛（Pain Suppression）** 效果，持续 120 秒。  
    Applies **Pain Suppression** for 120 seconds.
  - 优先治疗效果（按顺序检测第一个匹配的）：  
    Prioritized treatment (checks in order, treats the first match):
      1. 治疗**大出血** / Treats **Major Bleeding**
      2. 治疗**轻微出血** / Treats **Minor Bleeding**
      3. 治疗一处**严重创伤**（任意部位：左臂、右臂、左腿、右腿、胃部）  
         Treats one **Severe Trauma** (any part: left arm, right arm, left leg, right leg, stomach)
- **耐久 / Durability**：7 点耐久，每次使用消耗 1 点耐久。  
  7 durability, consumes 1 per use.
- **特殊机制 / Special**：触发治疗效果时额外消耗 1 点耐久。  
  Triggering a treatment consumes an additional 1 durability.
- **修复 / Repair**：无法修复。  
  Unrepairable.

---

### 6. 北美救援 M-FAK 止血套装 / NAR M-FAK Kit (`nar_mfak_kit`)

- **用途 / Purpose**：止血套装，治疗大出血、轻微出血或一处严重创伤（无止痛效果）。  
  Hemorrhage control kit, treats major bleeding, minor bleeding, or one severe trauma (no pain suppression).
- **使用时间 / Use Duration**：140 tick（7 秒）。  
  140 ticks (7 seconds).
- **效果 / Effect**：
  - 恢复 4 点生命值（2 颗心）。  
    Restores 4 health (2 hearts).
  - 优先治疗效果（同 NAR Rapid Response Kit，但不包含止痛）：  
    Prioritized treatment (same as NAR Rapid Response Kit, but without pain suppression):
      1. 治疗**大出血** / Treats **Major Bleeding**
      2. 治疗**轻微出血** / Treats **Minor Bleeding**
      3. 治疗一处**严重创伤** / Treats one **Severe Trauma**
- **耐久 / Durability**：10 点耐久，每次使用消耗 1 点耐久。  
  10 durability, consumes 1 per use.
- **特殊机制 / Special**：触发治疗效果时额外消耗 1 点耐久。  
  Triggering a treatment consumes an additional 1 durability.
- **修复 / Repair**：无法修复。  
  Unrepairable.

---

## 说明 / Notes

- **治疗效果硬编码**：所有医疗包的恢复量、止痛持续时间、可治疗的伤病类型均为硬编码，无法通过配置文件修改。如需调整，请使用 KubeJS 或修改源代码。  
  Healing amounts, pain suppression duration, and treatable injuries are hardcoded. Use KubeJS or source code changes to adjust.
- **耐久消耗机制**：每次使用医疗包固定消耗 1 点耐久；如果成功触发任一治疗效果，则**额外再消耗 1 点耐久**（即每次有效治疗共消耗 2 点耐久）。  
  Each use consumes 1 durability; if any treatment effect is triggered, an additional 1 durability is consumed (total 2 per effective use).
- **治疗优先级**：医疗包按表格列出的顺序检测伤病状态，仅治疗第一个匹配的伤病。因此，如果玩家同时存在大出血和轻微出血，大部分医疗包会优先治疗大出血（除非医疗包不支持大出血）。  
  Kits check for injuries in the order listed in the table and treat only the first match. For example, if a player has both major and minor bleeding, most kits will treat major bleeding first.
- **感染治疗**：仅当安装 **Spore** 模组时，感染治疗效果才会生效（清除 `spore:mycelium_ef` 效果）。  
  Infection treatment only works if **Spore** mod is installed (clears `spore:mycelium_ef`).

---
