# 输液物品 / IV Fluids

本页面介绍各类静脉输液物品，用于快速恢复生命值并提供其他辅助效果。  
This page covers various IV fluid items used for rapid health restoration and additional supportive effects.

所有输液物品的使用方式均为**长按右键**（使用动画），松开后生效。  
All IV fluid items are used by **holding right-click** (use animation) and releasing to apply the effect.

> **治疗量说明 / Healing Note**：  
> 输液物品会给予 **输液（IV Fluid）** 效果，该效果每秒恢复一次生命值。基础恢复量 = `(效果等级 + 1) × ivFluidHealMultiplier`（结果至少为 1）。  
> IV fluid items apply the **IV Fluid** effect, which heals once per second. Base heal amount = `(amplifier + 1) × ivFluidHealMultiplier` (minimum 1).  
> `ivFluidHealMultiplier` 可在 Cloth Config 中调整（默认 1.0）。  
> `ivFluidHealMultiplier` can be adjusted in Cloth Config (default 1.0).

---

## 物品列表 / Item List

### 1. Baxter 0.9% 氯化钠输液袋 / Saline IV 500ml (`saline_iv_500ml`)

- **用途 / Purpose**：缓慢恢复生命值。  
  Slowly restores health.
- **使用时间 / Use Duration**：80 tick（4 秒）。  
  80 ticks (4 seconds).
- **效果 / Effect**：给予 **输液（IV Fluid）** 效果，持续 15 秒，等级 0（每秒恢复 1 点生命值）。  
  Applies **IV Fluid** for 15 seconds, amplifier 0 (heals 1 health per second).
- **总治疗量 / Total Healing**：15 点生命值（7.5 颗心）。  
  15 health (7.5 hearts).
- **特殊效果 / Special Effects**：无。  
  None.
- **消耗 / Consumption**：使用后物品直接消失。  
  Item is consumed after use.
- **堆叠 / Stacking**：最大堆叠 16 个。  
  Max stack size 16.

---

### 2. 林格氏液输液袋 / Ringer's Solution IV (`ringers_iv_500ml`)

- **用途 / Purpose**：比生理盐水更持久的生命恢复。  
  Longer-lasting health restoration than saline.
- **使用时间 / Use Duration**：80 tick（4 秒）。  
  80 ticks (4 seconds).
- **效果 / Effect**：给予 **输液（IV Fluid）** 效果，持续 20 秒，等级 0（每秒恢复 1 点生命值）。  
  Applies **IV Fluid** for 20 seconds, amplifier 0 (heals 1 health per second).
- **总治疗量 / Total Healing**：20 点生命值（10 颗心）。  
  20 health (10 hearts).
- **特殊效果 / Special Effects**：无。  
  None.
- **消耗 / Consumption**：使用后物品直接消失。  
  Item is consumed after use.
- **堆叠 / Stacking**：最大堆叠 16 个。  
  Max stack size 16.

---

### 3. Voluven 羟乙基淀粉输液 / Voluven HES 500ml (`voluven_hes_500ml`)

- **用途 / Purpose**：更长持续时间的生命恢复。  
  Even longer-lasting health restoration.
- **使用时间 / Use Duration**：80 tick（4 秒）。  
  80 ticks (4 seconds).
- **效果 / Effect**：给予 **输液（IV Fluid）** 效果，持续 24 秒，等级 1（每秒恢复 2 点生命值）。  
  Applies **IV Fluid** for 24 seconds, amplifier 1 (heals 2 health per second).
- **总治疗量 / Total Healing**：48 点生命值（24 颗心）。  
  48 health (24 hearts).
- **特殊效果 / Special Effects**：无。  
  None.
- **消耗 / Consumption**：使用后物品直接消失。  
  Item is consumed after use.
- **堆叠 / Stacking**：最大堆叠 16 个。  
  Max stack size 16.

---

### 4. Grifols 人血白蛋白注射液 / Albutein Albumin 100ml (`albutein_albumin_100ml`)

- **用途 / Purpose**：短时间内快速恢复生命值，并给予凝血增强效果。  
  Rapid health restoration in a short time, plus coagulation boost.
- **使用时间 / Use Duration**：50 tick（2.5 秒）。  
  50 ticks (2.5 seconds).
- **效果 / Effect**：
  - 给予 **输液（IV Fluid）** 效果，持续 5 秒，等级 1（每秒恢复 2 点生命值）。  
    Applies **IV Fluid** for 5 seconds, amplifier 1 (heals 2 health per second).
  - 给予 **凝血增强（Coagulation Boost）** 效果，持续 60 秒。  
    Applies **Coagulation Boost** for 60 seconds.
- **总治疗量 / Total Healing**：10 点生命值（5 颗心）。  
  10 health (5 hearts).
- **特殊效果 / Special Effects**：凝血增强会定期清除轻微出血效果（默认每 200 tick 清除一次）。  
  Coagulation Boost periodically clears minor bleeding (default every 200 ticks).
- **消耗 / Consumption**：使用后物品直接消失。  
  Item is consumed after use.
- **堆叠 / Stacking**：最大堆叠 16 个。  
  Max stack size 16.

---

### 5. Octaplas 人血浆注射液 / Octaplas Human Plasma 200ml (`octaplas_plasma_200ml`)

- **用途 / Purpose**：快速恢复生命值，同时治愈所有出血效果。  
  Rapid health restoration plus curing all bleeding.
- **使用时间 / Use Duration**：80 tick（4 秒）。  
  80 ticks (4 seconds).
- **效果 / Effect**：
  - 移除 **轻微出血** 和 **大出血** 效果。  
    Removes **Minor Bleeding** and **Major Bleeding** effects.
  - 给予 **输液（IV Fluid）** 效果，持续 11 秒，等级 1（每秒恢复 2 点生命值）。  
    Applies **IV Fluid** for 11 seconds, amplifier 1 (heals 2 health per second).
- **总治疗量 / Total Healing**：22 点生命值（11 颗心）。  
  22 health (11 hearts).
- **特殊效果 / Special Effects**：止血效果立即生效，无需等待。  
  Bleeding stop is instant.
- **消耗 / Consumption**：使用后物品直接消失。  
  Item is consumed after use.
- **堆叠 / Stacking**：最大堆叠 16 个。  
  Max stack size 16.

---

### 6. Baxter 5% 葡萄糖输液袋 / Dextrose IV 500ml (`dextrose_iv_500ml`)

- **用途 / Purpose**：恢复生命值并补充饥饿值。  
  Restores health and hunger.
- **使用时间 / Use Duration**：80 tick（4 秒）。  
  80 ticks (4 seconds).
- **效果 / Effect**：
  - 给予 **输液（IV Fluid）** 效果，持续 6 秒，等级 0（每秒恢复 1 点生命值）。  
    Applies **IV Fluid** for 6 seconds, amplifier 0 (heals 1 health per second).
  - 恢复 8 点饥饿值（4 个鸡腿）和 0.6 饱和度。  
    Restores 8 hunger (4 drumsticks) and 0.6 saturation.
- **总治疗量 / Total Healing**：6 点生命值（3 颗心）。  
  6 health (3 hearts).
- **特殊效果 / Special Effects**：适用于同时需要补充生命值和饥饿值的场合。  
  Useful when both health and hunger need restoration.
- **消耗 / Consumption**：使用后物品直接消失。  
  Item is consumed after use.
- **堆叠 / Stacking**：最大堆叠 16 个。  
  Max stack size 16.

---

## 说明 / Notes

- **全局治疗倍率 / Global Healing Multiplier**：`ivFluidHealMultiplier`（Cloth Config）可同时影响所有输液物品的治疗量。  
  `ivFluidHealMultiplier` (Cloth Config) affects healing amount of all IV fluids equally.
- **效果叠加 / Effect Stacking**：如果玩家在已有输液效果期间再次使用输液物品，新的效果会**覆盖**旧效果（持续时间重置，等级按新物品）。  
  If a player uses an IV fluid while already having the IV Fluid effect, the new effect **overwrites** the old one (duration resets, amplifier follows the new item).
- **不可修改的物品参数 / Non-configurable Item Parameters**：每个输液物品的持续时间、等级、特殊效果均硬编码在物品类中，无法通过配置文件直接修改。如需调整，请使用 KubeJS 或修改源代码。  
  Duration, amplifier, and special effects of each IV fluid are hardcoded and cannot be directly modified via config. Use KubeJS or source code changes if needed.

---