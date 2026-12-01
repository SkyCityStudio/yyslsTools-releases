# yyslsTools-releases

`yyslsTools` 的公开增量更新发布库。所有文件以**散文件（独立资产）**形式发布在 GitHub Release 中，不做整包压缩，客户端可按文件级差异只下载变更部分。

当前版本：**v1.2.1** · 文件数：**76** · 总体积：**约 713 MB**

## 目录说明

| 文件 | 说明 |
| --- | --- |
| `version.json` | 版本索引：最新版本号、清单地址、资产地址前缀 |
| `manifest.json` | 全量文件清单：原始相对路径 → 资产名、大小、SHA-256 |

## 资产命名规则

GitHub Release 资产不支持子目录，且文件名只允许 `0-9 A-Z a-z . _ -`，因此资产名由原始相对路径扁平化得到：

1. 路径分隔符 `/` 替换为 `__`
2. 非法字符（含中文）编码为 `_uXXXX`（Unicode 码位，可逆）
3. 超过 160 字符时截断并追加路径 SHA-1 前 10 位

```
libs/chess/pikafish.exe            ->  libs__chess__pikafish.exe
Assets/Agent/macro_炸鱼/session.json ->  Assets__Agent__macro__u70b8_u9c7c__session.json
```

> 请以 `manifest.json` 中的 `a` 字段为准，不要自行推导。

每个资产的 **`label` 字段保存原始相对路径**（支持中文与 `/`），Release 页面即按真实目录结构展示；`name` 才是实际下载地址的组成部分。两者对照关系如下：

| name（URL 实际使用） | label（页面展示） |
| --- | --- |
| `libs__chess__pikafish.exe` | `libs/chess/pikafish.exe` |
| `macros___u5237_u6728_u5934_u00201.0_u0020_u7248_u672c_uFF08_u4ec5_u9650_u56fd_u9645_u670d_uFF09.json` | `macros/刷木头 1.0 版本（仅限国际服）.json` |

> 注意：`label` 仅用于展示，**不能**用于拼接下载地址。

## 增量更新流程（客户端）

1. 拉取 `version.json`，与本地版本比对，相同则结束。
2. 拉取 `manifest.json`，得到目标版本全量文件列表。
3. 对每个条目比对本地文件的 SHA-256（`h`）：
   - 一致 → 跳过，不产生任何下载流量
   - 不一致或缺失 → 下载 `baseUrl + a`，校验 SHA-256 后写入 `路径`
4. 清理本地多余文件后写入新版本号。

单文件下载地址：

```
https://github.com/SkyCityStudio/yyslsTools-releases/releases/download/v<版本>/<资产名>
```

## 范围说明

- 本库**不包含** `sound/` 目录（乐谱素材，25352 个文件），该目录不参与增量更新。
- 本仓库仅存放发布产物，不包含程序源码。
- `version.json` / `manifest.json` 走 `raw.githubusercontent.com`，文件本体走 Release 资产（CDN）。
- 单个 Release 资产上限为 1000，当前 76 个，未触及拆分阈值。
