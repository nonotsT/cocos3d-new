# 🎮 Cocos Creator 3D 阵营战斗系统模板

> 一个可扩展的 3D 游戏基础框架，支持敌我识别、AI 自动攻击、子弹系统、AOE 技能，并预留血条、音效、粒子、召唤、技能冷却等扩展接口。

🚀 适用于：MOBA、塔防、ARPG、策略类游戏原型开发  
🎯 引擎版本：Cocos Creator 3.8.3 或更高（3D 项目）  
📁 仓库结构清晰，支持快速扩展

---

## 📦 功能特性

- ✅ **阵营系统（Faction）**：区分 Player / Enemy / Neutral
- ✅ **AI 自动寻敌**：自动锁定最近敌人并攻击（跳过友军）
- ✅ **子弹系统**：基于对象池的高性能子弹发射
- ✅ **AOE 技能系统**：范围伤害支持（可扩展）
- ✅ **对象池管理**：避免频繁创建销毁，提升性能
- 🔮 **预留扩展接口**：
  - UI 血条显示
  - 音效播放系统
  - 粒子特效管理
  - 召唤单位系统
  - 技能冷却（Cooldown）机制

---

## 🧱 项目结构
assets/
├── Scripts/                    # TypeScript 脚本
│   ├── AI/                     # AI 控制与寻敌
│   ├── Combat/                 # 攻击、子弹、AOE
│   ├── Components/             # 基础组件（阵营、血量）
│   ├── Managers/               # 对象池、音效、粒子等管理器
│   └── Utils/                  # 工具类（如 EventBus）
├── Prefabs/                    # 预制体
│   ├── PlayerAI.prefab         # 己方 AI 单位
│   ├── Enemy.prefab            # 敌方单位
│   ├── Bullet.prefab           # 子弹预制体
│   └── BombExplosion.prefab    # AOE 爆炸特效（占位）
├── Scenes/
│   └── GameScene.scene         # 主场景，含 AI 与敌人
└── Resources/                  # 动态加载资源
