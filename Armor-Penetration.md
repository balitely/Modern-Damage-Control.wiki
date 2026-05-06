# 护甲与穿透系统 / Armor & Penetration System

护甲与穿透系统替换了原版的护甲机制，引入了基于部位的保护等级、穿透值、钝伤比例等概念，旨在提供更真实、更具策略性的战斗体验。  
The armor and penetration system replaces vanilla armor mechanics with part-based protection levels, penetration values, blunt damage ratios, etc., aiming for a more realistic and strategic combat experience.

> 无论 `damageModel` 是 `SOFT` 还是 `HARDCORE`，护甲与穿透**始终生效**。  
> Armor and penetration **always apply** regardless of `damageModel` (`SOFT` or `HARDCORE`).

---

## 核心概念 / Core Concepts

| 中文术语 | English Term | 说明 / Description |
| :--- | :--- | :--- |
| 护甲等级 | Armor Level | 每个部位的保护数值，通常为整数（如 60、80），决定了抵抗穿透的能力。 / Protection value per part (integer, e.g., 60, 80) that determines resistance to penetration. |
| 穿透值 | Penetration | 攻击方属性（枪械或玩家），对抗护甲等级，数值越高越容易击穿护甲。 / Attacker attribute (gun or player); higher values penetrate armor more easily. |
| 钝伤 | Blunt Damage | 当攻击未完全穿透护甲时，造成的部分伤害，比例取决于护甲超出穿透的程度。 / Partial damage when armor is not fully penetrated; ratio depends on how much armor exceeds penetration. |
| 耐久损耗 | Durability Loss | 每次击中护甲时，护甲物品损失的耐久值，与穿透程度相关。 / Durability lost by armor items per hit, related to penetration degree. |

---

## 护甲等级与穿透结算 / Armor Level & Penetration Calculation

每次攻击命中时，系统会执行以下步骤：  
When an attack hits, the system performs the following steps:

1. **获取目标部位总护甲等级**（`armorLevel`，从装备和天然护甲叠加得出）。  
   Obtain the target part's total armor level (`armorLevel`) from equipment and natural armor.
2. **获取攻击方穿透值**（`penetration`，从枪械属性 + 玩家属性得出）。  
   Obtain the attacker's penetration value (`penetration`) from gun properties + player attributes.
3. 计算差值 `diff = armorLevel - penetration`（注意：两个数值都是无单位整数，仅用于比较）。  
   Calculate `diff = armorLevel - penetration` (both are unitless integers, used only for comparison).

然后根据 `diff` 的值，决定伤害类型和最终伤害：  
Then, based on `diff`, the system determines damage type and final damage:

- **如果 `penetration >= armorLevel`（完全穿透 / Full Penetration）**：
  - 最终伤害 = 原始伤害 × 1.0（全额伤害）。 / Final damage = original damage × 1.0 (full).
  - 耐久损耗 = `durabilityLossBase + durabilityLossExtraPerPenetration × (penetration - armorLevel)`，不超过 `maxDurabilityLoss`。  
    Durability loss = `base + extra × (penetration - armorLevel)`, capped at `maxDurabilityLoss`.

- **如果 0 <= diff <= 9（部分穿透 / Partial Penetration）**：
  - 有概率 `(10 - diff) / 10` 造成**部分穿透伤害**（最终伤害比例随机 0.5~0.8），否则造成钝伤。  
    With probability `(10 - diff) / 10`, the hit becomes **partial penetration** (final damage ratio randomly 0.5–0.8); otherwise it becomes blunt damage.
  - 耐久损耗 = `durabilityLossBase`。 / Durability loss = `durabilityLossBase`.

- **如果 diff >= 10（未穿透 / No Penetration）**：
  - 最终伤害 = 原始伤害 × **钝伤比例**（公式见下）。 / Final damage = original damage × **blunt ratio** (see formula below).
  - 耐久损耗 = `durabilityLossBase`。 / Durability loss = `durabilityLossBase`.

### 钝伤比例公式 / Blunt Damage Ratio Formula

\[
ratio = bluntDamageRatio \times 0.5^{(diff - 10) / bluntDamageHalveDistance}
\]

最终比例会被限制在 `bluntDamageMinRatio` 以上（即不低于该最小值）。  
The final ratio is clamped to be at least `bluntDamageMinRatio`.

| 参数 / Parameter | 中文说明 | English Description | 默认值 / Default |
| :--- | :--- | :--- | :--- |
| `bluntDamageRatio` | 基础钝伤比例（当 `diff = 10` 时） | Base blunt ratio (at `diff = 10`) | 0.2 |
| `bluntDamageHalveDistance` | 钝伤比例减半所需的额外 `diff` 增量 | Extra `diff` needed to halve the blunt ratio | 15.0 |
| `bluntDamageMinRatio` | 钝伤比例最小值 | Minimum blunt ratio | 0.08 |
| `durabilityLossBase` | 基础耐久损耗 | Base durability loss per hit | 1 |
| `durabilityLossExtraPerPenetration` | 每超出穿透值 1 点，额外损耗 | Extra durability loss per point of over-penetration | 0.2 |
| `maxDurabilityLoss` | 单次最大耐久损耗 | Maximum durability loss per hit | 5 |

### 示例 / Example

假设目标胸部护甲等级 = 60，攻击穿透值 = 55，则 `diff = 5`，属于部分穿透区间。  
Suppose target chest armor = 60, attacker penetration = 55 → `diff = 5` (partial penetration range).

- 部分穿透概率 = `(10-5)/10 = 0.5`（50%）。 / Partial penetration probability = 50%.
- 如果触发部分穿透，最终伤害为原伤害的 0.5~0.8 倍。 / If triggered, final damage = 0.5–0.8 × original.
- 否则造成钝伤，钝伤比例 = `0.2 × 0.5^((5-10)/15) = 0.2 × 0.5^(-5/15) ≈ 0.2 × 1.26 = 0.252`（25.2% 原伤害）。  
  Otherwise blunt damage with ratio ≈ 0.252 (25.2% of original).

---

## 护甲来源 / Armor Sources

护甲等级来自两个方面：  
Armor level comes from two sources:

### 1. 装备护甲 / Equipped Armor

每件护甲物品可以在 `armor_properties.json` 中定义为每个部位提供基础保护等级（整数）。  
Each armor item can be configured in `armor_properties.json` to provide a base protection level per part.

示例：铁胸甲保护胸部 60，胃部 50，双臂 40。  
Example: iron chestplate protects chest=60, stomach=50, arms=40.

#### 动态保护 / Dynamic Protection

实际保护等级会根据物品当前耐久度比例动态缩放：  
Actual protection scales dynamically based on current durability percentage:

\[
protection = baseLevel \times (0.5 + 0.5 \times \frac{currentDurability}{maxDurability})
\]

结果取整，最小为 1。  
Result is rounded to integer, minimum 1.

### 2. 天然护甲 / Natural Armor

生物可以拥有天然护甲属性（通过 `naturalArmor` 在 `entity_config.json` 中设置，或通过属性 `moderndamage:head_natural_armor` 等直接赋予）。  
Creatures can have natural armor via `naturalArmor` in `entity_config.json` or via attributes like `moderndamage:head_natural_armor`.

天然护甲会直接参与护甲叠加规则的计算，不参与耐久度动态缩放。  
Natural armor directly participates in the armor stacking calculation, but does not undergo dynamic scaling based on durability.

---

## 护甲叠加规则 / Armor Stacking

当多个护甲物品保护同一部位时，总护甲等级按以下规则计算：  
When multiple armor items protect the same part, total armor level is computed as:

1. **取最高等级**作为基础值（`highest`）。 / Take the highest level as base.
2. 其他护甲等级**乘以叠加因子 `armorStackingFactor`** 后累加。 / Add other levels multiplied by `armorStackingFactor`.
3. 总和可被 **`armorCap`** 限制（若 >0）。 / Total may be capped by `armorCap` (if >0).

\[
total = highest + floor(\sum_{others} level \times stackingFactor)
\]

- `armorStackingFactor`：默认 0.2。 / default 0.2.
- `armorCap`：默认 0（无上限）。 / default 0 (unlimited).

示例：头盔保护头部 80，胸甲保护头部 20，则 `highest=80`，`others=20`，`total = 80 + 20×0.2 = 84`。  
Example: helmet gives head=80, chestplate gives head=20 → total = 84.

---

## 穿透值来源 / Penetration Sources

攻击方的穿透值由两部分组成：  
Attacker's penetration comes from two parts:

1. **枪械属性**（如果使用 TACZ 模组）：在枪械数据文件中定义 `"armor_ignore": <0~1 浮点数>`，本模组会读取该值并乘以 100 转换为整数穿透（例如 0.5 → 50）。  
   **Gun property** (if TACZ is installed): defined as `"armor_ignore": <0-1 float>` in gun data; multiplied by 100 to get integer penetration (e.g., 0.5 → 50).

2. **玩家属性**：通过属性 `moderndamage:penetration` 提供额外的穿透值（默认 0）。可以使用 `/attribute` 命令或 Cloth Config 中的 `penetration` 配置（注意：Cloth Config 中并无直接 `penetration` 字段，该值需通过属性系统设置）。  
   **Player attribute**: `moderndamage:penetration` (default 0). Can be set via `/attribute` command (Cloth Config does not have a direct `penetration` field; use attribute system).

最终穿透值 = 枪械穿透（整数） + 玩家穿透属性（浮点数，内部会乘以 100 转换为整数）。  
Final penetration = gun penetration (integer) + player attribute value (float, later multiplied by 100 internally).

> 注意：穿透值在内部计算时以百分制整数形式存在（例如 50 代表 50% 穿透能力，但实际比较时直接与护甲等级进行整数比较）。  
> Note: Internally, penetration is stored as an integer between 0–100 (e.g., 50 means 50% penetration capability), and compared directly with armor level (also 0–100).

---

## 天然护甲属性 / Natural Armor Attributes

模组添加了以下属性，可以赋予任何实体（通过 `EntityAttributeModificationEvent`）：  
The mod adds the following attributes, which can be given to any entity (via `EntityAttributeModificationEvent`):

| 属性注册名 (Attribute Key) | 中文说明 | English Description | 影响部位 (Affected Parts) |
| :--- | :--- | :--- | :--- |
| `moderndamage:head_natural_armor` | 头部天然护甲 | Head natural armor | HEAD |
| `moderndamage:chest_natural_armor` | 胸部天然护甲 | Chest natural armor | CHEST |
| `moderndamage:stomach_natural_armor` | 胃部天然护甲 | Stomach natural armor | STOMACH |
| `moderndamage:arm_natural_armor` | 手臂天然护甲 | Arm natural armor | LEFT_ARM, RIGHT_ARM |
| `moderndamage:leg_natural_armor` | 腿部天然护甲 | Leg natural armor | LEFT_LEG, RIGHT_LEG |
| `moderndamage:penetration` | 穿透加成 | Penetration bonus | (攻击方 / Attacker) |

这些属性默认基础值为 0，可在 `entity_config.json` 的 `naturalArmor` 中配置，或使用 `/attribute` 命令动态修改。  
These attributes default to 0, can be configured in `entity_config.json` under `naturalArmor`, or dynamically modified with `/attribute` command.

---

## 事件与 API / Events & API

模组提供了两个 Forge 事件，允许其他模组或脚本干预护甲计算过程：  
The mod provides two Forge events to allow other mods or scripts to intervene in armor calculation:

### `GetArmorLevelEvent`

在计算总护甲等级之前触发，允许修改最终护甲等级。  
Fired before total armor level is finalized, allows modifying the final armor level.

```java
@SubscribeEvent
public void onGetArmorLevel(GetArmorLevelEvent event) {
    if (event.getHitPart() == ModDamagePart.HEAD) {
        event.setArmorLevel(event.getArmorLevel() + 10); // 增加 10 点护甲 / add 10 armor
    }
}
```

### `ArmorHitEvent`

在护甲生效、耐久损耗计算后触发，允许修改最终伤害或取消耐久损耗（通过 `setCanceled(true)`）。  
Fired after armor protection is applied and durability loss is calculated, allows modifying final damage or cancel durability loss.

```java
@SubscribeEvent
public void onArmorHit(ArmorHitEvent event) {
    if (event.getFinalDamage() > 5) {
        event.setFinalDamage(5); // 限制单次伤害不超过5 / cap damage to 5
    }
}
```

---

## 护甲物品配置示例 / Armor Item Configuration Example

`armor_properties.json` 完整示例：  
Complete example of `armor_properties.json`:

```json
{
  "minecraft:iron_chestplate": {
    "coverage": {
      "chest": 60,
      "stomach": 50,
      "left_arm": 40,
      "right_arm": 40
    },
    "durability": 240
  },
  "minecraft:diamond_chestplate": {
    "coverage": {
      "chest": 80,
      "stomach": 70,
      "left_arm": 60,
      "right_arm": 60
    }
  },
  "moderndamage:custom_helmet": {
    "coverage": {
      "head": 100
    }
  }
}
```

> 未在文件中定义的护甲物品将**没有**保护作用（不会提供任何护甲等级）。  
> Armor items not defined in the file will provide **no** protection.

---

## 实体天然护甲配置示例 / Entity Natural Armor Example

`entity_config.json` 中为僵尸设置天然护甲：  
In `entity_config.json`, set natural armor for zombie:

```json
{
  "minecraft:zombie": {
    "useArmor": true,
    "naturalArmor": {
      "head": 10,
      "chest": 20,
      "stomach": 5
    }
  }
}
```

---

## 常见问题 / FAQ

**Q：穿透值和护甲等级的单位是什么？**  
A：都是**无单位整数**，通常范围 0~100。它们仅用于差值比较，不是百分比。  
A: Both are **unitless integers**, typically 0–100. They are used only for comparison, not as percentages.

**Q：为什么我的钻石甲保护等级是 80，但被攻击后还是掉很多血？**  
A：可能攻击方拥有很高的穿透值（例如狙击枪 `armor_ignore=0.8` 加上玩家属性 20，总穿透 100），则护甲被完全无视。或者受到了钝伤，但钝伤比例可能仍保留了一定伤害。  
A: The attacker may have high penetration (e.g., sniper with `armor_ignore=0.8` + player attribute 20 = total 100), completely ignoring armor. Or blunt damage still deals some damage.