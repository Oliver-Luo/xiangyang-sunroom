# 向阳 · XiangYang

### 这套房，冬天能晒到太阳吗？

> **v3.0.0 · PICO Space Program 2026（Unity 空间应用创作赛道）** · Unity 6 (`6000.3.25f1`) + PICO Unity Spatial (`SpatialAdapter` `6.3.0`)  
> **免责声明**：天文几何日照模拟 · 仅供参考，不构成购房或建筑日照合规依据  
> [中文](#中文) · [3 分钟评委体验指南](#3-分钟评委体验指南) · [天文算法精度核验表](#天文日照算法精度核验表3-城--4-节气) · [100 分评审证据索引](#官方-100-分评审细则--可核验证据索引表) · [实拍画廊](#实拍与功能展示画廊) · [English](#english-executive-summary)

![向阳 主视觉海报](docs/preview/landscape.png)

> **🔓 完整 MIT Unity 6 开源源码与纯离线 NOAA/Spencer 天文求解器直达（强烈推荐评委查阅）**  
> 本仓库（`Oliver-Luo/xiangyang-sunroom`）为 **Vibe Lab Method B 云构建 Android Gradle 导出发布仓**（含预烘焙 `SpatialAdapterExport/` GLB、实拍画廊与 52.8s 演示视频，可直接云端/本地 `:launcher:assembleRelease`）。  
> 《向阳》的**全部 Unity 6 (`6000.3.25f1`) 工程源码**——包含 **10 个 100% 原创 C# 文件（0 模板脚本）：纯离线双精度 NOAA/Spencer 天文求解器、解析光斑与对面 18 层楼射线遮挡引擎、0–4m+ 黄铜进深尺与冬夏瞬切总控、0-HLSL 双空间建筑沙盘构建器与自动化验证套件**——已全部以 **MIT 协议** 开源于伴生源码仓：**[github.com/Oliver-Luo/xiangyang-sunroom-unity](https://github.com/Oliver-Luo/xiangyang-sunroom-unity)**（附 [`SECONDARY_DEVELOPMENT_GUIDE.md`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/SECONDARY_DEVELOPMENT_GUIDE.md) 与 [`THIRD_PARTY_ASSETS.md`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/THIRD_PARTY_ASSETS.md)）。

### 核心可复用开源模块直达（Permanent Source Permalinks）

| 开源模块 / Module | 一键直达源码 / Permalink | 工程实现要点 |
| --- | --- | --- |
| **1. 纯离线 NOAA/Spencer 天文与真太阳时求解器** | [`SolarAstronomy.cs`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/Assets/XiangYang/Scripts/Sim/SolarAstronomy.cs) | 双精度太阳赤纬、高度角、无奇异点方位角与均时差不动点真太阳时求解（锁定误差 `< 0.001 min`、0 网络、0 地图、0 B GC） |
| **2. 解析光斑投影、18 层楼遮挡与买房采光评级引擎** | [`SunPatchProjector.cs`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/Assets/XiangYang/Scripts/Sim/SunPatchProjector.cs) | 零阴影贴图、零物理射线、零自定义 HLSL；解析裁切对面 18 层楼遮挡子窗洞，实时计算地板/墙面/家具光斑、10 分钟步长分段日照、`S/A/B/C` 买房采光评级、最长连续「最佳晒被时段」与夏至西晒热负荷 |
| **3. `0–4m+` 黄铜进深尺、右墙评级诊断牌与冬夏瞬切总控** | [`XiangYangController.cs`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/Assets/XiangYang/Scripts/Visual/XiangYangController.cs) | `0–4.0 m` 黄铜地板进深尺（`4m+` 止档 + 青色退潮对照带）、右墙胡桃木黄铜「买房采光评级诊断牌」、3F 双段日照时间轴、一键冬夏瞬切真太阳时锁定与全拖拽 `0 B` GC 运行时总控 |
| **4. 0-HLSL Shared / Full 双空间建筑沙盘构建器** | [`XiangYangSceneBuilder.cs`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/Assets/Editor/XiangYangSceneBuilder.cs) | 严格 `0` 自定义 HLSL、`34/34` 共享材质，一键烘焙 1:1 Full Space 客厅（含 7 件实雕 PBR 软装与右墙诊断牌）与 `0.90×` 严格等比 Shared Space 桌案建筑剖面沙盘 + 3D 太阳轨迹弧 |
| **5. 自动化 `BuildAndVerify` 天文精度、评级与零 GC 套件** | [`XiangYangVerifier.cs`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/Assets/Editor/XiangYangVerifier.cs) | 覆盖北/上/乌鲁木齐天文精度、买房采光评级（Gate 1j：22F S 级 vs 3F B 级）、3F/22F 分段遮挡、100 次双空间切换、`SharedVolume` 零越界、`19/19` 清晰中文 UI 与 `4,380` 次拖拽 `0 B` GC 验证 |

---

## 中文

### 产品定位与读数透明说明

- **精准定位——「朝向、城市与楼层采光决策可视化仪」**：《向阳》面向买房、租房与书桌/沙发布局前的空间采光直觉判断，基于纯离线天文几何与标准全景窗客厅模型，直观对比 **中国 8 座代表城市（北京、上海、广州、深圳、成都、哈尔滨、乌鲁木齐、拉萨）× 5 种朝向（正南 / 东南 / 西南 / 正西 / 正东）× 3 档楼层遮挡（22F / 10F / 3F）× 全年 365 天** 的日照变化。它是一款轻量、离线、可跨城横评的采光可视化仪，**并非 3D 房产 LiDAR 户型扫描仪或建筑日照合规测绘工具**（零地图、零网络、零隐私采集，界面底栏常驻免责声明：**天文几何日照模拟 · 仅供参考，不构成购房或建筑日照合规依据**）。
- **`0–4m` 黄铜地板进深尺与 `4.38m(4m+)` 透明读数说明**：标准客厅净深 `4.40 m`（地板接收面有效裁剪进深上限 **`4.38 m`**），沙发与茶几间铺设 **`0–4.0 m` 黄铜建筑进深尺**并在末端设 `4m+` 双线止档。当冬至低仰角阳光直射超过 `4.0 m`（如北京冬至正午实测 `4.38 m` 抵近后墙且照亮后墙）时，金色进度条与青色退潮标落于 `4m+` 止档处，同时 32pt 置顶主结论透明标示精确数值 **`4.38m(4m+)`**，标尺视觉边界与真实进深数字一目了然。

### v3.0.0 核心亮点
- **右墙「买房采光评级诊断牌」（v3.0.0 全新）**：胡桃木黄铜展板实时输出 **`S / A / B / C` 采光评级与百分制得分**、冬至日照时长、最长连续 **「最佳晒被时段」**、夏至 **西晒热负荷（低/中/强）** 与直白购房结论——高层 `22F` 亮金条 **`★ S 级 · 黄金采光 (100分)`**（`最佳晒被 07:50-16:40`），切至低层 `3F` 即降为青条 **`★ B 级 · 采光一般 (56分)`**（`最佳晒被 14:40-16:40`），零材质克隆、零 GC。
- **窗台晒太阳橘猫 + 黄铜赤道浑天仪日晷（7 件实雕 PBR 软装，`93,114` 面）**：在原有 5 件客厅 PBR 家具基础上，由 **PICO AI Generation Service** 辅助创作 2 件标志性窗台 Hero 实雕模型——左窗台燕麦针织垫上的**蜷睡晒太阳橘猫**（`11,208` 面）与右窗台**黄铜赤道浑天仪日晷**（`11,850` 面），冬夏阳光实时扫过窗台猫背与铜环；Full Space HUD 视距重构实现 `100%` 零裁切与 `19/19` 清晰中文排版。
- **一键「冬夏瞬切」+ 地板青色退潮带 + 32pt 置顶主结论**：点击面板「冬夏瞬切」，自动锁定同一当地真太阳时刻（均时差反向补偿精度 **`< 0.001 min`**），冬至 `4.38m(4m+)` 暖阳满室瞬间退回夏至 `0.69m (-3.69m)` 窗边浅带（同机位 **`6.35×`** 进深落差），地板同步保留青色冬至对照带与清晰数值差值。
- **真实分段日照时间轴 + 对面 18 层楼遮挡诊断**：从高层 `22F` 切至低层 `3F（对面 18 层 · 距 25m）`，时间轴真实拆出**上午/下午两段独立直射金条与正午遮挡断层**（北京冬至日照由 `9.0h` 降至 `4.3h`）；支持正西 `17:30` 午后强西晒落日预警。
- **Shared Space 桌案剖面沙盘 ↔ Full Space 1:1 客厅双空间**：一键在 **Unconstrained Full Space（1:1 人尺客厅）** 与 **Constrained Shared Space（`1.44m × 1.08m × 1.152m`、`0.90×` 严格等比零拉伸桌案剖面盒 + 胡桃木/黄铜剖面切边 + 冬/春秋/夏三道 3D 太阳轨迹弧）** 间切换，全三维包围盒严格收拢于 `SharedVolume` 边界内。

---

## 3 分钟评委体验指南

| 时段 | 体验路径与核心观察点 | 评委直观收获 |
| --- | --- | --- |
| **0 – 10 秒** | **Full Space 一键「冬夏瞬切」**：进入 1:1 北京正南 22F 冬至客厅，直接点击底部面板 **「冬夏瞬切」** 按钮，观察 `4.38m(4m+)` 满室冬阳瞬间退回夏至 `0.69m (-3.69m)` 窗边浅带，地板浮现**青色冬至退潮对照带**，顶部 32pt 结论横幅实时显示 `直射进深 0.69m (冬至4.38m, -3.69m) · 停在窗边` | 10 秒直观体会 **6.35×** 冬夏进深落差与真太阳时锁定（误差 `< 0.001 min`），瞬间解答「冬天晒不晒得到沙发、夏天暴不暴晒」 |
| **10 – 60 秒** | **22F → 3F 遮挡诊断 + 西晒与跨城纬差**：<br>1. 点击楼层切换 **高层 22F → 低层 3F（对面 18 层 · 距 25m）**，观察对面楼瞬间挡住正午阳光、底部日照时间轴真实裂变为**上午/下午两段与正午遮挡断层**（`9.0h → 4.3h`）。<br>2. 切换朝向至 **正西** 并拖动至 `17:30` 体验暖橘落日与**午后西晒预警**；切换城市至 **广州**（夏至太阳过天顶偏北，正南窗直射 `0.00 m`）或 **乌鲁木齐**（真太阳正午 `14:07` 北京时间） | 看到“楼层/对面楼遮挡”“西晒”“南北纬度与东西经度差”在空间里立刻具象化 |
| **60 – 180 秒** | **Shared Space 桌案剖面沙盘 + 3D 太阳轨迹弧**：点击 **「缩回桌案沙盘」** 切入 Shared Space 剖面沙盘，从上帝视角审视胡桃木/黄铜建筑剖面切边、对面高楼射线物理截断以及悬浮上空的**冬/春秋/夏三道 3D 太阳轨迹弧**（可与 PICO OS 系统窗口自由同屏）；开启 **「四季延时」** 观看 14 秒锁定真太阳时的全年巡演 | 完整感受「先看桌案沙盘全局规律，再步入 1:1 客厅亲身体验」的双空间设计价值 |

### ADB 快捷评审命令（PICO 真机 / 模拟器）
```bash
# 一键触发北京冬至 4.38m -> 夏至 0.69m 瞬切对照（含青色地板退潮带）
adb shell am start -n com.oliverluo.xiangyang/com.unity3d.player.SpatialAdapterPlayerActivity --es xiangyang_mode solstice_flip_once

# 直达核心验证场景
adb shell am start -n com.oliverluo.xiangyang/com.unity3d.player.SpatialAdapterPlayerActivity --es xiangyang_mode winter_noon
adb shell am start -n com.oliverluo.xiangyang/com.unity3d.player.SpatialAdapterPlayerActivity --es xiangyang_mode summer_noon
adb shell am start -n com.oliverluo.xiangyang/com.unity3d.player.SpatialAdapterPlayerActivity --es xiangyang_mode occlusion_3f
adb shell am start -n com.oliverluo.xiangyang/com.unity3d.player.SpatialAdapterPlayerActivity --es xiangyang_mode west_sunset
adb shell am start -n com.oliverluo.xiangyang/com.unity3d.player.SpatialAdapterPlayerActivity --es xiangyang_mode tabletop_shared
```

---

## 天文日照算法精度核验表（3 城 × 4 节气）

直接基于伴生源码仓 `v3.0.0` C# 源码（[`SolarAstronomy.cs`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/Assets/XiangYang/Scripts/Sim/SolarAstronomy.cs)、[`SunPatchProjector.cs`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/Assets/XiangYang/Scripts/Sim/SunPatchProjector.cs)、`XiangYangTypes.cs`），将正午太阳高度角与室内直射进深与标准教科书赤纬公式（$\delta \in \{0^\circ, \pm 23.44^\circ\}$，$\alpha_{\text{std}} = 90^\circ - |\varphi - \delta|$）逐项交叉核验：

- **测试条件**：正南朝向（$180^\circ$）、高层开阔 `22F`（无遮挡）、各城市当地真太阳正午（时角 $HA = 0.00^\circ$）；纯晴空直射平行光束几何投影（不含大气折射、云层散射、玻璃透射衰减与外挑阳台遮檐）。
- **标准客厅几何**：净宽 `3.80 m` × 进深 `4.40 m` × 层高 `2.80 m`；全景窗宽 `2.20 m`、窗台高 `0.75 m`、窗顶过梁高 `2.35 m`；地板投射接收面 `y = 0.012 m`，室内地板裁剪最大直射进深为 **`4.38 m`**（理论无裁剪公式 $D_{\text{theo}} = 2.338 / \tan\alpha$，超限时多余光斑投射到后墙）。

| 城市（纬度 / 经度） | 节气（P5 `dayOfYear`） | 真太阳正午（北京时间） | P5 赤纬 $\delta$ | 标准赤纬 $\delta_{\text{std}}$ | P5 正午仰角 $\alpha$ | 标准仰角 $\alpha_{\text{std}}$ | 仰角偏差 $\Delta\alpha$ | P5 室内地板进深（未裁剪理论值） | 标准公式进深（4.38m 室深裁剪 / 未裁剪） | 物理现象 / 备注 |
| --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **北京**（39.9042°N, 116.4074°E） | 春分（79 / 3月20日） | 12:23 | -0.45° | 0.00° | 49.64° | 50.10° | -0.45° | **1.99 m**（1.99 m） | 1.96 m / 1.96 m | 光斑覆盖茶几与地毯中段 |
| **北京**（39.9042°N, 116.4074°E） | **夏至**（172 / 6月21日） | 12:16 | +23.45° | +23.44° | **73.55°** | 73.54° | **+0.01°** | **0.69 m**（0.69 m） | 0.69 m / 0.69 m | 退潮停在窗边；与冬至成 **6.35×** 进深差 |
| **北京**（39.9042°N, 116.4074°E） | 秋分（265 / 9月22日） | 12:07 | +0.64° | 0.00° | 50.73° | 50.10° | +0.64° | **1.91 m**（1.91 m） | 1.96 m / 1.96 m | 均时差提前，正午早于春分 16 min |
| **北京**（39.9042°N, 116.4074°E） | **冬至**（355 / 12月21日） | 12:12 | -23.42° | -23.44° | **26.68°** | 26.66° | **+0.02°** | **4.38 m**（4.65 m） | 4.38 m / 4.66 m | 满室直射抵后墙（标尺 `4m+`，读数 `4.38m(4m+)`），沙发有阳光 |
| **上海**（31.2304°N, 121.4737°E） | 春分（79 / 3月20日） | 12:02 | -0.46° | 0.00° | 58.31° | 58.77° | -0.46° | **1.44 m**（1.44 m） | 1.42 m / 1.42 m | 经度近 120°E，真太阳正午接近 12:00 |
| **上海**（31.2304°N, 121.4737°E） | **夏至**（172 / 6月21日） | 11:55 | +23.45° | +23.44° | **82.22°** | 82.21° | **+0.01°** | **0.32 m**（0.32 m） | 0.32 m / 0.32 m | 极高仰角，光带紧贴窗台内沿 |
| **上海**（31.2304°N, 121.4737°E） | 秋分（265 / 9月22日） | 11:47 | +0.64° | 0.00° | 59.41° | 58.77° | +0.64° | **1.38 m**（1.38 m） | 1.42 m / 1.42 m | 光斑前缘略触茶几区 |
| **上海**（31.2304°N, 121.4737°E） | **冬至**（355 / 12月21日） | 11:52 | -23.42° | -23.44° | **35.35°** | 35.33° | **+0.02°** | **3.30 m**（3.30 m） | 3.30 m / 3.30 m | 未触及 4.38 m 后墙上限，深照沙发与客厅中后部 |
| **广州**（23.1291°N, 113.2644°E） | 春分（79 / 3月20日） | 12:35 | -0.45° | 0.00° | 66.42° | 66.87° | -0.45° | **1.02 m**（1.02 m） | 1.00 m / 1.00 m | 位于 120°E 以西 6.74°，正午偏晚约 27 min |
| **广州**（23.1291°N, 113.2644°E） | **夏至**（172 / 6月21日） | 12:28 | +23.45° | +23.44° | **89.68°** | 89.69° | **-0.01°** | **0.00 m**（0.00 m） | 0.00 m / 0.00 m | **北回归线以南**：正午太阳位于天顶偏北 0.32°（方位角 0°），正南窗无直射入室 |
| **广州**（23.1291°N, 113.2644°E） | 秋分（265 / 9月22日） | 12:20 | +0.63° | 0.00° | 67.50° | 66.87° | +0.63° | **0.97 m**（0.97 m） | 1.00 m / 1.00 m | 近窗浅光带 |
| **广州**（23.1291°N, 113.2644°E） | **冬至**（355 / 12月21日） | 12:25 | -23.42° | -23.44° | **43.45°** | 43.43° | **+0.02°** | **2.47 m**（2.47 m） | 2.47 m / 2.47 m | 冬至仍达 43.45° 仰角，直射进深 2.47 m |

**核验要点**：
1. **二至日精度 `±0.02°` / 进深误差 `0.00 m`**：三城冬至、夏至正午仰角偏差均在 `±0.02°` 以内、室内直射进深与标准三角公式完全一致；广州夏至处于北回归线以南（`23.13°N < 23.44°N`），求解器正确判定正午太阳位于天顶偏北 `0.32°`（方位角 `0.0°`），正南窗直射进深精确输出 **`0.00 m`**。
2. **二分日日历日量化说明**：采用固定 365 天平年日序（春分 `day=79` / 秋分 `day=265`），相对 Spencer 零赤纬瞬时点存在 `-0.45° / +0.64°` 已知平年日序偏移，对应地板进深差异仅 **`2–5 cm`**。
3. **一键「冬夏瞬切」真太阳时锁定**：反向补偿冬夏至间 `3.50 min` 均时差漂移，切换前后真太阳时误差 **`< 0.001 min`**（北京冬至 `12:12` ↔ 夏至 `12:16`，同为真太阳正午 $HA = 0.00^\circ$）。

---

## 官方 100 分评审细则 · 可核验证据索引表

> 以下仅列出可由评委直接点击核验的源码路径、架构事实、实测数据与运行证据，不含任何主观自评分数。

| 官方评审维度 | 本作可核验证据与索引 |
| --- | --- |
| **创新（25 分）** | • **将日常看房/租房采光痛点转化为空间计算原生物理仪器**：不用平面户型图空喊「南北通透」，而是用双精度天文几何 + 一键冬夏瞬切青色退潮带 + 3F 真实分段遮挡，10 秒看穿全年采光真相。 |
| **功能设计（25 分）** | • **8 城 × 5 朝向 × 3 档楼层 × 365 天全维度对比**：[`SolarAstronomy.cs`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/Assets/XiangYang/Scripts/Sim/SolarAstronomy.cs) + [`SunPatchProjector.cs`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/Assets/XiangYang/Scripts/Sim/SunPatchProjector.cs) 实测二至日仰角误差 `±0.02°`、进深误差 `0.00 m`、广州北回归线 `0.00 m` 零奇点、3F 遮挡 `0.00 m² (4.3h)` vs 22F `6.40 m² (9.0h)` 与正西 `17:30` 西晒预警。<br>• **诚实边界与合规设计**：明确界定为采光决策可视化仪而非 3D 扫描仪，纯离线零地图/零网络，HUD 与文档常驻免责声明。 |
| **界面视觉（15 分）** | • **建筑摄影级 0-HLSL 光学表现**：方向性墙顶冷暖分区、4% 锐边光斑、家具解析移动地影、7 件由 **PICO AI Generation Service** 辅助创作的原创 PBR 模型（含窗台晒太阳橘猫与黄铜赤道浑天仪日晷，总计 `93,114` 面）与胡桃木/黄铜建筑剖面切边（`DioramaSectionCaps`）。<br>• **一眼读懂的空间仪表**：右墙胡桃木黄铜「买房采光评级诊断牌」（`S/A/B/C` 动态色条 + 晒被时段 + 西晒热负荷）、`0–4m` 黄铜地板进深尺（`4m+` 止档 + 青色对照带）、真实分段日照时间轴与 32pt 置顶主结论横幅。 |
| **交互体验（15 分）** | • **赛道与双空间架构诚实说明**：本作属于 **Track 2（Unity 空间应用创作赛道）**，基于 Unity 6 + PICO `SpatialAdapter` 双 `SpatialCamera`（[`XiangYangSceneBuilder.cs`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/Assets/Editor/XiangYangSceneBuilder.cs)），原生同时支持 **Constrained Shared Space（`0.90×` 严格等比桌案建筑剖面沙盘，可与 PICO OS 其他窗口共存）** 与 **Unconstrained Full Space（1:1 沉浸客厅）**。<br>• **零眩晕与零 GC 丝滑操控**：固定舒适站位无摇杆移动；[`XiangYangVerifier.cs`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/Assets/Editor/XiangYangVerifier.cs) 实测 Shared ↔ Full 连续 `100/100` 次切换无异常、全年 `4,380` 次日期/时刻拖拽 **`0 B` GC**、`19/19` NativeText 零裁切。 |
| **完成度与开源（10 分）** | • **双仓完整 MIT 开源**：发布仓 `Oliver-Luo/xiangyang-sunroom` 直接可云构建；伴生 Unity 6 源码仓 **[`Oliver-Luo/xiangyang-sunroom-unity`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity)** 公开全部 10 份 100% 原创 C# 文件（0 模板脚本）、[`SECONDARY_DEVELOPMENT_GUIDE.md`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/SECONDARY_DEVELOPMENT_GUIDE.md) 与 [`THIRD_PARTY_ASSETS.md`](https://github.com/Oliver-Luo/xiangyang-sunroom-unity/blob/main/THIRD_PARTY_ASSETS.md)。<br>• **严格 SpatialAdapter 预算合规**：`0` 自定义 HLSL、`34/34` 共享材质、`0` 运行时 `Instantiate()`、全 3D 包围盒严格收拢于 `SharedVolume` 边界内。 |
| **路演表现（10 分）** | • 配备 **52.8 秒实机演示视频**（`assets/demo.mp4`）、5 张高辨识度对比/实拍图，以及一键「冬夏瞬切」「四季延时」与 7+ 快捷 ADB 演示模式，现场 30 秒即可完成冬夏对照 + 3F 遮挡 + Shared 沙盘全展示。 |

---

## 实拍与功能展示画廊

> 以下画面均取自 **PICO OS 6 模拟器真实运行截屏**（`v3.0.0`）：

| | |
| --- | --- |
| ![三步看穿户型采光真相总览](docs/preview/detail-1.png)<br>**三步采光诊断**：右墙 `S/A/B/C` 买房评级诊断牌 + 一键冬夏瞬切（`6.35×` 落差）、Shared Space 桌案建筑剖面盒与低层 3F 降级诊断 | ![北京冬至 4.38m vs 夏至 0.69m 同机位对比](docs/preview/detail-2.png)<br>**同一客厅 6.35 倍日照落差**：冬至仰角 `26.7°` 直射进深 `4.38m(4m+)` 满铺橘猫与沙发，夏至仰角 `73.5°` 退回窗边 `0.69m` |
| ![黄昏正西强西晒与 MIT 开源伴生仓](docs/preview/detail-3.png)<br>**正西强西晒与开源算法**：右墙实时亮起 B 级强西晒提示、7 件实雕 PBR 软装与 MIT 伴生仓 `Oliver-Luo/xiangyang-sunroom-unity` | ![模拟器实拍：低层 3F 遮挡降级 B 级诊断](docs/preview/detail-4.png)<br>**PICO OS 6 实拍 · 低层 3F 遮挡降级**：对面 18 层高楼正午截断，右墙青条亮起 `★ B 级 · 采光一般 (56分)` 与 `最佳晒被 14:40-16:40` |

![模拟器实拍：冬至午后暖阳、右墙 S 级评级牌与窗台橘猫日晷](docs/preview/detail-5.png)
*PICO OS 6 实拍 · `v3.0.0` 1:1 沉浸客厅：右墙胡桃木黄铜「买房采光评级诊断牌」亮起金条 `★ S 级 · 黄金采光 (100分)`，窗台蜷睡晒太阳橘猫与黄铜赤道浑天仪日晷实时受光，底部 HUD 100% 零裁切。*

---

## English Executive Summary

### Will this apartment get winter sunlight?

**XiangYang (`《向阳》`, v3.0.0)** is an offline **spatial daylight decision visualizer** built for **PICO Space Program 2026 (Track 2: Unity Spatial App)** with **Unity 6 (`6000.3.25f1`) + PICO Unity Spatial (`SpatialAdapter` `6.3.0`)**.

> **Open-Source Companion Repository (MIT License)**: This repository (`Oliver-Luo/xiangyang-sunroom`) is the **Method B Vibe Lab cloud-build Android Gradle export** with pre-baked `SpatialAdapterExport/` GLBs and a 52.8 s demo video. The complete Unity 6 source project — all **10 original C# files** (zero template boilerplate), the double-precision offline NOAA/Spencer solar solver, analytic sun-patch, 18-story neighbor occlusion & buyer daylight rating engine, dual-space architectural scene builder, and automated verification suite — is publicly open-sourced under MIT at **[github.com/Oliver-Luo/xiangyang-sunroom-unity](https://github.com/Oliver-Luo/xiangyang-sunroom-unity)**.

### Key Highlights (`v3.0.0`)
- **Right-Wall Buyer Daylight Rating Plaque (`S / A / B / C`)**: An architectural walnut-and-brass diagnostic board dynamically computes a 0–100 score, winter solstice hours, longest continuous quilt-drying window, and summer west-sun thermal load (Gold `★ S 级 · 黄金采光 (100分)` on Beijing South 22F vs Cyan `★ B 级 · 采光一般 (56分)` on occluded 3F) with zero material cloning and zero GC allocations.
- **7 Original PBR Hero Models (`93,114` Tris)**: Expanded with two sunlit bay-windowsill focal sculptures created with **PICO AI Generation Service** — a curled sleeping ginger cat on an oatmeal knit cushion (`11,208` tris) and a brass equatorial armillary sundial (`11,850` tris) — alongside five living-room furniture heroes and a `100%` unclipped HUD (`19/19` crisp NativeText elements).
- **One-Tap Winter ↔ Summer Solstice Flip (`< 0.001 min` True-Solar-Time Lock)**: Tap **「冬夏瞬切」** to hold exact local true solar time (compensating the `3.50 min` Equation-of-Time shift) and snap Beijing South 22F from Winter Solstice `4.38m(4m+)` straight to Summer Solstice `0.69m (-3.69m)` — leaving a cyan retreat comparison rail along the floor.
- **Verified Astronomical Accuracy (`±0.02°` / `0.00 m` Solstice Error)**: Cross-checked across Beijing, Shanghai, and Guangzhou × 4 solar terms (`±0.02°` solstice altitude error, `0.00 m` floor-depth error, and a verified Tropic of Cancer Guangzhou Summer Solstice `0.00 m` south-window check with sun `0.32°` north of zenith).
- **18-Story Neighbor Occlusion & Dual `SpatialCamera` Shared/Full Space**: Switching `22F → 3F` splits the daylight timeline into real morning and afternoon gold segments with a noon occlusion gap (`9.0h → 4.3h`). Toggle seamlessly between **Unconstrained Full Space** (1:1 walk-in sunlit room) and **Constrained Shared Space** (`1.44 m × 1.08 m × 1.152 m`, exact `0.90×` uniform cutaway diorama with 3D seasonal solar arcs coexisting alongside PICO OS windows). Strictly **`0` custom HLSL**, `34/34` shared materials, `100/100` space-switch stress passes, and **`0 B` GC** across `4,380` annual scrub updates.

---

## PICO Space Program 2026 五作作品集 · Project Portfolio

| 作品 / App | 赛道 / Track | 发布与开源源码仓 / Repositories | 一句话介绍 / Summary |
| --- | --- | --- | --- |
| **《穿窗》ChuanChuang** | Track 1 · PICO Spatial | [Oliver-Luo/chuanchuang](https://github.com/Oliver-Luo/chuanchuang)（完整 Kotlin 源码 · [`EXTENDING.md`](https://github.com/Oliver-Luo/chuanchuang/blob/main/EXTENDING.md)） | 三八度金属框九窗立体环奏、3D 跨窗彗星光带、32 关谜题与风铃/古琴双音色 |
| **《阈界 LIMEN》** | Track 3 · OpenXR VR | 发布仓 [Oliver-Luo/limen-vr](https://github.com/Oliver-Luo/limen-vr) · Unity 源码仓 [Oliver-Luo/limen-vr-unity](https://github.com/Oliver-Luo/limen-vr-unity)（18 枚立体 Shader） | 穿过这扇门，空间不再成立——非欧三门同框、9,982 面雪花石膏天空之手、6 大跨门剧场与 64 MB 极净包体 |
| **《时空果冻》TimeJelly** | Track 2 · Unity Spatial | 发布仓 [Oliver-Luo/timejelly](https://github.com/Oliver-Luo/timejelly) · Unity 源码仓 [Oliver-Luo/timejelly-unity](https://github.com/Oliver-Luo/timejelly-unity)（17 份 C#） | 拨动时间，改写因果——8 秒时空果冻、4 章 24 关 72 结局全息图鉴墙、Shared/Full 双空间与 L24 跨时空击掌 |
| **《榫卯》SunMao** | Track 1 · PICO Spatial | [Oliver-Luo/sunmao](https://github.com/Oliver-Luo/sunmao)（完整 Kotlin 源码 · [`EXTENDING.md`](https://github.com/Oliver-Luo/sunmao/blob/main/EXTENDING.md)） | 空间强类型可视数据流工坊——18 卡真 Typed DAG、胡桃木落地展台 2.6× 六柱鲁班锁 15s 循环与双实用模板 |
| **《向阳》XiangYang** *(本仓)* | Track 2 · Unity Spatial | 发布仓 **Oliver-Luo/xiangyang-sunroom** · Unity 源码仓 [Oliver-Luo/xiangyang-sunroom-unity](https://github.com/Oliver-Luo/xiangyang-sunroom-unity)（10 份 C#） | 这套房，冬天能晒到太阳吗——纯离线 8 城 × 5 朝向 × 3 档楼层采光决策可视化仪、一键冬夏瞬切与 Shared/Full 双空间 |

## License
Released under the [MIT License](LICENSE). Assets & SDK provenance: [ASSETS_MANIFEST.md](ASSETS_MANIFEST.md).
