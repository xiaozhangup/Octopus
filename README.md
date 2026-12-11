# Octopus

Powered by ```HAPPYLAND AssiahLand```

## Make E5 Great Again

### 更改列表
```
- 新增获取客户端连接状态的 API (Octopus)
- 新增自定义服务器数据源的 API (Octopus)
- 新增 ComposterProductEvent (Octopus)
- 新增 EntityPortalPreparedEvent (Octopus)
- 新增 EndPortalCreateEvent (Octopus)
- 新增 PlayerMessagePreSendEvent (Octopus)
- 新增按实体类型注册周期回调的 API (Octopus)
- 新增插件间业务 EventBus (Octopus)
- 并行世界 Tick (Octopus)
- 更详细的 Too many chained neighbor updates 报错 (Octopus)
- 修复经验球对离线玩家的引用导致的内存泄漏 (26.4 上游已包含)
- 降低了 ShulkerBullet 的计算频次 (Octopus)
- 禁用了结构生成方块 (Octopus)
- 加载世界时允许指定 UUID (Octopus)
- 新增可选异步世界加载 API (Octopus) (由 AI 完成, 未知可靠性)
- 新增 Hamster 本地异常记录与离线 JSONL 查看器 (Octopus)
- 迁移世界时保留额外的数据 (Octopus)
- 优化空岛情况下的 EnderPortal 扫描逻辑 (Octopus)
- 为聊天和验证使用虚拟线程 (Leaf)
- 优化了一些实体移动的数据包相关 (Leaf)
- 优化了 NearestLivingEntitySensor (Leaf)
- 优化了 getEntities (Leaf)
- 移植 Lithium sleeping block entities (Leaf)
- 重写 entity despawn time (Leaf)
- 优化了 RecipeManager (DivineMC)
- 优化了 Brain 的集合和行为遍历，以及 AttributeMap, GameRule, FluidHeight 的集合 (Leaf)
- 移植 Lithium 的 Brain 记忆状态查询缓存 (Leaf)
- 移除 GateBehavior 中的 Stream 查询 (Leaf)
- 优化 checkInsideBlocks 的区块查询和效果收集 (Leaf)
- 移植 Sakura 的方块遍历和单轴移动扫描优化 (Leaf)
- 缓存物品最大堆叠数量 (Leaf)
- 优化了 SetClosestHomeAsWalkTarget's poi finding (Leaf)
- 优化了 PoiAccess visited section tracking (Leaf)
- 防止 NaturalSpawner 过多次尝试 (Leaf & Paper-PR)
- 更快的物品或实体的序列化 (Paper-PR)
- 新增获取每个世界 MSPT 的 API (SparklyPaper)
- 新增区块热度统计 API (KioCG)
- 使用平台自带的 Math 方法 (Gale)
```

Hamster 的配置、JSONL 格式和离线查看方法见 [hamster/README.md](hamster/README.md)。
