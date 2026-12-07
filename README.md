# xnote · CoreGraph 官方数据

这个仓库存放 **CoreGraph Note 的官方数据**：示例知识图谱与官方内容包。
客户端只读两样东西：根目录的 `catalog.json`，以及它列出的包文件。

## 目录结构

```
catalog.json           # 客户端唯一入口（脚本生成，不要手写）
catalog.meta.json      # 可选的标题/说明/版本
packs/*.kgpack         # 纯内容包：只有正文，按"主分类 + 标题"挂到用户已有节点
graphs/*.kgbundle      # 整图：节点 + 关系 + 内容，导入后是一张完整的新图
```

## 发布流程

在 `core-graph-note` 仓库里执行（工具链在客户端仓，不在本仓库）：

```powershell
# 内容包：<src> 下每个含 content.json 的目录 = 一份正文
node scripts/official.js pack <src> packs\函数与导数.kgpack --title "函数与导数" --scope "数学.函数与导数"

# 整图：从客户端「导出备份」得到 .kgbundle，直接放进 graphs\

# 生成 catalog.json（自动算 sha256 与体积）
node scripts/official.js catalog .

cd <本仓库>; git add -A; git commit -m "更新官方内容"; git push
```

## 三条硬规矩

1. **先打包，再生成 catalog。** 包改过却不重跑 `catalog`，客户端会以哈希不一致拒绝安装。
2. **不要手改 `sha256` / `bytes`。** 手写哈希迟早写错，客户端宁可不装也不装错。
3. **仓库必须公开可匿名读。** 当前客户端不带凭据。

## 客户端那边会发生什么

- 整图：**永远新建一张图**（`<图名> (2).kgraph`），不会覆盖用户改过的库。
- 内容包：只写正文，且**只挂到还没有内容的节点**；用户自己写的正文优先。
- 装过的版本记在本地 `official\state.json`，同一个包再点安装会直接返回"已是最新"。
## 镜像与分发

gitee 对程序请求整站返回 403（WAF），客户端取不到这里的文件，所以本仓同步一份到 GitHub，由 jsDelivr 分发：

- 主仓：`https://gitee.com/XSleepy/xnote`（你改这里）
- 镜像：`https://github.com/YSleepy/xnote`（分支 `main`）
- 客户端默认读：`https://cdn.jsdelivr.net/gh/YSleepy/xnote@main`

改完数据后推两处：

```powershell
git push origin master          # gitee
git push github master:main     # GitHub 镜像（remote 已配好）
```

jsDelivr 对 `@main` 有缓存，推送后一般几十秒生效；急用可以带版本号 `@<commit>` 访问。
