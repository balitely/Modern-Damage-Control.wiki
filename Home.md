Welcome to the Modern-Damage-Control wiki!
# 现代伤害控制 (Modern Damage Control) - 中文 / English

> 一个为 Minecraft 带来真实部位伤害、先进护甲机制和战术医疗系统的模组。
> A mod that brings realistic body parts damage, advanced armor mechanics, and a tactical medical system to Minecraft

目录 / Table of Contents

### 核心机制 / Core Mechanics

- **游戏模式 / Damage Models** – 硬核模式 vs 轻量模式 / Hardcore vs Soft mode

- **部位伤害与生命 / Body Part Health**  
  - 身体部位划分 (头、胸、胃、四肢) / Body parts (head, chest, stomach, limbs)  
  - 部位血量系统 / Part health system  
  - 查看部位血量命令 (`/moderndamage parthealth`) / Command to check part health
- **护甲与穿透 / Armor & Penetration**  
  - 护甲机制 (基础、动态等级、耐久损耗) / Armor basics, dynamic protection, durability loss  
  - 穿透值与钝伤计算 / Penetration value & blunt damage calculation  
  - 天然护甲 (生物属性) / Natural armor (mob attributes)  
  - 自定义护甲配置 (`armor_properties.json`) / Custom armor config
- **伤害类型与结算 / Damage Types & Calculation**  
  - 子弹、爆炸、跌落等伤害的分配逻辑 / Damage distribution for bullets, explosions, fall, etc.  
  - 溢出伤害机制 / Overflow damage to chest
- **药水效果与交互 / Effect Interactions**  
  - 止痛、凝血、抗感染、抗眩晕等效果 / Pain suppression, coagulation boost, infection resistance, dizziness resistance  
  - 兴奋剂与副作用 (肾上腺素、咖啡因、莫达非尼等) / Stimulants & side effects (epinephrine, caffeine, modafinil…)

### 物品全览 / Item List

- **伤口处理类 / Wound Care** – 纱布、止血带、夹板、缝合工具 / Gauze, tourniquet, splint, sutures
- **口服药品 / Oral Medication** – 布洛芬、曲马多、肌酸、咖啡因片、莫达非尼、阿莫西林等 / Ibuprofen, tramadol, creatine, caffeine, modafinil, amoxicillin…
- **静脉输液 / IV Fluids** – 生理盐水、林格氏液、白蛋白、血浆等 / Saline, Ringer‘s, albumin, plasma…
- **医疗包 / Medical Kits** – 各种急救包的效果 / Effects of various first-aid kits
- **自动注射器 / Auto-Injectors** – 肾上腺素、吗啡、阿托品 / Epinephrine, morphine, atropine

### 高级指南 / Advanced Guides

- **服务器管理员手册 / Server Admin Guide**  
  - `entity_config.json` 详解 (自定义生物部位、天然护甲) / Entity hitbox config  
  - `armor_properties.json` 详解 (自定义护甲防护等级) / Custom armor protection values  
  - 全局配置调优 (`moderndamage.json5`) / Global config tuning
- **整合包作者指南 / Modpack Integration**  
  - 如何平衡战斗难度 / Balancing combat  
  - 与 TACZ、Stamina、EnhancedVisuals 等模组的联动 / Compatibility with TACZ, Stamina, EnhancedVisuals…

### 开发与贡献 / Development

- **模组 API 与事件** / API & Events (`ArmorHitEvent`, `GetArmorLevelEvent`…)

*本 Wiki 采用中英文混合编写，中文在前，英文在后，方便不同语言玩家对照阅读。*  
*This wiki is written bilingually (Chinese + English) for easy reference.*