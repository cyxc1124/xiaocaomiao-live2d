# 小草喵（Xiaocaomiao）— LangCore Live2D Studio 角色扩展包

**小草喵** 的纯前端去中心化 Live2D 角色扩展包（46 拆件原生透明 RGBA PNG），无需部署任何服务器，直接在官方 [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio) 中远程加载、互动与本地面捕。

## 在线试玩 / Live Preview

- **最新主分支（实时更新）**：
  https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d
- **稳定版本（打 `v1.0.0` Tag 后走 jsDelivr 全球 CDN 不可变缓存）**：
  https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyxc1124/xiaocaomiao-live2d@v1.0.0

## 制作信息 / Build Details

- **输入素材**：1 张 `6480 × 3840` 角色三视图
- **模型与工具**：Antigravity（Neon Extra High）+ Nano Banana 3（原生透明 RGBA PNG 拆件）+ 官方 `nb3-live2d-studio` Skill
- **一句话提示词**：
  > 阅读并严格按照仓库里的 nb3-live2d-studio skill（.agents/skills/nb3-live2d-studio/SKILL.md）把角色做出来。
- **消耗统计**：全程约 40 万 token（约占 Ultra 5x 额度的 10%）

## 46 拆件与联动特性 / Highlights

- **零绿边原生 RGBA 拆件**：46 个独立分层 PNG，无抠图杂边
- **水手领 2.5D 景深**：独立水手领后衬 `collar_back` + 高密 `16×36` 延伸颈部 `body_inner` + Stencil 裁剪下颌颈影 `neck_shadow`，大角度转头倾斜不断颈；水手领结拆为 `collar_bow` + 左右飘带 `strap_R` / `strap_L` 联动摆动，支持 Studio 一键拆下配饰
- **9 层紫晶果冻眼 + 6 层 AIUEO/VBridger 口腔**：眼白/口腔内壁硬件 Stencil 蒙版裁剪、独立星星眼与嘟嘴 O/U、透眉/透眼与动态刘海投影
- **多段物理联动**：蓬松白猫耳弹跳、三段 S 波白猫尾、高弹呆毛、波浪后发、侧发与百褶裙摆耦合摆锤
- **移动端安全留白**：`996×1328`（3:4）逻辑画布，桌面端全身居中、移动端打开面板不遮挡呆毛/猫耳/双眸

## 目录结构 / Structure

```text
.
├── langcore.json                    # 统一扩展包清单 (schema: 1)
├── LICENSE.md                       # CC BY-NC-ND 4.0 美术资产协议
└── characters/
    └── xiaocaomiao/
        ├── pack.json                # 角色元数据与 5 语国际化配置
        ├── rig.json                 # 46 拆件绑定清单 (schema: 2)
        ├── avatar.png               # 256×256 角色头像
        ├── LICENSE.md               # 角色资产协议
        └── parts/                   # 46 张原生透明 RGBA PNG 部件
```

## 许可协议 / License

本仓库所有角色立绘、46 层拆分贴图、头像及绑定数据均采用 **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)** 协议，详见 [LICENSE.md](./LICENSE.md)。
