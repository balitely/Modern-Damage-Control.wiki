# 效果系统 / Effects System

本模组添加了大量自定义状态效果，分为**负面效果**（伤病类）和**正面效果**（药物/兴奋剂类）。  
This mod adds many custom status effects, divided into **negative effects** (injuries) and **positive effects** (medicines/stimulants).

> **关于联动模组的说明 / About Integration Mods**  
> 部分效果会修改来自以下联动模组的属性：**TACZ Attributes**（水平与垂直后坐力）、**TAA**（开镜时间、换弹速度、精准度、射速等）、**StaminaFortWeakers**（耐力上限与恢复速度）。  
> Some effects modify attributes from the following integration mods: **TACZ Attributes** (horizontal and vertical recoil), **TAA** (ADS time, reload speed, accuracy, RPM, etc.), **StaminaFortWeakers** (max stamina and recovery rate).  
> **如果你没有安装这些模组，则对应的属性修改不会生效。**  
> **If you do not have these mods installed, the corresponding attribute modifications will not take effect.**

---

## 负面效果（伤病类） / Negative Effects (Injuries)

### 出血类 / Bleeding

#### 1. 轻微出血 (`minor_bleeding`)
- **效果**：周期性造成少量伤害。  
  Effect: Deals periodic small damage.
- **伤害间隔**：`minorBleedingIntervalTicks`（默认 100 tick = 5 秒）。  
  Interval: `minorBleedingIntervalTicks` (default 100 ticks = 5 seconds).
- **每级每次伤害**：`minorBleedingDamagePerLevel`（默认 1.0）。  
  Damage per level per interval: `minorBleedingDamagePerLevel` (default 1.0).
- **清除方式**：凝血增强效果定期清除，或用纱布、医疗包等物品清除。  
  Removal: Coagulation boost clears periodically; also remove with gauze or medical kits.

#### 2. 大出血 (`major_bleeding`)
- **效果**：周期性造成较大伤害。  
  Effect: Deals periodic heavy damage.
- **伤害间隔**：`majorBleedingIntervalTicks`（默认 50 tick = 2.5 秒）。  
  Interval: `majorBleedingIntervalTicks` (default 50 ticks = 2.5 seconds).
- **每级每次伤害**：`majorBleedingDamagePerLevel`（默认 1.0）。  
  Damage per level per interval: `majorBleedingDamagePerLevel` (default 1.0).
- **清除方式**：需使用止血带、以色列绷带或强力医疗包。  
  Removal: Requires tourniquet, Israeli bandage, or advanced medical kits.

---

### 骨折与固定类 / Fracture & Splinting

骨折效果会通过**属性修饰符**修改实体属性，效果持续时间无限（-1），直到被固定或愈合。  
Fracture effects modify entity attributes via **attribute modifiers**, with infinite duration (-1) until splinted or healed.

#### 3. 左臂骨折 (`left_arm_fracture`)
- **近战伤害**：-15%（乘算）。 / Melee damage: -15% (multiplicative).
- **换弹速度**（TAA）：+20%（乘算，更慢）。 / Reload speed: +20% multiplicative (slower).
- **不精准度**（TAA）：五种姿态各 +0.2（加算）。 / Inaccuracy: +0.2 additive for all five stances.
- **后坐力**（TACZ）：垂直/水平各 +0.2（加算）。 / Recoil: +0.2 additive for vertical/horizontal.
- **额外**：偶尔触发疼痛效果（约 0.2% 概率每 tick，持续 1~3 秒）。  
  Extra: Occasionally triggers pain (~0.2% chance per tick, duration 1–3s).

#### 4. 右臂骨折 (`right_arm_fracture`)
- **近战伤害**：-20%（乘算）。 / Melee damage: -20% multiplicative.
- **开镜速度**（TAA）：+20%（乘算，更慢）。 / ADS time: +20% multiplicative.
- **不精准度**（TAA）：五种姿态各 +0.15（加算）。 / Inaccuracy: +0.15 additive.
- **后坐力**（TACZ）：垂直/水平各 +0.2（加算）。 / Recoil: +0.2 additive.
- **额外**：偶尔触发疼痛（概率同左臂）。 / Extra: Occasionally triggers pain (same probability).

#### 5. 左腿骨折 (`left_leg_fracture`)
- **移动速度**：-15%（乘算）。 / Movement speed: -15% multiplicative.
- **移动速度（TAA）**：-3%（乘算）。 / Move speed: -3% multiplicative.
- **最大耐力**（Stamina）：-20%（乘算）。 / Max stamina: -20% multiplicative.
- **耐力恢复**（Stamina）：-20%（乘算）。 / Stamina recovery: -20% multiplicative.
- **阻止冲刺**。 / Prevents sprinting.
- **额外**：偶尔触发疼痛（概率 0.2%）。 / Extra: Occasionally triggers pain (0.2%).

#### 6. 右腿骨折 (`right_leg_fracture`)
- 属性修改同左腿骨折。 / Same attribute modifications as left leg fracture.

固定后的效果数值为骨折时的一半：  
Splinted effects have half the penalties of fractures:

- **近战伤害**：-7.5%（左臂）/ -10%（右臂）→ 骨折时的一半。  
  **Melee damage**: -7.5% (left arm) / -10% (right arm) → half of fracture penalties.
- **移动速度**：-7.5%（骨折时为 -15%）。  
  **Movement speed**: -7.5% (fracture gives -15%).
- **换弹/开镜/后坐力/不精准度**：均为骨折时的一半。  
  **Reload / ADS / recoil / inaccuracy**: half of fracture values.
- **耐力相关**：最大耐力 -10%（骨折时为 -20%），耐力恢复速度 -10%（骨折时为 -20%）。  
  **Stamina-related**: max stamina -10% (fracture -20%), stamina recovery -10% (fracture -20%).

#### 11–14. 严重创伤 (Trauma)

严重创伤效果会**持续造成伤害**（周期性）并附带严重的属性惩罚，详见下表。  
Severe trauma effects deal **periodic damage** and apply heavy attribute penalties, as detailed in the table below.

| 创伤类型 / Trauma Type | 近战伤害 / Melee Dmg | 移动速度 / Move Speed | 攻击速度 / Attack Speed | 换弹/开镜/不精准 / Reload/ADS/Inacc | 后坐力 / Recoil | 额外效果 / Extra Effects |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 左臂创伤 / Left Arm | -20% | - | -20% | +0.25 (不精准 / inacc) | +0.2 | 周期性伤害 + 疼痛 / Periodic damage + pain |
| 右臂创伤 / Right Arm | -20% | - | - | +0.15 (不精准 / inacc) | +0.2 | 周期性伤害 + 疼痛 / Periodic damage + pain |
| 左/右腿创伤 / Left/Right Leg | - | -10% | - | - | - | 周期性伤害 + 疼痛，阻止冲刺 / Periodic damage + pain, prevents sprinting |
| 胃部创伤 / Stomach | - | -7.5% | - | - | - | 周期性伤害 + 恶心/饥饿，疼痛 / Periodic damage + nausea/hunger, pain |

> 周期性伤害参数：`traumaDamageIntervalTicks`（默认 80 tick = 4 秒），`traumaDamagePerTick`（默认 1.0）。  
> Periodic damage: `traumaDamageIntervalTicks` (default 80 ticks = 4s), `traumaDamagePerTick` (default 1.0).

---

### 其他负面效果 / Other Negative Effects

#### 15. 疲劳 (`fatigue`)
- **移动速度**：-5%（乘算）。 / Movement speed: -5% multiplicative.
- **移动速度（TAA）**：-1%（乘算）。 / Move speed: -1% multiplicative.
- **最大耐力**（Stamina）：-10%（乘算）。 / Max stamina: -10% multiplicative.
- **耐力恢复**（Stamina）：-35%（乘算）。 / Stamina recovery: -35% multiplicative.

#### 16. 疼痛 (`pain`)
- **移动速度**：-40%（乘算）。 / Movement speed: -40% multiplicative.
- **攻击速度**：-50%（乘算）。 / Attack speed: -50% multiplicative.
- **移动速度（TAA）**：-10%（乘算）。 / Move speed: -10% multiplicative.
- **开镜速度**（TAA）：+50%（乘算，更慢）。 / ADS time: +50% multiplicative.
- **换弹速度**（TAA）：+100%（乘算，更慢）。 / Reload speed: +100% multiplicative.
- **射速**（TAA）：-50%（乘算）。 / RPM (TAA): -50% multiplicative.
- **不精准度**（TAA）：五种姿态各 +0.5（加算）。 / Inaccuracy: +0.5 additive.
- **后坐力**（TACZ）：垂直/水平各 +1.0（加算）。 / Recoil: +1.0 additive.
- **视野**：每 20 tick 施加 2 秒黑暗效果。 / Vision: applies Darkness for 2 seconds every 20 ticks.
- **阻止冲刺**。 / Prevents sprinting.

> 疼痛效果可以被 **止痛（Pain Suppression）** 完全压制（即移除所有上述惩罚）。  
> Pain can be completely suppressed by **Pain Suppression** (removes all above penalties).

#### 17. 眩晕 (`dizziness`)
- **移动速度**：-60%（乘算）。 / Movement speed: -60% multiplicative.
- **攻击速度**：-90%（乘算）。 / Attack speed: -90% multiplicative.
- **移动速度（TAA）**：-12%（乘算）。 / Move speed: -12% multiplicative.
- **换弹速度**（TAA）：+200%（乘算，更慢）。 / Reload speed: +200% multiplicative.
- **射速**（TAA）：-90%（乘算）。 / RPM: -90% multiplicative.
- **不精准度**（TAA）：五种姿态各 +1.0（加算）。 / Inaccuracy: +1.0 additive.
- **后坐力**（TACZ）：垂直/水平各 +1.0（加算）。 / Recoil: +1.0 additive.
- **反胃效果**：每 60 tick 施加 4 秒 反胃。 / Confusion: applies Nausea for 4 seconds every 60 ticks.
- **阻止冲刺**。 / Prevents sprinting.

> 眩晕可以被 **眩晕抵抗（Dizziness Resistance）** 完全防止。  
> Dizziness can be fully prevented by **Dizziness Resistance**.

---

## 正面效果（药物/兴奋剂类） / Positive Effects

#### 1. 止痛 (`pain_suppression`)
- **作用**：完全压制疼痛效果的所有负面属性修改和视野效果。  
  Effect: Completely negates all negative attribute modifiers and vision effects of **pain**.
- **持续时间**：取决于药物（布洛芬 180s，曲马多 240s，吗啡 300s 等）。  
  Duration: depends on drug (Ibuprofen 180s, Tramadol 240s, Morphine 300s, etc.).

#### 2. 凝血增强 (`coagulation_boost`)
- **作用**：每隔 `coagulationClearIntervalTicks`（默认 200 tick = 10 秒）清除所有轻微出血效果。  
  Effect: Clears all minor bleeding every `coagulationClearIntervalTicks` (default 200 ticks = 10s).

#### 3. 感染抵抗 (`infection_resistance`)
- **作用**：清除并免疫 Spore 模组的真菌感染效果（`spore:mycelium_ef`）。  
  Effect: Removes and immunizes against fungal infection from Spore mod.

#### 4. 眩晕抵抗 (`dizziness_resistance`)
- **作用**：清除并免疫眩晕效果。  
  Effect: Removes and immunizes against dizziness.

#### 5. 中毒抵抗 (`poison_resistance`)
- **作用**：清除并免疫原版中毒效果。  
  Effect: Removes and immunizes against vanilla poison.

#### 6. 咖啡因兴奋 (`caffeine_boost`)
- **最大耐力**（Stamina）：+10%（乘算）。 / Max stamina: +10% multiplicative.
- **耐力恢复**（Stamina）：+20%（乘算）。 / Stamina recovery: +20% multiplicative.
- **副作用**：施加 30 秒反胃（等级 I）。 / Side effect: 30s Nausea I.
- **持续时间**：240 秒。 / Duration: 240s.

#### 7. 自制咖啡因兴奋 (`homemade_caffeine_boost`)
- 属性修改同咖啡因，但持续时间 180 秒，反胃 40 秒（等级 0）。  
  Same attribute modifications, but duration 180s, Nausea 40s (amp 0).

#### 8. 莫达非尼 (`modafinil_focus`)
- **开镜速度**（TAA）：-20%（乘算，更快）。 / ADS time: -20% multiplicative.
- **不精准度**（TAA）：五种姿态各 -0.15（加算）。 / Inaccuracy: -0.15 additive.
- **后坐力**（TACZ）：垂直/水平各 -0.2（加算）。 / Recoil: -0.2 additive.
- **耐力恢复**（Stamina）：+10%（乘算）。 / Stamina recovery: +10% multiplicative.
- **副作用**：无。 / No side effect.
- **持续时间**：300 秒。 / Duration: 300s.

#### 9. 肾上腺素 (`epinephrine_boost`)
- **移动速度**：+20%（乘算）。 / Movement speed: +20% multiplicative.
- **移动速度（TAA）**：+20%（乘算）。 / Move speed: +20% multiplicative.
- **近战伤害**：+20%（乘算）。 / Melee damage: +20% multiplicative.
- **开镜速度**（TAA）：-20%（乘算）。 / ADS time: -20% multiplicative.
- **不精准度**（TAA）：-0.2 加算。 / Inaccuracy: -0.2 additive.
- **后坐力**（TACZ）：-0.3 加算。 / Recoil: -0.3 additive.
- **耐力恢复**（Stamina）：+50%（乘算）。 / Stamina recovery: +50% multiplicative.
- **压制**：激活期间压制疼痛、眩晕、疲劳效果。  
  Suppression: Suppresses pain, dizziness, fatigue while active.
- **副作用**：结束后施加 120 秒疲劳。 / Side effect: 120s fatigue after expiration.
- **持续时间**：60 秒。 / Duration: 60s.

#### 10. 肌酸增强 (`creatine_boost`)
- **攻击速度**：+15%（乘算）。 / Attack speed: +15% multiplicative.
- **攻击伤害**：+15%（乘算）。 / Attack damage: +15% multiplicative.
- **移动速度**：+15%（乘算）。 / Movement speed: +15% multiplicative.
- **后坐力**（TACZ）：-0.1 加算（垂直/水平）。 / Recoil: -0.1 additive.
- **防止疲劳**：效果期间不会获得疲劳效果。 / Prevents fatigue during effect.
- **持续时间**：240 秒。 / Duration: 240s.

#### 11. 输液 (`iv_fluid`)
- **效果**：每 20 tick（1 秒）恢复生命值，恢复量 = `(amplifier + 1) × ivFluidHealMultiplier`（取整，最小 1）。  
  Effect: Heals every 20 ticks (1s). Heal amount = `(amplifier + 1) × ivFluidHealMultiplier` (rounded, min 1).
- **常见来源**：生理盐水（15s, amp=0）、林格氏液（20s, amp=0）、人造血白蛋白（5s, amp=1）、血浆（11s, amp=1）、葡萄糖（6s, amp=0）等。  
  Common sources: Saline (15s, amp=0), Ringer's (20s, amp=0), Albumin (5s, amp=1), Plasma (11s, amp=1), Dextrose (6s, amp=0).

---

## 配置效果 / Configuring Effects

效果相关的配置主要位于 `moderndamage.json5` 中：
- `bodyParts`：为玩家部位定义受伤/摧毁时施加的效果。
- `entityEffects`：为特定实体类型定义效果触发。
- 各项参数（出血间隔、伤害量、创伤间隔等）也在此文件中调整。

详细的配置格式请参阅 [配置页面](Config)。

---