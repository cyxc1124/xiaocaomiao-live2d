# 小草喵（Xiaocaomiao）— LangCore Live2D Studio 角色扩展包

**小草喵** 的纯前端去中心化 Live2D 角色扩展包（**103 拆件超清原生透明 RGBA PNG + 头部九轴立体变形 `head9Axis`**，全身区域 `3×` 超采样 + 五官眼口 `6.4×` 原生高清），无需部署任何服务器，直接在官方 [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio) 中远程加载、互动与本地面捕。

## 在线试玩 / Live Preview

- **最新主分支（实时更新）**：
  https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d
- **最新稳定版本（`v2.1.0`，含头部九轴立体变形，走 jsDelivr 全球 CDN 不可变缓存）**：
  https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d@v2.1.0
- **历史稳定版本（`v2.0.0`）**：
  https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d@v2.0.0

## 制作信息 / Build Details

- **输入素材**：1 张 `6480 × 3840` 角色三视图
- **模型与工具**：Antigravity（Neon Extra High）+ Nano Banana 3（原生透明 RGBA PNG 拆件）+ 官方 `nb3-live2d-studio` Skill
- **一句话提示词**：
  > 阅读并严格按照仓库里的 nb3-live2d-studio skill（.agents/skills/nb3-live2d-studio/SKILL.md）把角色做出来。
- **消耗统计**：全程约 40 万 token（约占 Ultra 5x 额度的 10%）

## 103 拆件超清与头部九轴特性 / Highlights

- **头部九轴立体变形（`head9Axis` v1，`v2.1.0` 新增）**：在 `rig.json` 内置完整 3×3 九宫格头部变形数据（覆盖 `head` / `face` 2 组与猫耳、前发、侧发、后发、发卡、呆毛等 23 个独立精调部件，`parallaxScale: 1`），上下俯仰与对角斜转头更具立体感，并支持工作台九轴开关实时切换
- **4K 级超采样高清贴图（WebGL2 Mipmap + 4K PSD 导出）**：逻辑画布保持 `996×1328` 保证物理摆动与移动端构图 100% 校准，同时全身/头发/服装/猫耳/猫尾部件以 **`3×` 超清（等效 `2988×3984`）**输出，双眸与口腔 34 个五官微件以 **`6.4×` 原生 P4 精绘**输出（总包体积仅 ~8.7 MB），400% 放大依旧锐利无锯齿
- **103 拆件无缝多段精拆（≤128 远程上限）**：
  - **后发 9 层 + 哑光暗面内衬**：`hair_back_core` 脸后至后颈 100% 实心淡紫灰暗面（官方 `check_rear_hair.py` 0 缺口、亮度差仅 `1.0`），外围 8 层波浪/发尾/细发丝共享 `hairRoots` 发冠锁定与独立波浪延迟
  - **12 层紫晶果冻眼 × 2（24 件）**：完整圆形虹膜 + 下缘紫罗兰底光 `eye_*_iris_glow` + **独立猫瞳竖瞳孔 `eye_*_pupil`**（更深层视线视差与果冻回弹）+ 独立主/次高光 + 四芒星光 + 精细上下睫毛 + 双眼皮褶 + 微笑闭眼双层
  - **7 层 AIUEO/VBridger 口腔 + 独立动态红晕**：硬件 Stencil 裁剪口腔内壁/上牙/舌头、干净居中嘟嘴 O/U、闭口微笑与嘴角微影、`blush_R/L` 动态颊红
  - **猫耳 6 件 + 前发/侧发/独立发卡/呆毛 14 件**：猫耳拆为外耳廓/粉嫩内耳/白绒耳簇（`head_fin_*` 无赛博青光）、前刘海 4 分束 + 独立深蓝小发卡 `hair_bangs_clip_L`（背后已无痕补白发）+ 侧发 6 分段
  - **双臂/短袖/袖口/双手 8 件 + 水手服/领片/蓝条/爱心徽/领结/飘带 13 件 + 百褶裙 7 层 + 延根猫尾 4 段 + 双腿赤足 4 件**：解剖肩关节枢轴、猫尾延根直入裙后腰中线，极限转头/倾身/双臂 `±1.0` 零穿帮不断节
- **移动端安全留白**：`996×1328`（3:4）逻辑画布，桌面端全身居中、移动端打开面板不遮挡呆毛/猫耳/双眸

## 目录结构 / Structure

```text
.
├── langcore.json                    # 统一扩展包清单 (schema: 1)
├── LICENSE.md                       # CC BY-NC-ND 4.0 美术资产协议
└── characters/
    └── xiaocaomiao/
        ├── pack.json                # 角色元数据与 5 语国际化配置
        ├── rig.json                 # 103 拆件超清 + 头部九轴绑定清单 (schema: 2, v2.1.0)
        ├── avatar.png               # 512×512 Retina 角色头像
        ├── LICENSE.md               # 角色资产协议
        └── parts/                   # 103 张超清原生透明 RGBA PNG 部件
```

## 版本记录 / Changelog

- **`v2.1.0`**：新增 `head9Axis`（v1）头部九轴立体变形数据（2 组 + 23 个精细部件）与 5 语特性说明
- **`v2.0.0`**：全面重绘升级至 103 拆件超清原生透明精模（全身 `3×` + 五官眼口 `6.4×`、独立猫瞳竖瞳孔、哑光暗面后发、腰部延根猫尾与解剖肩枢轴）
- **`v1.0.0`**：首发 46 拆件原生透明 RGBA 角色扩展包

## 许可协议 / License

本仓库所有角色立绘、103 层超清拆分贴图、头像及绑定数据均采用 **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)** 协议，详见 [LICENSE.md](./LICENSE.md)。
