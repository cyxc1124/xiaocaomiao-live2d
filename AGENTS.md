# AGENTS.md — `cyxc1124/xiaocaomiao-live2d` 仓库管理规范

本文件约束任何在本仓库（`cyxc1124/xiaocaomiao-live2d`）执行修改、同步、校验与发布操作的 AI Agent 与协作者。**涉及仓库结构、资产同步、Git 提交、打 Tag 与推送的所有操作必须严格遵守本规范。**

---

## 1. 仓库定位与边界

- **仓库性质**：本仓库是 **小草喵（Xiaocaomiao）** 的纯静态、去中心化 Live2D 角色扩展包，由官方 [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio) 通过以下方式远程加载：
  - 浮动主分支：`?pkg=cyxc1124/xiaocaomiao-live2d`
  - 不可变版本（推荐，走 jsDelivr 全球 CDN）：`?pkg=cyxc1124/xiaocaomiao-live2d@vX.Y.Z`
- **双仓库职责分离**：
  - **本地开发与预览工作区**（本地克隆的 `langcore-live2d-studio` 仓库）：负责配方脚本（`scripts/recipes/xiaocaomiao.recipe.mjs`）、重绘/拆件、本地 WebGL2 渲染测试、Playwright 截图 QA 与 Studio 校验。
  - **本仓库（发布态扩展包）**：**仅存放最终可被远端加载的清单、文档、协议与无损压缩贴图**。
- **严禁提交进本仓库的内容**：
  - Studio 引擎代码、构建/切图/修图脚本（`*.mjs` / `*.py` / `*.sh`）
  - QA 对比截图、过程草稿、PSD 源文件、未裁剪原图
  - 工具缓存与系统垃圾文件（`.DS_Store`、`.codegraph/`、`node_modules/`、`tmp/` 等）
  - 任何包含本机绝对路径（如 `/Users/...`、`C:\...`）或个人环境隐私信息的文档、脚本与配置
- **禁止反向污染 Studio**：在本地 Studio 工作区调试或构建小草喵时，不得修改 `langcore-live2d-studio` 自身已跟踪的仓库源码（除非用户明确要求向 Studio 提交 PR）。

---

## 2. 目录结构与清单硬性约束

仓库标准目录结构如下，增删顶层或角色级文件须同步审视 `README.md` 与清单引用：

```text
.
├── AGENTS.md                        # 本仓库管理与发布约束
├── README.md                        # 预览链接、特性说明、目录树与 Changelog
├── LICENSE.md                       # CC BY-NC-ND 4.0 美术资产协议（不可篡改）
├── langcore.json                    # 扩展包根清单 (schema: 1)
└── characters/
    └── xiaocaomiao/
        ├── pack.json                # 角色元数据、渲染参数与 5 语 i18n (schema: 1)
        ├── rig.json                 # 角色拆件与头部九轴绑定清单 (schema: 2)
        ├── avatar.png               # 512×512 Retina 无损头像
        ├── LICENSE.md               # 角色级资产协议（与根目录保持一致）
        └── parts/                   # 全部原生透明 RGBA PNG 部件（纯无损压缩）
```

### 2.1 `langcore.json`
- 保持 `schema: 1`、`author: "cyxc1124"`、`license: "CC-BY-NC-ND-4.0"`、`characters[0].id: "xiaocaomiao"`、`characters[0].pack: "characters/xiaocaomiao/pack.json"`。
- `description` 中的拆件数量须与 `rig.json` 实际部件数保持一致。

### 2.2 `characters/xiaocaomiao/pack.json`
- 必须保持 `schema: 1`、`id: "xiaocaomiao"`、`order: 100`、`assetBase: "."`、`rig: "rig.json"`、`license: "CC-BY-NC-ND-4.0"`。
- **与本地 Studio `pack.json` 的唯一允许差异**：
  - 本仓库：`order: 100`，`assetBase: "."`
  - 本地 Studio：`order: 2`，`assetBase: "./characters/xiaocaomiao"`
  - 从本地 Studio 同步 `render` 或 5 语 `i18n` 字段时，**严禁覆盖**本仓库的 `order` 与 `assetBase`。

### 2.3 `characters/xiaocaomiao/rig.json`
- 必须满足 Studio 远端协议硬限（`PACKAGE_LIMITS`）：
  - `schema: 2`
  - `parts.length <= 128`（当前 103 件）
  - 逻辑画布宽高 `<= 4096`（当前 `996×1328`）
- `version` 字段遵循 `<X.Y.Z>-nb3-ultrahd-<N>parts-9axis` 约定，并与最新 Git Tag 主版本号保持同步。
- **贴图路径规范**：所有 `parts[].src` **必须**为安全相对路径 `parts/<id>.png`（匹配 `^[A-Za-z0-9._-]+(?:/[A-Za-z0-9._-]+)*\.(?:png|webp)$`），严禁写入 `./characters/xiaocaomiao/parts/...`、绝对 URL 或包含 `..` 的路径。
- **1:1 文件完整性**：`rig.json` 中引用的每一个 `parts/<id>.png` 必须真实存在，且 `characters/xiaocaomiao/parts/` 下**不得残留未被引用的孤儿 PNG**（重命名或替换部件时必须删除旧 PNG）。

### 2.4 命名与协议不可变约束
- **角色名称**：中文统一写作 **`小草喵`**，英文统一写作 **`Xiaocaomiao`**；文档、清单与提交信息中**严禁出现“白发水手服”**等旧称或外貌代称。
- **许可协议**：根目录 `LICENSE.md` 与 `characters/xiaocaomiao/LICENSE.md` 均固定为 **CC BY-NC-ND 4.0**，严禁删除、替换为其他协议或弱化条款。

---

## 3. 资产规范与防回归红线

### 3.1 无损 PNG 与增量同步原则
- **禁止整目录粗暴覆盖**：本地 Studio 配方脚本输出的 PNG 默认未做极致无损压缩；同步到本仓库时**仅处理 RGBA 像素实际发生变化的 PNG**，不得无故重写未改动贴图制造无效二进制 diff。
- **必须纯无损压缩**：新增或更新的 PNG（含 `avatar.png`）在提交前必须使用纯无损方式保存（如 Pillow `img.save(path, format="PNG", optimize=True, compress_level=9)`）。**严禁有损量化、调色板抽色或改变任何像素的 RGBA 值**。
- **0 像素差核验**：同步完成后，本仓库全部 `parts/*.png` 与本地 Studio 对应文件的 RGBA 像素差异必须为 `0`（视觉逐像素完全一致，仅磁盘体积更优）。

### 3.2 部件 ID / 文件名防回归红线
以下命名与结构直接绑定 Studio 渲染器特殊逻辑，仓库维护与重构时**不得破坏**：
- 白色猫耳部件 ID 与文件名必须保持 `head_fin_R/L*`（不可改为 `cat_ear_*`，否则会触发着色器对白色像素的青色 LED 偏色）。
- 百褶裙分片部件 ID 与文件名必须保持 `skirt_pleat_*`（不可改为 `skirt_panel_*`，否则会触发每片随机相位漂移导致双褶线重影）。
- `head9Axis` 保持保脸型约束：禁止启用 `faceTurn` 或 `head9Axis.groups.head`（保持 `face_base` / `face_chin_shadow` 零额外多边形扭曲）。

---

## 4. 标准变更、验收与同步流程

任何对角色资产或清单的改动必须按以下顺序执行，不得跳步：

1. **本地修改与生成**：在本地 Studio 工作区修改配方/贴图/清单并重新构建小草喵产物。
2. **本地 Studio 校验**：在 `langcore-live2d-studio` 执行 `npm run check:packs`、`npm test`、`npm run build`，全部通过且确认 Studio 已跟踪文件无脏改动。
3. **视觉 QA 与人工确认**：涉及外观、切图或绑定变更时，必须通过无头浏览器 WebGL2 实渲染出图，向用户提供**修复前 vs 修复后**对比截图，**获得用户明确确认后再进入同步与提交阶段**。
4. **增量无损同步**：仅将变更后的 `parts/*.png`（无损重存）、`rig.json`、`pack.json`（保留本仓库 `order`/`assetBase`）同步至本仓库，并清理被替换/废弃的旧 PNG。
5. **本仓库远端协议校验**：执行第 7 节校验命令，确认 `parseRigManifest`（远端 128 件上限 + `cacheTagByRigHash` 模式）通过、1:1 文件无缺失无孤儿、与本地 Studio 0 像素差。
6. **提交与发布**：按第 5、6 节规范执行原子提交；仅在用户明确要求时打 Tag 或推送。

---

## 5. Git 分支与提交规范

- **分支策略**：长期仅维护 `main` 主分支。日常修复在确认后直接按原子顺序提交到 `main`；若使用临时分支，合并后应及时清理。
- **单问题单提交（原子 Commit）**：每个独立部位修复、资源优化、文档维护或版本发布必须拆分为独立 commit，严禁把多个无关修复打包进同一个 commit。
- **Commit Message 规范**：采用 Conventional Commits 英文简洁祈使句：
  - `fix(<scope>): <summary>` — 部位或绑定修复（如 `fix(bow): ...`、`fix(skirt): ...`、`fix(collar): ...`、`fix(shoulders): ...`、`fix(hair): ...`、`fix(head9Axis): ...`）
  - `feat(<scope>): <summary>` — 新增特性（如新变形维度、新表情部件）
  - `perf(assets): <summary>` — 纯无损体积优化
  - `docs(release): bump rig version to vX.Y.Z and update README` — 版本发布提交
  - `docs(repo): <summary>` / `chore(<scope>): <summary>` — 仓库规范、README 或维护性变更
- **审批与安全硬红线**：
  - **未经用户明确许可，严禁执行 `git commit`、`git tag`、`git push`**。
  - **严禁改写远端历史**：禁止 `git push --force` / `--force-with-lease` 覆盖 `origin/main`，禁止 `amend` 或 `rebase` 已推送提交。
  - **严禁覆盖代理设置**：必须尊重用户本机 `~/.gitconfig` 的代理与网络配置，不得以临时参数绕过。
- **跨目录 `git -C` 避坑**：在仓库外使用 `git -C <PACK_REPO_DIR> add` 添加带通配符的路径时，**必须给 pathspec 加单引号**（例如 `'characters/xiaocaomiao/parts/hair_side_*.png'`），防止 shell 在当前工作目录提前展开导致失败。

---

## 6. 版本发布（SemVer）与 CDN 缓存规范

### 6.1 版本号递增规则
- **Patch (`vX.Y.(Z+1)`)**：局部穿帮/重影/贴图/绑定精修、无损压缩瘦身。
- **Minor (`vX.(Y+1).0`)**：新增重要能力（如 `head9Axis`）或跨多部位的大规模全面精修里程碑。
- **Major (`v(X+1).0.0`)**：拆件架构、分辨率等级或整模重绘级别的重大升级。

### 6.2 发版 Checklist（严格按顺序）
1. 同步更新 `characters/xiaocaomiao/rig.json` 中的 `version` 字段（并同步更新本地 Studio 配方与 `rig.json`，防止两边版本漂移）；若部件总数或元数据变化，同步更新 `langcore.json` 与 `pack.json`。
2. 更新 `README.md`：
   - 将新 `@vX.Y.Z` 链接提升为「最新稳定版本」；
   - 将上一版移入「历史稳定版本」列表；
   - 更新目录结构注释中的 `rig.json` 版本号；如贴图总大小有显著变化，同步更新正文中贴图体积统计；
   - 在 `Changelog` 顶部补充本版本精简准确的改动说明。
3. 执行独立发版提交：`docs(release): bump rig version to vX.Y.Z and update README`。
4. 创建**附注标签（Annotated Tag）**（禁止轻量标签）：
   ```bash
   git tag -a vX.Y.Z -m "vX.Y.Z: <release summary>"
   ```
5. 经用户确认后一次性推送主分支与新标签，并核验远端引用：
   ```bash
   git push origin main vX.Y.Z
   git ls-remote --tags origin | grep vX.Y.Z
   ```

### 6.3 jsDelivr CDN 不可变缓存约束
- jsDelivr 对带 `@vX.Y.Z` 的版本标签执行**永久不可变缓存**。
- **已推送的 Tag 严禁删除、移动或重打**。若发版后发现遗漏或缺陷，必须发布下一个递增版本（如 `v2.2.3`）。
- 浮动分支 `?pkg=cyxc1124/xiaocaomiao-live2d` 依赖 Studio 的 `cacheTagByRigHash` 机制规避新旧贴图混载，但对外分发、创意工坊投稿与稳定引用应优先使用 `@vX.Y.Z` 链接。

---

## 7. 入库前快速检查清单

每次向本仓库提交前，逐项核对以下条目：

- [ ] `git status -s` 仅包含预期变更，无临时文件、脚本、截图或 `.DS_Store`
- [ ] `characters/xiaocaomiao/pack.json` 保持 `order: 100` 与 `assetBase: "."`
- [ ] `characters/xiaocaomiao/rig.json` 全部 `src` 为 `parts/<id>.png`，且与 `parts/*.png` 1:1 对应（0 缺失、0 孤儿）
- [ ] 变更的 PNG 均已无损压缩且与本地 Studio 0 像素差；未改动的 PNG 未被无故重写
- [ ] `LICENSE.md`、`characters/xiaocaomiao/LICENSE.md` 与角色名「小草喵」未被破坏
- [ ] 通过远端模式 `parseRigManifest` 校验（在本地 `langcore-live2d-studio` 目录运行，通过 `PACK_DIR` 指定本仓库路径）：

```bash
PACK_DIR=/path/to/xiaocaomiao-live2d node -e "
import fs from 'node:fs';
import path from 'node:path';
import { parseRigManifest } from './src/characters/parseRig.ts';

const repo = process.env.PACK_DIR;
if (!repo) throw new Error('Please set PACK_DIR to the xiaocaomiao-live2d repo path');
const rigPath = path.join(repo, 'characters/xiaocaomiao/rig.json');
const partsDir = path.join(repo, 'characters/xiaocaomiao/parts');
const raw = JSON.parse(fs.readFileSync(rigPath, 'utf8'));

const parsed = parseRigManifest(raw, 'xiaocaomiao', {
  maxParts: 128,
  maxCanvasDim: 4096,
  assetBaseUrl: 'https://cdn.jsdelivr.net/gh/cyxc1124/xiaocaomiao-live2d@main/characters/xiaocaomiao/',
  cacheTagByRigHash: true,
});

const referenced = new Set(raw.parts.map((p) => p.src));
const onDisk = new Set(fs.readdirSync(partsDir).filter((f) => !f.startsWith('.')).map((f) => 'parts/' + f));
const missing = [...referenced].filter((s) => !onDisk.has(s));
const orphans = [...onDisk].filter((s) => !referenced.has(s));

if (missing.length || orphans.length) {
  console.error({ missing, orphans });
  process.exit(1);
}
console.log('PASS', parsed.version, 'parts:', parsed.parts.length, 'hash:', parsed.contentHash);
"
```
