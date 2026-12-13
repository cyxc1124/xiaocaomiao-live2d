# 小草喵（Xiaocaomiao）— LangCore Live2D Studio 角色扩展包

**小草喵** 的纯前端去中心化 Live2D 角色扩展包（**103 拆件超清原生透明 RGBA PNG + 头部九轴立体变形 `head9Axis`**，全身区域 `3×` 超采样 + 五官眼口 `6.4×` 原生高清），无需部署任何服务器，直接在官方 [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio) 中远程加载、互动与本地面捕。

## 在线试玩 / Live Preview

- **最新主分支（实时更新）**：
  https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d
- **最新稳定版本（`v2.2.2`，全身动态细节精修版，走 jsDelivr 全球 CDN 不可变缓存）**：
  https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d@v2.2.2
- **历史稳定版本（`v2.2.1` / `v2.2.0` / `v2.1.1` / `v2.1.0` / `v2.0.0`）**：
  - `v2.2.1`：https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d@v2.2.1
  - `v2.2.0`：https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d@v2.2.0
  - `v2.1.1`：https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d@v2.1.1
  - `v2.1.0`：https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d@v2.1.0
  - `v2.0.0`：https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d@v2.0.0

## 制作信息 / Build Details

- **输入素材**：1 张 `6480 × 3840` 角色三视图
- **模型与工具**：Antigravity（Neon Extra High）+ Nano Banana 3（原生透明 RGBA PNG 拆件）+ 官方 `nb3-live2d-studio` Skill
- **一句话提示词**：
  > 阅读并严格按照仓库里的 nb3-live2d-studio skill（.agents/skills/nb3-live2d-studio/SKILL.md）把角色做出来。
- **消耗统计**：全程约 40 万 token（约占 Ultra 5x 额度的 10%）

## 103 拆件超清与头部九轴特性 / Highlights

- **头部九轴立体变形（`head9Axis` v1，保脸型零变形重构）**：在 `rig.json` 内置完整 3×3 九宫格头部变形数据（`face` 极轻近刚体五官视差组 + `hair` 后发 9 层共享组 + 猫耳、前发、侧发、太阳穴透视发卡、发缝锚固呆毛等 18 个独立精调部件，`parallaxScale: 1`），`face_base` 与 `face_chin_shadow` 零额外多边形扭曲（`0.00 px`），上下俯仰与对角斜转头立体感自然的同时完整保留原画柔和萌系脸型，并支持工作台九轴开关实时切换
- **4K 级超采样高清贴图（纯无损压缩，WebGL2 Mipmap + 4K PSD 导出）**：逻辑画布保持 `996×1328` 保证物理摆动与移动端构图 100% 校准，同时全身/头发/服装/猫耳/猫尾部件以 **`3×` 超清（等效 `2988×3984`）**输出，双眸与口腔 34 个五官微件以 **`6.4×` 原生 P4 精绘**输出，全部 103 张贴图经像素级无损压缩后总计仅 **~7.95 MB**，400% 放大依旧锐利无锯齿
- **103 拆件无缝多段精拆（≤128 远程上限）**：
  - **后发 9 层统一共享九轴域 + 哑光暗面内衬**：`hair_back_core` 脸后至后颈 100% 实心淡紫灰暗面（官方 `check_rear_hair.py` 0 缺口、亮度差仅 `1.0`），9 层后发统一绑定至共享联合包围盒的 `head9Axis.groups.hair`，层间九轴错位精确为 **0.000 px**、斜转零双线重影
  - **12 层紫晶果冻眼 × 2（24 件）+ 校准视距 & `lashBend` 折弯眨眼**：校准 `render.eyeGaze` 实现虹膜、独立猫瞳竖瞳孔、主次高光与四芒星光的自然角膜视差；启用 `render.lashBend: true` 并细化上下睫毛网格（`24×10` / `12×4`），半闭/微闭/自然闭眼零下眼袋留白与重影，同时保留微笑闭眼与 Wink 弯月弧线
  - **7 层 AIUEO/VBridger 口腔 + `mouthLine` 恒宽描边 + 动态红晕**：6.4× 轮廓距离场精修无白边口腔内壁/上牙/舌头/连续外唇线与超椭圆封口嘟嘴，启用 `render.mouthLine: true` 保证大张口与小嘟嘴描边粗细均匀锐利；硬件 Stencil 裁剪 + `blush_R/L` 动态颊红
  - **猫耳 6 件 + 前发/侧发/独立发卡/呆毛 14 件**：猫耳加宽 24px 颅内延根并锚定九轴发冠、呆毛根部与发缝零位移锚固、深蓝小发卡 `hair_bangs_clip_L` 配备右转太阳穴 3D 透视收拢场
  - **领口锚定与全身无穿帮精拆**：启用 `render.collarTop: 0.348` 与贴合水手领折线的 `collar_back` / `body_collar_dickey` 封边，极限仰俯与侧转头零脖子穿帮；双臂解剖肩关节枢轴、猫尾延根直入裙后腰中线，极限倾身与双臂 `±1.0` 零断节
- **移动端安全留白**：`996×1328`（3:4）逻辑画布，桌面端全身居中、移动端打开面板不遮挡呆毛/猫耳/双眸

## 目录结构 / Structure

```text
.
├── langcore.json                    # 统一扩展包清单 (schema: 1)
├── LICENSE.md                       # CC BY-NC-ND 4.0 美术资产协议
└── characters/
    └── xiaocaomiao/
        ├── pack.json                # 角色元数据、渲染精修参数与 5 语国际化配置
        ├── rig.json                 # 103 拆件超清 + 头部九轴绑定清单 (schema: 2, v2.2.2)
        ├── avatar.png               # 512×512 Retina 角色头像（无损优化）
        ├── LICENSE.md               # 角色资产协议
        └── parts/                   # 103 张超清原生透明 RGBA PNG 部件（纯无损压缩）
```

## 版本记录 / Changelog

- **`v2.2.2`**：全身动态细节精修版
  - **百褶裙零双线重影**：沿原画 4 条真实 A 字斜向褶缝重切 5 块 `skirt_pleat_*` 并与底裙统一 4×4 贝塞尔裙摆场及 14 行纵向网格（层间错位 `0.000 px`），彻底消除左右甩动与呼吸时的双褶线与裙角暗角台阶
  - **水手领去双蓝条重影**：沿真实弯曲领缘重构 `collar_front_R/L` 与 `collar_stripe_R/L` 完整保留外弯蓝条，并将 `jacket_torso` 被水手领遮盖区域的残留蓝条无痕抹平为纯白衬衫底布
  - **肩袖接缝零露缝**：将 `body_inner` 裸肩内收至 `jacket_torso` 后方并为 `sleeve_R/L` 补齐隐藏在衣身与领片后方的 `+16 px` 渐变白袖延展，双臂外展 `±1.0` 叠加侧转与最大呼吸零粉白裂隙
  - **两侧鬓发完整连贯摆动**：将 `hair_side_R/L` 重构为太阳穴直通发梢的不断开完整主鬓发（`10×18` 密网格），按真实空气隙分离上翘碎发 `hair_side_R/L_wisp` 与下侧悬空发缕 `hair_side_R/L_tip`，彻底消除剧烈甩头中段分叉、竖直残丝与重复重影
- **`v2.2.1`**：胸口领结与徽章精修版
  - **水手领结左右晃动修复**：按原画透明空隙与暗折线重构 `collar_bow_wing_R/L`、`collar_bow_knot` 与 `strap_R/L` 5 拆件，彻底消除左右摆动时双翼下方甩出的深蓝横刺毛刺；将领结扣对齐真实描边梯形轮廓，并将双侧飘带根部深延隐藏至领结扣内部且校准枢轴，极限晃动与最大呼吸下零露缝、零阶梯
  - **左胸爱心徽章去重影**：平滑色度抗锯齿重提 `badge_heart` 去除锯齿边缘，并对 `jacket_torso` 底布原绘爱心做二维明暗插值无痕抹平，彻底消除晃动与呼吸时的 1–2px 双层重影
- **`v2.2.0`**：全面视觉与绑定精修版
  - **九轴保脸型零变形重构**：移除 `head9Axis.groups.head` 脸部多边形扭曲（`face_base` / `face_chin_shadow` 额外形变 `0.00 px`），将 `head9Axis.groups.face` 收敛为极轻近刚体视差（`±2.0 ~ ±2.27 px`、网内差 `≤ 0.27 px`），彻底消除抬头扁下巴、侧转花生脸颊与低头尖锥变形，同时保留 18 个头部外围部件与 9 层后发的 3D 九轴纵深
  - **呆毛锚固**：调整 `ahoge` 枢轴并解析抵消与发冠刘海的程序化深度差，9 轴全姿态发缝零漂移
  - **猫耳贴颅**：为左右猫耳底座新增 24px 颅内隐藏延根并重写 `catEarField`，低头/斜转/微笑全角度零脱离
  - **发卡透视收拢**：为右侧深蓝发卡 `hair_bangs_clip_L` 新增右转太阳穴圆柱包覆场，右转/右上/右下不再穿出头发轮廓
  - **眼部精修**：针对 `38×29` 眼白校准 `render.eyeGaze` 分层视差，开启 `render.lashBend: true` 并将上下睫毛网格细化至 `24×10` / `12×4`，消除半闭/微闭眼留白与重影
  - **后发 9 层零错位**：将全部 9 层后发统一至共享联合包围盒的 `head9Axis.groups.hair`，层间错位从最高 4.9px 降至 0.000px，同时精简 `rig.json`
  - **嘴部重构与恒宽描边**：基于 6.4× 轮廓距离场重构张口 4 件套消除内壁白圈与底边断裂，超椭圆精修 `mouth_pout` 轮廓并开启 `render.mouthLine: true`
  - **文档与无损瘦身**：更新 `langcore.json` 至 103 拆件说明，103 张贴图与头像纯无损压缩减重 ~662 KB（像素 100% 逐字节一致）
- **`v2.1.1`**：脖子 3 处穿帮修复（启用 `render.collarTop: 0.348`、校准 `headPivot`/`neckPivot` 与九轴下颌对齐、柔化颈影并按真实 V 领弧线重绘 `collar_back` / `body_collar_dickey` 封边）
- **`v2.1.0`**：新增 `head9Axis`（v1）头部九轴立体变形数据与 5 语特性说明
- **`v2.0.0`**：全面重绘升级至 103 拆件超清原生透明精模（全身 `3×` + 五官眼口 `6.4×`、独立猫瞳竖瞳孔、哑光暗面后发、腰部延根猫尾与解剖肩枢轴）
- **`v1.0.0`**：首发 46 拆件原生透明 RGBA 角色扩展包

## 许可协议 / License

本仓库所有角色立绘、103 层超清拆分贴图、头像及绑定数据均采用 **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)** 协议，详见 [LICENSE.md](./LICENSE.md)。
