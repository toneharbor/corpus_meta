# corpus_meta

语料索引的**发布仓库**，由 [corpus](https://github.com/toneharbor/corpus) 自动生产，
请勿手工修改本仓库内容——下次发布会整体覆盖。

## 内容

| 路径 | 说明 |
|---|---|
| `corpora.json` | 站点注册表：语料列表、条目总数、卷数、版本指纹 |
| `chp2025/manifest.json` | 2025 年版目录索引（6347 条） |
| `chp2020/manifest.json` | 2020 年版目录索引（6080 条） |
| `pagefind/` | 全文检索索引（Pagefind 产物） |

## 为什么单独一个仓库

站点仓库 `chp_web` 用 git submodule 依赖本仓库。submodule 的粒度是整个仓库，
无法只取子目录——如果直接依赖 `corpus`，会连带拉下 337M 的 JSON 与图片源资产，
而站点实际只需要这里的 99M 索引。因此把索引单独成库。

## 版本

每个语料版本对应一个 commit 与一个 tag，`chp_web` 通过切换 submodule 指针升级。
`corpora.json` 里各语料的 `version` 是 manifest 内容的 md5 前 10 位，可用来核对。

## 生产与发布

```bash
cd ../corpus
uv run python chp/scripts/build.py --all          # 生产 md / manifest / pagefind
uv run python chp/scripts/publish_meta.py --push  # 发布到本仓库
```
