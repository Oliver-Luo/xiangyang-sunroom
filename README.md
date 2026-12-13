# 《向阳》XiangYang (v2.0.0) — 买房租房前，先在这个房间里住完一年的阳光

> **免责声明**：天文几何日照模拟 · 仅供参考，不构成购房或建筑日照合规依据

**《向阳》v2.0.0** 是一款基于 **Unity 6 (`6000.3.25f1`) + PICO SpatialAdapter (`6.3.0`)** 打造的空间建筑日照可视化应用（Package ID: `com.oliverluo.xiangyang`）。输入城市、窗户朝向与楼层/对面楼间距，拖动日期与时刻滑轨，即可实时观察全年阳光如何在屋内地板、沙发、茶几、书桌与墙面之间移动，并一键在 **1:1 沉浸房间（Full Space）** 与 **桌案剖面建筑沙盘 + 3D 太阳轨迹弧（Shared Space）** 之间自由切换。

### v2.0.0 建筑光学与空间仪表升级
- **方向性墙顶冷暖分区 + 4% 锐边光斑 + 家具动态移动地影**：消除 Full Space 彩色轨管干扰，压低光斑与体积光雾，为茶几与书桌新增解析移动地影（冬至 `4.38m` vs 夏至 `0.69m` 同机位像素差达 `56.9%`）。
- **真实分段日照时间轴 + 0–4m 黄铜地板进深标尺 + 32pt 主结论 HUD**：低层 3F 清晰分段呈现上午/下午直射时段与正午遮挡断层；地板标尺实时对比当前与上次进深；14s 科学四季延时锁定真太阳时刻并在二分二至停顿 0.6s。
- **Shared Space 建筑剖面切边与零越界**：全 3D 包围盒严格收拢于 `SharedVolume` 边界内，新增胡桃木/黄铜建筑剖面切边（`DioramaSectionCaps`），对面楼遮挡时太阳入射射线精准截断于对面楼外立面；全拖拽热路径实测 `0 B` GC。

---

## 核心特性

1. **精确离线天文日照引擎（`SolarAstronomy.cs`）**
   - 纯离线双精度 NOAA / Spencer 太阳位置求解：计算赤纬（δ）、均时差（EoT）、北京时间（UTC+8，120°E）经度校正、时角、太阳高度角与无奇异点方位角（0°正北 / 90°正东 / 180°正南 / 270°正西）。
   - 内置 8 座典型中国城市经纬度表（**零地图、零网络**）：北京、上海、广州、深圳、成都、哈尔滨、乌鲁木齐、拉萨。
   - 支持 5 种窗户朝向（正南 / 东南 / 西南 / 正西 / 正东）与 3 种楼层遮挡预设：
     - `低层遮挡 3F (对面18层·距25m)`
     - `中层标准 10F (对面18层·距35m)`
     - `高层开阔 22F (无遮挡)`

2. **纯解析光斑投影与对面楼遮挡裁切（`SunPatchProjector.cs`）**
   - **零实时阴影贴图、零物理射线、零自定义 HLSL**：将 `2.2m × 1.6m`（窗台高 `0.75m`）全景窗在楼顶高度角与楼体左右边界下精确裁切为未遮挡子窗洞，再通过解析射线-平面交点与 2D Sutherland-Hodgman 裁剪，实时投影至地板、三面内墙、沙发座面、茶几与书桌，并同步生成半透明体积丁达尔光束（`SyncMesh` 固定拓扑零 GC 更新）。
   - 实时计算全日室内直射时长、采光时段、沙发沐光状态与 **午后西晒提示**。

3. **双 `SpatialCamera` 空间模式无缝切换**
   - **Full Space（`SpatialCamera_Full`，`Unconstrained`）**：1:1 真实人尺客厅（`3.8m 宽 × 4.4m 深 × 2.8m 高`，固定舒适站位、零移动眩晕），站在屋内直面冬至正午暖阳或午后西晒金光。
   - **Shared Space（`SpatialCamera_Shared`，`Constrained` 桌案窗，精确 `0.75×` 等比零拉伸）**：自动隐藏天花与后墙形成精致建筑剖面沙盘（`1.20m × 0.90m × 0.96m`），上方悬浮冬至 / 春秋分 / 夏至三道 3D 太阳轨迹弧与实时发光太阳球。

---

## 自动化验证门禁结果（`XiangYangSceneBuilder.BuildAndVerify`）

| 验证门禁 | 实测结果 | 标准 / 结论 |
| --- | --- | --- |
| 北京冬至（12-21）正午太阳高度 | **26.68°**（12:12 CST） | 目标 `26.7° ± 0.4°` · **PASS** |
| 上海冬至（12-21）正午太阳高度 | **35.35°**（11:52 CST） | 目标 `35.3° ± 0.4°` · **PASS** |
| 乌鲁木齐真太阳正午（北京时间） | **14:07 CST**（冬至）/ 14:18（春分） | 目标 `14:10 ± 8 min` · **PASS** |
| 冬至 vs 夏至地板进深退潮效应 | 夏至 **0.69 m** < 冬至 **4.38 m** | 严格递减 · **PASS** |
| 对面 18 层楼遮挡对比（北京冬至） | 3F **0.00 m² (4.3h)** < 22F **6.40 m² (9.0h)** | 有效遮挡 · **PASS** |
| 西晒预警（北京正西 17:30） | **True** | **PASS** |
| Shared ↔ Full 连续 100 次切换压测 | **100/100**，**0** 异常，缩放与相机完全复原 | **PASS** |
| 全年 365 天 × 12 小时（4,380 次）拖拽 GC | **0 B** 分配，`matDelta = 0` | `0 B` · **PASS** |
| 资产与合规预算 | **32/32** 共享材质，**0** 自定义 HLSL，**0** 运行时 `Instantiate`，**0** 地图/网络 | **PASS** |

---

## 一键构建与验证

```bash
"/Applications/Unity/Hub/Editor/6000.3.25f1/Unity.app/Contents/MacOS/Unity" \
  -batchmode -quit \
  -projectPath /path/to/p5-xiangyang \
  -buildTarget Android \
  -executeMethod XiangYang.Editor.XiangYangSceneBuilder.BuildAndVerify \
  -logFile Logs/build_and_verify.log
```

## ADB Intent 场景探针（`XiangYangProbeRunner`）

支持通过 `--es xiangyang_mode <mode>` 直接拉起指定验证场景并在 `SpatialProbe` logcat 标签输出结构化 JSON：

- `winter_noon`：北京 · 正南 · 高层 22F · 冬至正午（1:1 全空间）
- `summer_noon`：北京 · 正南 · 高层 22F · 夏至正午（1:1 全空间，光斑退回窗边）
- `west_sunset`：北京 · 正西 · 高层 22F · 夏至 17:30（1:1 全空间，午后西晒 + 日落天空）
- `occlusion_3f`：北京 · 正南 · 低层遮挡 3F · 冬至正午（对面 18 层遮挡）
- `tabletop_shared`：Shared Space 桌案建筑剖面沙盘 + 3D 太阳轨迹弧
- `full_1to1`：Full Space 1:1 沉浸式房间
- `switch100`：设备端连续 100 次 Shared ↔ Full 空间切换稳定性压测

---

## License

MIT License — see [LICENSE](LICENSE).
