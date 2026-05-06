# 自动注射器 / Auto-Injectors

本页面介绍一次性自动注射器，用于在紧急情况下快速施加强效药物。  
This page covers single-use auto-injectors for rapid administration of potent drugs in emergency situations.

所有注射器的使用方式均为**长按右键**（使用动画），松开后生效。  
All auto-injectors are used by **holding right-click** (use animation) and releasing to apply the effect.

> 注射器均为**一次性使用**物品，使用后直接消失。  
> All auto-injectors are **single-use** items and are consumed after use.

---

## 物品列表 / Item List

### 1. 肾上腺素自动注射器 / Epinephrine Auto-Injector (`epinephrine_auto_injector`)

- **用途 / Purpose**：提供强力的肾上腺素增强效果，短时间内大幅提升战斗能力，并压制多种负面状态。  
  Provides a powerful adrenaline boost, greatly enhancing combat capabilities for a short duration, and suppresses multiple negative effects.
- **使用时间 / Use Duration**：20 tick（1 秒）。  
  20 ticks (1 second).
- **效果 / Effect**：给予 **肾上腺素增强（Epinephrine Boost）** 效果，持续 60 秒。  
  Applies **Epinephrine Boost** for 60 seconds.
  - **属性增益 / Attribute Bonuses**：
    - 移动速度：+20%（乘算） / Movement speed: +20% multiplicative
    - 移动速度（TAA）：+20%（乘算） / Move speed (TAA): +20% multiplicative
    - 近战伤害：+20%（乘算） / Melee damage: +20% multiplicative
    - 开镜速度（TAA）：-20%（乘算，更快） / ADS time: -20% multiplicative (faster)
    - 不精准度（TAA）：五种姿态各 -0.2（加算） / Inaccuracy: -0.2 additive for all stances
    - 后坐力（TACZ）：垂直/水平各 -0.3（加算） / Recoil: -0.3 additive
    - 耐力恢复（Stamina）：+50%（乘算） / Stamina recovery: +50% multiplicative
  - **压制效果 / Suppression**：激活期间压制（移除）**疼痛**、**眩晕**、**疲劳**效果。  
    While active, suppresses (removes) **Pain**, **Dizziness**, and **Fatigue**.
- **副作用 / Side Effect**：效果结束后施加 **疲劳（Fatigue）** 效果，持续 120 秒。  
  After effect ends, applies **Fatigue** for 120 seconds.
- **消耗 / Consumption**：一次性使用，物品消失。  
  Single-use; item is consumed.
- **堆叠 / Stacking**：最大堆叠 16 个。  
  Max stack size 16.

---

### 2. 吗啡自动注射器 / Morphine Auto-Injector (`morphine_auto_injector`)

- **用途 / Purpose**：提供强效且持久的止痛效果，但伴有较严重的副作用。  
  Provides strong and long-lasting pain suppression, with notable side effects.
- **使用时间 / Use Duration**：20 tick（1 秒）。  
  20 ticks (1 second).
- **效果 / Effect**：给予 **止痛（Pain Suppression）** 效果，持续 300 秒（5 分钟）。  
  Applies **Pain Suppression** for 300 seconds (5 minutes).
- **副作用 / Side Effect**：施加 10 秒 **混乱 IX**（等级 9）和 10 秒 **饥饿 IX**（等级 9）。  
  Applies 10 seconds of **Confusion IX** and 10 seconds of **Hunger IX**.
- **消耗 / Consumption**：一次性使用，物品消失。  
  Single-use; item is consumed.
- **堆叠 / Stacking**：最大堆叠 16 个。  
  Max stack size 16.

---

### 3. 阿托品自动注射器 / Atropine Auto-Injector (`atropine_auto_injector`)

- **用途 / Purpose**：提供中毒抵抗和感染抵抗效果，用于对抗毒物和真菌感染。  
  Provides poison resistance and infection resistance against venom and fungal infections.
- **使用时间 / Use Duration**：20 tick（1 秒）。  
  20 ticks (1 second).
- **效果 / Effect**：
  - 给予 **中毒抵抗（Poison Resistance）** 效果，持续 300 秒（5 分钟）。  
    Applies **Poison Resistance** for 300 seconds (5 minutes).
  - 给予 **感染抵抗（Infection Resistance）** 效果，持续 300 秒（5 分钟）。  
    Applies **Infection Resistance** for 300 seconds (5 minutes).
- **副作用 / Side Effect**：无。  
  None.
- **消耗 / Consumption**：一次性使用，物品消失。  
  Single-use; item is consumed.
- **堆叠 / Stacking**：最大堆叠 16 个。  
  Max stack size 16.

---

## 说明 / Notes

- **硬编码效果**：所有注射器的效果（持续时间、属性修改、副作用）均为硬编码，无法通过配置文件直接修改。如需调整，请使用 KubeJS 或修改源代码。  
  All auto-injector effects (duration, attribute modifications, side effects) are hardcoded. Use KubeJS or source code changes to adjust.
- **肾上腺素与吗啡的副作用叠加**：肾上腺素后期带来的疲劳效果可以与其它疲劳效果叠加（例如曲马多的疲劳）。  
  The fatigue from epinephrine can stack with other fatigue effects (e.g., from tramadol).
- **中毒抵抗与感染抵抗的兼容性**：中毒抵抗会清除并免疫原版**中毒**效果；感染抵抗会清除并免疫 **Spore** 模组的真菌感染效果（`spore:mycelium_ef`）。  
  Poison Resistance clears and immunizes against vanilla **Poison**; Infection Resistance clears and immunizes against **Spore** mod's fungal infection (`spore:mycelium_ef`).

---