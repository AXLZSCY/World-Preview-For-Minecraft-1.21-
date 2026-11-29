# 移植笔记：实测 API 断点与剩余工作

以下全部结论来自本机对各版本命名 jar 的 `javap` 实测与真实编译报错，不是推断。

## 版本事实

| 版本 | Java | data pack_format | 备注 |
| --- | --- | --- | --- |
| 1.20.6 | 21 | 41 | 上游原支持版本 |
| 1.21 / 1.21.1 | 21 | 48 | |
| 1.21.2 / 1.21.3 | 21 | 57 | |
| 1.21.4 | 21 | 61 | |
| 1.21.5 | 21 | 71 | |
| 1.21.6 | 21 | 80 | |
| 1.21.7 / 1.21.8 | 21 | 81 | |
| 1.21.9 / 1.21.10 | 21 | 88 | version.json 改用 `data_major/data_minor` |
| 1.21.11 | 21 | 94 | |
| 26.1 / 26.1.1 / 26.1.2 | 25 | 101 | 未混淆，无 `client_mappings` |
| 26.2 | 25 | 107 | |
| 26.3 | 25 | 121 | |

正式版共 18 个，与 `versions.json` 一致。

## era 划分（`src/era/<era>`）

| era | 版本 | 已有覆盖层内容 |
| --- | --- | --- |
| f1 | 1.20.6 | 无（common 即 1.20.6 形态） |
| f2 | 1.21 – 1.21.1 | `Ids`（`fromNamespaceAndPath/parse`）、`RenderCompat`（`Tesselator.begin` + `BufferUploader.drawWithShader`） |
| f3 | 1.21.2 – 1.21.3 | 上述 + `CreateWorldScreenAccessor`（`@Invoker("getOrCreateTempDataPackDir")`）+ `Regs/GameRulesCompat/ResourcesCompat/ImageCompat/JsonDirReloadListener` + 注册动态纹理后再 `blit(RenderType::guiTextured, …)` |
| f3b | 1.21.4 | f3 全部 + `GenCompat`（`createStructures` 多一个维度参数）+ `BaseObjectSelectionList`（`getScrollbarPosition → scrollBarX`） |
| f4 | 1.21.5 | 目录就位，待填 |
| f5 | 1.21.6 – 1.21.8 | 目录就位，待填 |
| f6 | 1.21.9 – 1.21.11 | 目录就位 + AW 头改 `official` |
| f7 | 26.1 – 26.1.2 | 目录就位 + AW 头改 `official` |
| f8 | 26.2 | 同上 |
| f9 | 26.3 | 同上 |

## 已核实并已解决的断点

1. **1.21：`ResourceLocation` 构造器被删**（`private` 化）。25 处调用改为 `Ids.of/parse`，era f2 起提供新实现。
2. **1.21：立即模式 BufferBuilder 被重写**。`Tesselator.getInstance().getBuilder()` 消失，`BufferBuilder.begin(...)` / `.vertex(Matrix4f,…)` / `.endVertex()` / `tesselator.end()` 全部消失；改为 `Tesselator.getInstance().begin(Mode.QUADS, DefaultVertexFormat.POSITION_TEX_COLOR)`，`VertexConsumer` 只剩 `addVertex(float,float,float)`（**没有** Matrix4f 重载），矩阵要自己 `pose.transformPosition(new Vector3f(x,y,0))`，最后 `BufferUploader.drawWithShader(buffer.buildOrThrow())`。
3. **Fabric/NeoForge 入口**：Fabric 侧重写为 `ModInitializer` + `FabricLoader.getInstance().getConfigDir()`；NeoForge 侧为 `@Mod("world_preview")` + `FMLPaths.CONFIGDIR` + `SidedThreadGroups.SERVER` 单线程 executor + `ServerLifecycleHooks.handleServerAboutToStart/handleServerStopped`。`loaderSpecificSetup/Teardown` 在两端都退化为空实现（原来只用来通知别的 mod 服务器已启动）。
4. **HSV shader**：`CoreShaderRegistrationCallback` 与 `assets/world_preview/shaders/core/hsv.*` 不再被注册（文件仍在 jar 里，但已无引用），`ColorChooser` 改用两张 `DynamicTexture`。

## 1.21.2 / 1.21.3 的断点（f3，已完成）

> 下面这些在 `f3`/`f3b` 里已经全部改完，1.20.6 – 1.21.4 六个版本全部 `build` 通过。

- `RegistryAccess.registryOrThrow(ResourceKey)` → **`lookupOrThrow`**（报错点：`SampleUtils` 4 处、`PreviewLevel` 1 处、`PreviewContainer` 3 处）。
- `Registry.holders()` 消失（`PreviewContainer:585/663` 取全部生物群系/结构列表处）。
- `LevelStem` 现在通过 `Optional<Holder.Reference<LevelStem>>` 取（`PreviewContainer:515`、`BiomesTab:268`）。
- `new GameRules()` → `new GameRules(FeatureFlagSet)`（`SampleUtils:248`、`DummyServerLevelData:179`）。
- `ReloadableServerResources.loadResources` 签名变为 `(ResourceManager, LayeredRegistryAccess, List<PendingTags<?>>, FeatureFlagSet, CommandSelection, int, Executor, Executor)`。
- `SimpleJsonResourceReloadListener` 改为 **Codec 构造**：`(Codec<T>, String)` / `(HolderLookup.Provider, Codec<T>, String)`，`apply` 的泛型随之改变。`ColormapReloadListener`、`HeightmapPresetReloadListener` 目前仍用 Gson，需要给 `ColorMap.RawColorMap`、`PreviewData.HeightmapPresetData` 补 `Codec`（或改成自建 `SimplePreparableReloadListener<Map<ResourceLocation, JsonElement>>` 手动扫目录，后者跨版本更稳）。
- 列表类里"把滚动条拉回"的 clamp 代码用了 `getScrollAmount/setScrollAmount`，1.21.4 直接把这两个方法删了，只在 1.21.4 需要去掉（本次选择在公共代码里删除这段纯视觉的 clamp，换取所有版本共用一份列表代码）。
- `AbstractWidget#clicked(double,double)` 在 1.21.4 删除，改用 `isMouseOver`。
- `GuiGraphics.setColor(float×4)` 消失；`GuiGraphics.blit(ResourceLocation, …)` 全部改为 **`blit(Function<ResourceLocation, RenderType>, …)`**，即 `blit(RenderType::guiTextured, loc, x, y, u, v, w, h, texW, texH)`。受影响：`OldStyleImageButton:46`、`ToggleButton:53`、`InGamePreviewScreen:74`、`SettingsScreen:93`、`PreviewDisplay:481`。
- `RenderSystem.setShader` 只剩 `setShader(ShaderProgram)` / `setShader(CompiledShaderProgram)` 两个重载，`GameRenderer.getPositionTexColorShader()` 已不存在 —— f2 版 `RenderCompat` 在 f3 完全不能用。f3 的 `RenderCompat` 应改为直接用 `GuiGraphics#blit(RenderType::guiTextured, …)`，不再自己拼顶点。

## 后续版本的断点（javap 实测，尚未实现）

- **1.21.5（f4）**：`BufferUploader` 类整体消失（渲染改走 `RenderSystem.getDevice().createCommandEncoder()` / `RenderPass`）；`GuiGraphics.blit` 的 `ResourceLocation` 重载全部移除，只剩 `Function<ResourceLocation,RenderType>` 系列；`DynamicTexture` 构造器变为 `(Supplier<String>, NativeImage)` / `(String,int,int,boolean)`，`upload()` 语义变化。
- **1.21.6 / 1.21.9（f5 / f6）**：`blit` 首参变成 `RenderPipeline`，但重新保留了 `blit(ResourceLocation/Identifier, int,int,int,int,float,float,float,float)` 便捷重载；`RenderSystem.setShader` 重载数降到 3。
- **1.21.11（f6）**：`ResourceLocation` 类改名为 **`net.minecraft.resources.Identifier`**，`Ids` 与所有类型引用都要换名。
- **26.1 – 26.2（f7 / f8）**：Mojang 不再混淆，Loom 走非混淆模式：插件 id 改 `net.fabricmc.fabric-loom`、去掉 `mappings`、依赖用 `implementation`、AW 头 `official`；Java 25。
- **26.3（f9）**：GUI 框架重写。`GuiGraphics` → **`GuiGraphicsExtractor`**（`pose()` 返回 `Matrix3x2fStack`，文本方法变 `text(...)/centeredText(...)`）；`AbstractWidget` 的 `renderWidget(GuiGraphics,…)` → **`extractWidgetRenderState(GuiGraphicsExtractor,…)` / `extractRenderState`**；鼠标事件改 `MouseButtonEvent` + `MouseButtonInfo`；`Tesselator` 完全消失；`TextureManager`、`DynamicTexture`、`NativeImage` 均不存在（纹理体系换成 `GpuTextureView` / `GpuSampler` / `TextureSetup`）。`RenderSystem.setShader` 在 26.3 已为 0 个重载。

## 剩余工作（按投入排序）

1. f3：改 `lookupOrThrow` / `holders()` 替代 / `LevelStem` Optional / `GameRules(FeatureFlagSet)` / `loadResources` 参数 / 两个 reload listener 的 Codec / 5 处 blit + f3 版 `RenderCompat`。预计一版内可收敛，然后 1.21.2–1.21.4 可一起过。
2. f4 / f5 / f6：渲染层再拆两套（`RenderPipeline` 版与 `RenderPass` 版），`DynamicTexture` 构造器与 `TextureManager` 用法分别适配；`Identifier` 重命名统一走 era 覆盖。
3. f7 / f8：纯构建侧改动 + 类名引用（非混淆下 `ResourceLocation` 早已是 `Identifier` 之前的形态，需实测）。
4. f9：GUI 全量重写（11 个类、约 3000 行），是本工程最大的一块。
5. NeoForge：在能访问 `maven.neoforged.net` 的机器上先跑 `:neoforge-1.20.6:build` 校准 `neoVersion`，再按同样的 era 矩阵推进。
6. 运行期验证：目前只验证了编译与 jar 结构（`fabric.mod.json`、`world_preview.mixins.json`、refmap、AW、`pack.mcmeta` 展开），**没有进游戏验证 mixin 应用与预览渲染**。

## 1.21.5 / 1.21.6 / 1.21.7 / 1.21.8（era f4 / f5）已打通
- f4（1.21.5）：沿用 f3b 的 shim 后错误 84 → 34 → 8 → 0。新增 `TextureCompat`（1.21.5 的 `DynamicTexture` 需要 `Supplier<String>` 调试名）、`PlayerCompat`（`getRespawnDimension/getRespawnPosition` 合并为 `ServerPlayer.RespawnConfig`）、`RenderCompat.enableBlend/disableBlend/enableDepthTest/disableDepthTest`（1.21.5 删掉这些 `RenderSystem` 静态方法）、`PreviewLevel` 覆盖（`levelEvent(Entity,…)` 与 `playSound(Entity,…)` 参数由 `Player` 改为 `Entity`）。
- f5（1.21.6–1.21.8）：`GuiGraphics#pose()` 变成 `Matrix3x2fStack`（`pushMatrix/popMatrix`），`blit` 首参由 `Function<ResourceLocation,RenderType>` 换成 `RenderPipeline`（用 `RenderPipelines.GUI_TEXTURED` + 末位 ARGB），全局 `RenderSystem#setShaderColor` 消失 → `PreviewRender` 改为记住 tint 并在每次 blit 传入；tooltip 从 `Screen#setTooltipForNextRenderPass` 移到 `GuiGraphics#setTooltipForNextFrame(…, mouseX, mouseY)`（新增 `TooltipCompat`，双参重载同时支持 `Component` 与 `Tooltip`，后者用 `toCharSequence`）；`Tab` 新增 `getTabExtraNarration()`（在 PreviewTab/BiomesTab/DimensionsTab/HeightmapTab 里补 `Component.empty()`，非 override 所以旧版本照常编译）。

## 1.21.9 / 1.21.10（era f6）——未完成
以 f5 覆盖层起步后仍有 106 条错误，说明 1.21.9 是**与 26.x 同级的结构断点**，不是小改：
- `ChunkProgressListener/Factory` 整体消失 → `net.minecraft.util.ProgressListener` + `server.level.progress.LevelLoadListener`（`MinecraftServer` 构造末参换为 `LevelLoadListener`；`ServerLevel` 构造直接删掉进度监听参数）
- `Services` 变成 5 参 record（`MinecraftSessionService, ServicesKeySet, GameProfileRepository, UserNameToIdResolver, ProfileResolver`）
- `ProtoChunk` 第 4 参从 `Registry<Biome>` 换成 `PalettedContainerFactory`
- `PlayerList` 构造末参从 `int maxPlayers` 换成 `NotificationService`
- `ServerLevelData` 新增 `setLegacyWorldBorderSettings(Optional<Settings>)` 等抽象方法
- `MinecraftServer#isSingleplayerOwner` 参数类型变为 `NameAndId` 等一批 override 签名变动

## 1.21.9 / 1.21.10（era f6）已打通
按 26.x 的同一套做法单独立档，从 106 条错误收敛到 0。关键改动：
- 引导层：`ChunkProgressListener(Factory)` 整类消失 → `net.minecraft.util.ProgressListener`（5 个方法）+ `server.level.progress.LevelLoadListener`（`start/update/finish/updateFocus`），`MinecraftServer` 构造末参改用后者，`ServerLevel` 构造删掉进度参数。
- `Services` 5 参 record；`ProtoChunk` 第 4 参 `PalettedContainerFactory.create(registryAccess)`；`PlayerList` 末参 `NotificationService`（假列表传 null）。
- `ServerLevelData`：`get/setLegacyWorldBorderSettings`、`LevelData.RespawnData` 的 `getRespawnData/setSpawn`；`PlayerCompat` 改为读 `RespawnConfig.respawnData().globalPos()`。
- `ServerInfo#getMaxPlayers()`、`MinecraftServer#operatorUserPermissionLevel()`、`isSingleplayerOwner(NameAndId)`。
- 列表：`AbstractSelectionList#renderSelection(GuiGraphics,E,int)`；Entry 新增抽象 `renderContent(GuiGraphics,int,int,boolean,float)` → 在 `BaseObjectSelectionList.Entry` 里做桥接（声明旧签名 `render` 供子类 override，再由 `renderContent` 用 `getContentX/Y/Width/Height` 转发），四个列表因此零改动。
- 输入模型：`mouseClicked(double,double,int)` → `mouseClicked(MouseButtonEvent,boolean)`；`onClick/onRelease/onDrag` 同样改吃事件；`Button#onPress(InputWithModifiers)`；`isValidClickButton(MouseButtonInfo)`；`Minecraft#forceSetScreen` → `setScreen`。涉及 ToggleButton、ColorChooser、PreviewDisplay、SeedsList、StructuresList、BiomesList、WGLabel、DimensionsTab、HeightmapTab、InGamePreviewScreen、PreviewTab 共 11 个 f6 覆盖文件。

> （注：部分内容由豆包 AI 生成）