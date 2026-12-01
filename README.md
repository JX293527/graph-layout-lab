# 图布局实验控制台

一个**单文件、离线可用、纯前端**的图布局实验工具。`index.html` 双击即可打开，也可以原样部署到 Cloudflare Pages、GitHub Pages 或任意对象存储，不需要后端、数据库、构建步骤或 npm。

页面包含：

| 模块 | 做什么 | 备注 |
|---|---|---|
| 概览 | 模块 / 参数 / 产出 / 文献对照 | 静态说明 |
| A0 / A1 | 六种图生成、三种 2D 布局、统计与平面性指标 | 主实验 |
| A2 | 3D 布局 + Fibonacci 视点采样，找最好 / 最差正交投影 | 主实验 |
| B3 | FR 布局向参考圆锚定，λ 调强度 | 前端补充演示，不对应论文 |
| 命令生成器 | 生成 A3 / A4 的 bash 命令与论文预期值 | 只生成命令，不在页内运行 |

A3 / A4 的命令只作为实验入口示例；页面不会执行它们，也不声称复现论文。

## 本地打开

方式一：直接双击 `index.html`。

方式二：在本目录起一个静态服务（可选，不是必需）：

```bash
python -m http.server 8000
```

然后打开 `http://localhost:8000/`。两种方式的页面功能完全一致。

## 拖入本地边表

A0 顶部有拖放区，也可以点击选择文件。支持 `.txt`、`.csv`、`.edges`、`.mtx` 的简单边表：

- 每行两个顶点：`u v`；也接受逗号分隔 `u,v`。
- 空行、`#` 开头、`%` 开头的行会被忽略。
- 顶点 ID 必须是非负整数；自环会被忽略，重复无向边会去重。
- 顶点按首次出现顺序重编号为 `0..k-1`。
- 最多 300 个顶点；超过会提示并拒绝。
- 格式错误会给出**具体行号**，例如 `第 3 行格式错误：应有 2 个字段，实际 3 个。`。

文件通过浏览器的 `FileReader` 在本机读取，**不会上传**，页面内也不会发起任何网络请求。注意：文件内容不写入 URL，所以刷新页面或把链接发给别人后，需要重新拖入文件。

## URL 参数

页面加载时读取参数、回填表单并自动计算一次；修改参数时用 `history.replaceState` 更新地址栏，不刷新页面。

| 参数 | 取值 | 默认 | 说明 |
|---|---|---|---|
| `exp` | `a0` / `a2` / `b3` / `cmd` / `overview` | `a0` | 当前模块 |
| `graph` | `ring` / `grid` / `complete` / `ba` / `ws` / `two` | `two` | 图类型；`two` 是双簇 + 桥 |
| `n` | 4–300（A2 为 10–150） | 36（A2 为 50） | 顶点数；网格会修正为 `k²` |
| `iter` | 20–600 | 300 | A0 力导向 / 谱布局迭代次数 |
| `layout` | `circular` / `spring` / `spectral` | `spring` | A0 的 2D 布局 |
| `seed` | 整数 | 1 | 随机种子 |
| `views` | 200–3000 | 1200 | A2 候选视点数 |
| `lam` | 0–0.9 | 0.2 | B3 锚定强度 |
| `vlayout` | `fr` / `cube` | `fr` | A2 的 3D 布局 |
| `wo` / `we` | 0–1 | 0.5 | A2 重叠 / 边长权重，自动归一化 |
| `root` | 任意路径文本 | `D:/gd-exp` | 命令生成器的根目录 |
| `cmd` | `a3` / `a4` | `a3` | 命令生成器实验 |
| `cgraph` | `karate` / `davis` / `football` | `karate` | A3 图 |
| `corder` | `degree` / `moran` | `degree` | A3 排序 |
| `cmin` | `3` / `4` / `5` | `3` | A3 最小母题 |
| `cdata` | `synthetic` / `clhls` / `ukb` | `synthetic` | A4 数据 |
| `cnvar` | `7` / `20` / `40` | `7` | A4 变量数 |
| `cdiscover` | `corr` / `daggnn` / `hcm` | `corr` | A4 因果发现方法 |

参数非法（例如 `n=abc`、`n=9999`、`graph=nope`）会回退到默认值，并在页面顶部显示提示，不会静默忽略。

`file=1` 只表示“上次使用过本地边表”；因为文件内容不在链接里，打开这样的链接会显示提示并回退默认图。

### 可直接点的示例

- [A0：网格 n=36，力导向](<./index.html?exp=a0&graph=grid&n=36&layout=spring&seed=1>)
- [A0：完全图 K10](<./index.html?exp=a0&graph=complete&n=10&layout=spring&seed=1>)
- [A2：50 点，1200 个视点](<./index.html?exp=a2&n=50&views=1200&wo=0.5&we=0.5>)
- [B3：双簇 + 桥，λ=0.2](<./index.html?exp=b3&graph=two&n=36&seed=1&lam=0.2>)
- [命令：A4 / synthetic](<./index.html?exp=cmd&cmd=a4&cdata=synthetic&cnvar=7&cdiscover=corr>)

把 `./index.html` 换成部署后的站点地址即可分享。

## 部署

### Cloudflare Pages（三步）

1. 登录 Cloudflare Dashboard，进入 **Workers & Pages → Create → Pages → Upload assets**。
2. 新建项目，把包含 `index.html` 的文件夹拖进去（`README.md` 可一起放，不影响页面）。
3. 点 **Deploy**，得到 `https://<project>.pages.dev` 链接。

### GitHub Pages（三步）

1. 新建仓库，把 `index.html` 和 `README.md` 提交到 `main` 分支。
2. 推送到 GitHub（`git add . && git commit -m "site" && git push`）。
3. 仓库 **Settings → Pages → Build and deployment**，Source 选 **Deploy from a branch**，Branch 选 `main`、目录选 `/ (root)`，保存；稍等即得到 `https://<user>.github.io/<repo>/`。

两种部署都不需要构建设置；页面没有任何外部资源依赖，CDN 失败也不会白屏。

## 实现与近似

- 2D：圆形对照；Fruchterman–Reingold 力导向（斥力 `k²/d`、引力 `d²/k`、线性降温）；谱布局用拉普拉斯矩阵的 Fiedler 向量做 x/y，幂迭代近似并标注“近似”。
- 3D：把 FR 扩到三维；Fibonacci 球面均匀采样 3000 个方向，取前 V 个候选；在每个方向构造正交基投影。
- A2 得分：重叠点对数和边长 CV 各自做 z 分数，按归一化权重加权；权重是界面手调的，不是论文回归权重。
- B3：`(1-λ)·FR + λ·参考圆` 的坐标混合，只用于观察锚定强度对位移、交叉和边长均匀性的影响。
- 统计指标都按当前图与当前布局实时计算；交叉数在 `m > 900` 时跳过并显示“边太多，跳过”。
- 文件最多 300 个顶点；更大的图请用命令生成器在本地实验环境跑。
- 所有数字显示前做 `isFinite` 检查，非法值显示 `—` 并计入页脚错误计数。

## 上线前自查表（实际结果）

| 检查项 | 结果 | 证据 |
|---|---|---|
| 页面不含本机绝对路径 | ✅ | 页面全文检索 `C:\`、`Users`、`D:/dsh` 均为 0；命令根目录是默认值 `D:/gd-exp`，可编辑 |
| 不含真实 / 受限数据 | ✅ | 只有 UKB 的“需申请”提示，没有数据文件或真实记录 |
| 文件只在本机处理，无外发请求 | ✅ | 页面无 `fetch` / `XMLHttpRequest` / `WebSocket`；Network 只有 `file://` 文档请求 |
| 断网后仍可打开并计算 | ✅ | F12 Offline 后刷新，A0 网格仍算出 `m=60` |
| 375px 无整页横向滚动 | ✅ | `innerWidth=375`，`scrollWidth=375`，表格提示可见 |
| 复制链接 → 新窗口状态一致 | ✅ / ⚠️ | 预设图与参数状态通过 URL 复现（V3 刷新一致）；本地边表内容不写入链接，需重新拖入 |
| 换图 / 换参数后结论数字同步 | ✅ | 网格 `m=60` 结论余量 42；K10 `m=45` 结论“必然交叉”；A2 权重与视点数变化会改写得分为 1.959 / 1.990 等 |
| V1 网格 n=36 | ✅ | `m=60`、直径 `10`、`3n−6=102`、交叉 `0` |
| V2 完全图 K10 | ✅ | `m=45 > 24`，结论含“必然交叉” |
| V3 URL 复现并刷新 | ✅ | `?graph=grid&n=36&layout=spring` 刷新前后均为 `m=60` |
| V4 拖入 10 行环形边表 | ✅ | 显示 `n=10`、`m=10`、连通 `1` |
| V5 错误文件第 3 行 | ✅ | 显示 `第 3 行格式错误：应有 2 个字段，实际 3 个。` |
| V6 Network 无非本地请求 | ✅ | 仅 `file:///.../index.html` 文档请求 |
| V7 375px 无整页横向 | ✅ | 同上 |
| V8 断网刷新可计算 | ✅ | 同上 |

说明：复制链接的“同一状态”只对可编码进 URL 的预设图和参数成立；浏览器出于隐私限制不会把本地文件内容写进链接，这是设计约束，不是上传失败。
