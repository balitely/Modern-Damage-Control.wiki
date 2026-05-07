# 模组联动 / Compatibility

Modern Damage Control 支持与多个模组联动，提供更丰富的属性和视觉体验。  
Modern Damage Control supports integration with several mods, providing additional attributes and visual experiences.

> 本章节列出的所有联动均为**可选**，不安装这些模组不会影响本模组的核心功能。  
> All integrations listed in this section are **optional**; core functionality remains unaffected without these mods.

---

## 联动模组列表 / Supported Mods

### 1. TaCZ_Attributes

- **联动内容 / Integration**：
  - 提供后坐力属性（`ads_vertical_recoil` 和 `ads_horizontal_recoil`），从而影响枪械手感。  
    Some effects modify recoil attributes provided by **TACZ Attributes** (`ads_vertical_recoil` and `ads_horizontal_recoil`), affecting gun handling.
- **需要安装的模组 / Required Mods**：
  - [TACZ Attributes](https://www.curseforge.com/minecraft/mc-mods/tacz-attributes)
- **不安装的后果 / If Missing**：枪械穿透值不会生效（仍可通过玩家属性增加穿透）；后坐力修改无效，但不影响其他效果。  
  Gun penetration will not apply (can still be added via player attributes); recoil modifications will have no effect.

---

### 2. TAA

- **联动内容 / Integration**：
  - 部分效果会修改 TACZ 模组的多个武器属性，包括：
    - 移动速度 / Move speed (`move_speed`)
    - 开镜时间 / ADS time (`ads_time`)
    - 换弹速度 / Reload speed (`reload_speed`)
    - 射速 / Rounds per minute (`rounds_per_minute`)
    - 五种姿态的不精准度 / Inaccuracy for five stances (`inaccuracy_aim`, `inaccuracy_lie`, `inaccuracy_move`, `inaccuracy_sneak`, `inaccuracy_stand`)
- **需要安装的模组 / Required Mods**：
  - [TAA](https://www.curseforge.com/minecraft/mc-mods/taczattributeadd)（包含其属性系统）  
- **不安装的后果 / If Missing**：所有涉及 TAA 属性的效果修改（如移动速度、开镜时间、换弹速度等）均不会生效，但其他效果仍正常工作。  
  All attribute modifications related to TAA (move speed, ADS time, reload speed, etc.) will not apply; other effects remain functional.

---

### 3. StaminaFortWeakers

- **联动内容 / Integration**：
  - 部分效果会修改耐力系统属性：
    - 最大耐力 / Max stamina (`generic.max_stamina`)
    - 耐力恢复速度 / Stamina recovery rate (`generic.stamina_recovery_rate`)
  - 涉及的正面/负面效果包括：咖啡因、肾上腺素、肌酸、疲劳、骨折等。  
    Affected positive/negative effects include: caffeine, epinephrine, creatine, fatigue, fractures, etc.
- **需要安装的模组 / Required Mods**：
  - [StaminaFortWeakers](https://modrinth.com/mod/stamina-for-tweakers)
- **不安装的后果 / If Missing**：所有耐力相关的属性修改均无效，但不会导致崩溃或其他问题。  
  All stamina-related attribute modifications will be ignored without crashes or errors.

---

### 4. EnhancedVisuals

- **联动内容 / Integration**：
  - 为**疼痛**效果添加心跳声和低血量视觉特效（`heartbeatin` 声音 + `heartbeat` 低血量视觉）。  
    Adds heartbeat sound and low-health visual (`heartbeatin` + `heartbeat`) for the **Pain** effect.
  - 为**眩晕**效果添加耳鸣声和模糊视觉特效（`ringing` 声音 + `blur` 视觉）。  
    Adds ringing sound and blur visual for the **Dizziness** effect.
- **需要安装的模组 / Required Mods**：
  - [EnhancedVisuals](https://modrinth.com/mod/enhancedvisuals)  
- **不安装的后果 / If Missing**：疼痛和眩晕只有原版的黑暗/混乱效果，不会触发额外的视觉/听觉反馈。  
  Pain and dizziness will only have vanilla darkness/confusion effects, without extra visual/audio feedback.

---

### 5. Spore

- **联动内容 / Integration**：
  - **感染抵抗（Infection Resistance）** 效果能够清除并免疫 Spore 模组的真菌感染效果（`spore:mycelium_ef`）。  
    **Infection Resistance** can clear and immunize against Spore's fungal infection (`spore:mycelium_ef`).
  - 某些医疗包（如强生急救包、My Medic Pro 等）在治疗列表中会增加感染治疗项。  
    Some medical kits (e.g., Johnson First Aid Kit, My Medic Pro) include infection treatment in their priority list.
- **需要安装的模组 / Required Mods**：
  - [Spore](https://modrinth.com/mod/fungal-infectionspore)  
- **不安装的后果 / If Missing**：感染抵抗效果不会做任何事情（但仍然可以给自己施加，无报错）；医疗包的治疗感染选项永远不会被触发。  
  Infection Resistance will do nothing (can still be applied without error); medical kits will never trigger infection treatment.

---

## 属性联动注意事项 / Attribute Integration Notes

对于 **TACZ Attributes**、**TAA** 和 **StaminaFortWeakers**，本模组通过修改实体的**属性修饰符**（Attribute Modifiers）来影响这些模组的属性。  
For **TACZ Attributes**, **TAA**, and **StaminaFortWeakers**, this mod modifies entity **attribute modifiers** to affect their attributes.

- 如果你安装了这些模组，属性修改会自动生效，无需额外配置。  
  If you have these mods installed, attribute modifications apply automatically without extra config.
- 如果你在游戏运行中移除了这些联动模组，已经存在的属性修饰符可能会残留（但不会导致崩溃）。建议在移除联动模组后重启游戏或重新登录。  
  If you remove an integration mod mid-game, lingering attribute modifiers may remain (no crashes). Restart the game or relog to clean up.
- 本模组不会强依赖这些模组的 API，所有联动均通过反射或可选依赖实现，确保在没有这些模组时完全无影响。  
  This mod does not hard-depend on any of these mods' APIs; all integrations use reflection or optional dependencies, ensuring zero impact when missing.

---