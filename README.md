# yyslsTools-releases

`yyslsTools` 的公开增量更新发布库。所有文件以**散文件（独立资产）**形式发布在 GitHub Release 中，不做整包压缩，客户端可按文件级差异只下载变更部分。

## 目录说明

| 文件 | 说明 |
| --- | --- |
| `version.json` | 版本索引，记录当前最新版本、清单地址、资产地址模板 |
| `manifest.json` | 全量文件清单：每个文件的原始相对路径、资产名、大小、SHA-256 |

## 资产命名规则

GitHub Release 资产不支持子目录，因此资产名由原始相对路径扁平化得到：路径分隔符 `/` 替换为 `__`，其余非法字符替换为 `_`。

```
libs/chess/pikafish.exe   ->  libs__chess__pikafish.exe
sound/(SG)青花瓷.mid       ->  sound___SG_青花瓷.mid
```

> 以 `manifest.json` 中的 `a` 字段为准，不要自行推导。

## 增量更新流程（客户端）

1. 拉取 `version.json`，与本地版本比对；不同则继续。
2. 拉取目标版本的 `manifest.json`。
3. 遍历 `files`，对本地同路径文件计算 SHA-256，与 `h` 比对：
   - 一致 → 跳过（不产生任何流量）
   - 不一致或缺失 → 下载 `baseUrl + a`，校验 SHA-256 后落盘
4. 写入本地版本号。

单个文件下载地址：

```
https://github.com/SkyCityStudio/yyslsTools-releases/releases/download/v<版本>/<资产名>
```

## 说明

- 单个 Release 资产数量上限为 1000，文件较多时按 `v<版本>-part<N>` 拆分发布，`manifest.json` 中的 `baseUrl` 字段按文件分组给出。
- 本仓库仅存放发布产物，不包含程序源码。
