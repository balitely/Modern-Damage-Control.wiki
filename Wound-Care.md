# 伤口处理类物品 / Wound Care Items

本页面介绍用于止血、固定骨折、缝合创伤的各类医疗物品。  
This page covers medical items used for stopping bleeding, splinting fractures, and suturing wounds.

所有伤口处理物品的使用方式均为**长按右键**（使用动画），松开后生效。  
All wound care items are used by **holding right-click** (use animation) and releasing to apply the effect.

---

## 物品列表 / Item List

### 1. 无菌纱布 / Sterile Gauze (`sterile_gauze`)

- **用途 / Purpose**：治疗轻微出血。  
  Treats minor bleeding.
- **使用时间 / Use Duration**：60 tick（3 秒）。  
  60 ticks (3 seconds).
- **效果 / Effect**：移除玩家身上的**轻微出血**效果。  
  Removes **Minor Bleeding** effect from the player.
- **消耗 / Consumption**：使用后物品直接消失（无耐久）。  
  Item is consumed after use (no durability).
- **堆叠 / Stacking**：可堆叠至 64 个。  
  Stackable up to 64.

---

### 2. CAT-7 止血带 / CAT-7 Tourniquet (`cat7_tourniquet`)

- **用途 / Purpose**：治疗大出血及轻微出血。  
  Treats both major and minor bleeding.
- **使用时间 / Use Duration**：60 tick（3 秒）。  
  60 ticks (3 seconds).
- **效果 / Effect**：移除玩家身上的**大出血**和**轻微出血**效果。  
  Removes both **Major Bleeding** and **Minor Bleeding** effects.
- **消耗 / Consumption**：使用后物品直接消失。  
  Item is consumed after use.
- **堆叠 / Stacking**：可堆叠至 64 个。  
  Stackable up to 64.

---

### 3. 以色列绷带 / Israeli Bandage (`israeli_bandage`)

- **用途 / Purpose**：治疗大出血及轻微出血（同止血带）。  
  Treats both major and minor bleeding (same as tourniquet).
- **使用时间 / Use Duration**：60 tick（3 秒）。  
  60 ticks (3 seconds).
- **效果 / Effect**：移除**大出血**和**轻微出血**效果。  
  Removes both **Major Bleeding** and **Minor Bleeding** effects.
- **消耗 / Consumption**：使用后物品直接消失。  
  Item is consumed after use.
- **堆叠 / Stacking**：可堆叠至 64 个。  
  Stackable up to 64.

---

### 4. SAM 铝合金夹板 / SAM Splint (`sam_splint`)

- **用途 / Purpose**：固定骨折（将骨折状态转换为已固定状态）。  
  Splints a fracture (converts fracture to splinted state).
- **使用时间 / Use Duration**：80 tick（4 秒）。  
  80 ticks (4 seconds).
- **效果 / Effect**：
  - 将**左臂骨折**转换为**左臂已固定**。  
    Converts **Left Arm Fracture** to **Left Splinted Arm**.
  - 将**右臂骨折**转换为**右臂已固定**。  
    Converts **Right Arm Fracture** to **Right Splinted Arm**.
  - 将**左腿骨折**转换为**左腿已固定**。  
    Converts **Left Leg Fracture** to **Left Splinted Leg**.
  - 将**右腿骨折**转换为**右腿已固定**。  
    Converts **Right Leg Fracture** to **Right Splinted Leg**.
- **固定后效果**：已固定状态的负面效果约为骨折时的 50%，并在 `splintedHealTimeSeconds`（默认 300 秒）后自动愈合（固定效果消失）。  
  Splinted state has roughly 50% of the original fracture penalties, and heals automatically after `splintedHealTimeSeconds` (default 300 seconds).
- **耐久 / Durability**：3 点耐久。每次成功固定消耗 1 点耐久。  
  3 durability. Each successful splint consumes 1 durability.
- **修复 / Repair**：无法修复（用完即毁）。  
  Unrepairable (breaks when durability reaches 0).

---

### 5. 3M 高分子石膏绷带 / Cast Tape (`cast_tape`)

- **用途 / Purpose**：完全治愈一处骨折（包括已固定状态）。  
  Fully heals one fracture (including splinted state).
- **使用时间 / Use Duration**：100 tick（5 秒）。  
  100 ticks (5 seconds).
- **效果 / Effect**：移除以下任意一种效果（优先检测未固定的骨折）：  
  Removes one of the following effects (prioritizes untreated fractures):
  - 左臂骨折 / Left Arm Fracture
  - 右臂骨折 / Right Arm Fracture
  - 左腿骨折 / Left Leg Fracture
  - 右腿骨折 / Right Leg Fracture
  - 左臂已固定 / Left Splinted Arm
  - 右臂已固定 / Right Splinted Arm
  - 左腿已固定 / Left Splinted Leg
  - 右腿已固定 / Right Splinted Leg
- **消耗 / Consumption**：使用后物品直接消失。  
  Item is consumed after use.
- **堆叠 / Stacking**：可堆叠至 64 个。  
  Stackable up to 64.

---

### 6. Dr.Stitch 无菌非吸收缝合线 / Dr.Stitch Suture (`dr_stitch_suture`)

- **用途 / Purpose**：修复一处严重创伤。  
  Repairs one severe trauma.
- **使用时间 / Use Duration**：160 tick（8 秒）。  
  160 ticks (8 seconds).
- **效果 / Effect**：移除以下任意一种**严重创伤**效果：  
  Removes one of the following **severe trauma** effects:
  - 左臂创伤 / Left Arm Trauma
  - 右臂创伤 / Right Arm Trauma
  - 左腿创伤 / Left Leg Trauma
  - 右腿创伤 / Right Leg Trauma
  - 胃部创伤 / Stomach Trauma
- **消耗 / Consumption**：使用后物品直接消失。  
  Item is consumed after use.
- **堆叠 / Stacking**：可堆叠至 64 个。  
  Stackable up to 64.

---

### 7. 外科皮肤缝合器 / Skin Stapler (`skin_stapler`)

- **用途 / Purpose**：修复一处严重创伤（同缝合线）。  
  Repairs one severe trauma (same as suture).
- **使用时间 / Use Duration**：140 tick（7 秒）。  
  140 ticks (7 seconds).
- **效果 / Effect**：移除一处严重创伤（效果同上）。  
  Removes one severe trauma (same effects as suture).
- **耐久 / Durability**：10 点耐久。每次成功修复消耗 1 点耐久。  
  10 durability. Each successful repair consumes 1 durability.
- **修复 / Repair**：无法修复（用完即毁）。  
  Unrepairable.

---

## 配置说明 / Configuration Notes

这些物品的治疗效果**不可通过配置文件直接修改**（硬编码在物品类中）。如需调整效果，需要修改源代码或通过 KubeJS 等模组覆写物品行为。  
The healing effects of these items **cannot be directly modified via config files** (hardcoded in item classes). To adjust effects, you need to modify source code or use mods like KubeJS to override item behavior.

- 出血/创伤的移除逻辑：物品会优先检查是否存在目标效果，按顺序移除第一个匹配的。  
  Bleeding/trauma removal logic: the item checks for the presence of target effects and removes the first one found.
- 夹板的耐久消耗：仅当成功固定骨折时才会消耗耐久；如果玩家没有骨折，则不会消耗耐久也不会产生效果。  
  Splint durability: only consumed when a fracture is successfully splinted; if the player has no fracture, no durability is lost and no effect occurs.


---

**如果你需要了解医疗包或药品等其他物品，请查看 [医疗包页面](Medical-Kits) 或 [药品页面](Oral-Medication)。**  
**For medical kits or other medications, see [Medical Kits](Medical-Kits) or [Oral Medication](Oral-Medication) pages.**

---