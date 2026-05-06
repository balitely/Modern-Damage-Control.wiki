# 部位血量系统 / Part Health System

> **注意 / Note**：本系统仅在 `damageModel = "HARDCORE"` 时生效。  
> This system only works when `damageModel = "HARDCORE"`.

部位血量系统将生物的总生命值分配到不同的身体部位。每个部位拥有独立的生命值，部位被摧毁会引发额外惩罚，并且关键部位（头部 / 胸部）归零时生物立即死亡。  
The part health system distributes a creature's total health across different body parts. Each part has its own health pool. If a part is destroyed, it triggers additional penalties. If a vital part (head/chest) reaches zero, the creature dies instantly.

---

## 📌 身体部位划分 / Body Parts

游戏中共有 **7 个部位**，分为**关键部位**（Vital）和**非关键部位**（Non-Vital）：  
There are **7 body parts**, divided into **vital** and **non-vital**:

| 部位 (Part) | 英文 (English) | 是否关键 (Vital?) | 中文说明 | English Description |
| :--- | :--- | :--- | :--- | :--- |
| 头部 | HEAD | ✅ 是 | 部位血量归零即死 | Instant death if part health reaches zero |
| 胸部 | CHEST | ✅ 是 | 部位血量归零即死 | Instant death if part health reaches zero |
| 胃部 | STOMACH | ❌ 否 | 摧毁后会产生严重创伤效果，提供恶心，饥饿等效果 | Triggers severe trauma when destroyed, causing nausea, hunger, etc. |
| 左臂 | LEFT_ARM | ❌ 否 | 摧毁后会产生严重创伤，影响近战、射击精准度等 | Triggers severe trauma when destroyed, affects melee damage and shooting accuracy |
| 右臂 | RIGHT_ARM | ❌ 否 | 摧毁后会产生严重创伤，影响近战、射击精准度等 | Triggers severe trauma when destroyed, affects melee damage and shooting accuracy |
| 左腿 | LEFT_LEG | ❌ 否 | 摧毁后会产生严重创伤，影响移动速度、跳跃 | Triggers severe trauma when destroyed, affects movement speed and jumping |
| 右腿 | RIGHT_LEG | ❌ 否 | 摧毁后会产生严重创伤，影响移动速度、跳跃 | Triggers severe trauma when destroyed, affects movement speed and jumping |

每个部位的最大生命值 = 生物总生命值 × 该部位的血量比例。  
Each part's max health = total max health of the creature × part health ratio.

---

## 部位血量比例 / Part Health Ratios

### 玩家部位比例 / Player Ratios

在 `moderndamage.json5` 的 `playerPartHealthRatios` 对象中设置，默认值如下：  
Configured in `playerPartHealthRatios` object inside `moderndamage.json5`. Default values:

| 部位 (Part) | 默认比例 (Default Ratio) | 默认最大生命值 (以20❤️为例) / Default Max Health (20❤️ example) |
| :--- | :---: | :---: |
| 头部 / head | 15% | 3.0 ❤️ |
| 胸部 / chest | 24% | 4.8 ❤️ |
| 胃部 / stomach | 17% | 3.4 ❤️ |
| 左臂 / left_arm | 10% | 2.0 ❤️ |
| 右臂 / right_arm | 10% | 2.0 ❤️ |
| 左腿 / left_leg | 12% | 2.4 ❤️ |
| 右腿 / right_leg | 12% | 2.4 ❤️ |
| **总和 / Sum** | **100%** | **20.0 ❤️** |

你可以通过修改 `playerPartHealthRatios` 调整任意部位的比例（浮点数，总和应为1.0）。  
You can adjust ratios in `playerPartHealthRatios` (floats, sum to 1.0).

### 非玩家实体部位比例 / Non-Player Entity Ratios

通过 `entityPartRatios` 为特定实体类型自定义比例。示例：  
Use `entityPartRatios` to customize ratios for specific entity types. Example:

```json5
"entityPartRatios": {
  "minecraft:zombie": {
    "head": 0.25,      // 头部 / head
    "chest": 0.35,     // 胸部 / chest
    "stomach": 0.15,   // 胃部 / stomach
    "leftArm": 0.05,   // 左臂 / left arm
    "rightArm": 0.05,  // 右臂 / right arm
    "leftLeg": 0.10,   // 左腿 / left leg
    "rightLeg": 0.05   // 右腿 / right leg
  }
}
```

未配置的实体将使用默认比例（与玩家相同）。  
Entities without custom config use the same default ratios as players.

---

## 部位伤害与摧毁 / Part Damage & Destruction

当部位受到伤害时：  
When a part takes damage:

1. **扣除该部位当前生命值**。 / Reduce the part's current health.
2. 如果生命值 **≤ 0**，该部位被**摧毁**（Destroyed），并触发：  
   If health ≤ 0, the part is **destroyed**, triggering:
   - **摧毁效果**（`destroy` 列表中的药水效果，见 [配置页面](Config)）。  
     **Destruction effects** (potion effects from the `destroy` list, see [Config page](Config)).
   - 若被摧毁的是**四肢或胃部**，**溢出伤害**会按一定比例转移至胸部。  
     If a **limb or stomach** is destroyed, **overflow damage** is transferred to the chest at a configurable ratio.
     - 手臂溢出因子：`armOverflowToChest`（默认 1.0） / Arm overflow factor (default 1.0)
     - 腿部溢出因子：`legOverflowToChest`（默认 1.0） / Leg overflow factor (default 1.0)
3. 如果 **头部或胸部** 生命值归零，生物**立即死亡**。  
   If **head or chest** reaches zero, the creature **dies immediately**.

> 所有伤害结算后，生物的原版生命值会被**同步**为各部位生命值总和（按最大生命比例计算）。  
> After damage, the vanilla health is synced to match the sum of part healths (proportional to max health).

**示例**：玩家胸部最大生命 4.8，当前 2.0，受到 3.0 伤害 → 剩余 -1.0 → 胸部摧毁，溢出 1.0 伤害转给胸部自身（无意义），同时因为胸部归零，玩家死亡。  
**Example**: Player chest max health = 4.8, current = 2.0, takes 3.0 damage → new health = -1.0 → chest destroyed, overflow 1.0 damage transfers to chest (pointless), and because chest reached zero, the player dies.

---

## 治疗效果与复活 / Healing & Respawning

- **治疗效果**（如瞬间治疗药水、自然 regeneration 等）会按比例分配到所有部位：调用 `healAll(amount)` 方法，根据各部位最大生命的比例分配治疗量，直到所有部位回满。  
  **Healing effects** (instant health, regeneration, etc.) are distributed across parts proportionally to their max health. The `healAll(amount)` method allocates healing until all parts are full.

- **玩家重生 / 实体重置**：重生时，所有部位血量会重置为满值（基于当时的最大生命值，装备或属性变化后也会重新计算）。  
  **Player respawn / entity reset**: On respawn, all parts are set to full health based on the current max health (taking into account equipment and attribute changes).

---

## 查看部位血量 / Checking Part Health

**命令 / Command**: `/moderndamage parthealth [target]`

- 无目标时查看自己的部位血量。 / Without target, shows your own part health.
- 可以指定其他生物（如 `/moderndamage parthealth @e[type=zombie,limit=1]`）。 / Can target other creatures.

**输出示例（玩家） / Example output (player)**:
```
=== 部位血量: balitely ===
  HEAD: 3.0/3.0 (100%)
  CHEST: 4.8/4.8 (100%)
  STOMACH: 2.5/3.4 (74%)
  LEFT_ARM: 0.0/2.0 (0%) [摧毁] / [Destroyed]
  RIGHT_ARM: 2.0/2.0 (100%)
  LEFT_LEG: 2.4/2.4 (100%)
  RIGHT_LEG: 2.4/2.4 (100%)
总计: 17.1/20.0 (86%)
```

---

## 客户端 HUD / Client-Side HUD

可以在 Cloth Config 中启用部位血量的**简单 HUD**（默认关闭）：  
You can enable a **simple HUD** for part health in Cloth Config (disabled by default):

| 选项 (Option) | 作用 (Effect) | English Description |
| :--- | :--- | :--- |
| `enablePartHealthHUD` | 设为 `true` 启用 / Set to `true` to enable | Enables the part health HUD |
| `partHealthHUDX`, `partHealthHUDY` | 调整 HUD 位置 / Adjust HUD position | X and Y coordinates of the HUD |
| `partHealthHUDPartScale` | 缩放部位图标 / Scale part icons | Scaling factor for part icons |

HUD 会显示一个简化的身体轮廓图，每个部位的颜色深度代表剩余血量百分比（绿色 → 黄色 → 红色 → 黑色）。受击时对应部位会闪烁白色。  
The HUD shows a simplified body silhouette. Color intensity represents health percentage (green → yellow → red → black). The damaged part flashes white when hit.

> 客户端通过网络同步接收服务端的部位血量数据（`SyncPartHealthPacket`），因此必须为**专用服务器 + 客户端**组合才能显示 HUD。单人游戏也正常工作。  
> The client receives part health data via network packets (`SyncPartHealthPacket`), so HUD works in both singleplayer and multiplayer (requires dedicated server + client).

---

## 硬核模式下对非玩家实体的控制 / Hardcore Mode for Non-Player Entities

- `creaturePartHealthEnabled` (bool, 默认 `true`)：全局开关，设为 `false` 后所有非玩家实体退回原版伤害模型。  
  Global switch; when `false`, all non-player entities revert to vanilla damage model.

- 在 `entity_config.json` 中可以为特定实体设置 `"useArmor": false`，该实体将**不参与部位血量计算**（但仍可被护甲/穿透影响，如果伤害来源是子弹）。  
  In `entity_config.json`, you can set `"useArmor": false` for a specific entity. That entity will **not use part health** (but can still be affected by armor/penetration if the damage source is a bullet).

---

## 与其他系统的交互 / Interaction with Other Systems

- **护甲与穿透 / Armor & Penetration**：护甲会减少对部位的伤害，穿透则对抗护甲。具体计算公式见 [护甲与穿透](Armor-Penetration) 页面。  
  Armor reduces damage to parts; penetration counters armor. See [Armor & Penetration](Armor-Penetration) page for formulas.

- **药水效果 / Potion Effects**：部位摧毁时可以触发配置的效果（如疼痛、眩晕、出血、骨折等）。  
  Destruction effects can trigger configured potion effects (pain, dizziness, bleeding, fractures, etc.).

- **兴奋剂 / Stimulants**：肾上腺素等可以短时间抑制疼痛效果，从而让玩家忽略疼痛的移动惩罚。  
  Epinephrine and similar stimulants can temporarily suppress pain effects, removing movement penalties.

- **输液治疗 / IV Fluids**：`iv_fluid` 效果会调用 `healAll` 按比例治疗所有部位。  
  The `iv_fluid` effect calls `healAll` to proportionally heal all parts.

---

## 常见问题 / FAQ

**Q：为什么我修改了 `playerPartHealthRatios` 但没有生效？**  
A：修改后需要**重新进入世界**或**重启游戏**。比例只会在玩家重生或重新登录时重新计算一次。  
A: You need to **re-enter the world** or **restart the game**. Ratios are recalculated on player respawn or relog.

**Q：如何在服务器上查看其他玩家的部位血量？**  
A：作为 OP，使用 `/moderndamage parthealth <玩家名>` 即可。  
A: As OP, use `/moderndamage parthealth <player name>`.