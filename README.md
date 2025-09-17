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
