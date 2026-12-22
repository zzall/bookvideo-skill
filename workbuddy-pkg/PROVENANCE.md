# 归属与身份核验材料（PROVENANCE）

本包为「书单视频生成」技能的市场发布版。以下材料用于向审核方说明：**本技能与公开 GitHub 仓库 `zzall/bookvideo-skill` 属同一作者、同一份代码**，相似度来自「同源自建」，而非搬运他人作品。

## 一、身份对应

| 项目 | 值 |
| --- | --- |
| 作者 | Yufon（宇峰） |
| GitHub 账号 | `zzall`（https://github.com/zzall ，账号 ID 32048580） |
| 源码仓库 | https://github.com/zzall/bookvideo-skill |
| 本技能 ID | `os_b6a9cd9641d77b3e` |
| 市场落地页 | https://www.workbuddy.cn/share/asset?shareCode=E6p1UACCwGHnqrCNmfUL3p |
| 后端服务 | https://book.yufon.site （作者本人部署运营） |

## 二、关键核验点

1. **仓库内已写入本技能 ID**：仓库根目录 `WORKBUDDY_PROVENANCE.md` 载明技能 ID `os_b6a9cd9641d77b3e`。该 ID 只有市场侧发布者可见，将它写进仓库需具备仓库写权限，可反向证明「仓库所有者 = 市场发布者」。
2. **提交作者一致**：`WORKBUDDY_PROVENANCE.md` 的提交（commit `b25cf9c`）由 `zzall` 账号提交，提交作者邮箱与 WorkBuddy 平台登记的开发者邮箱为同一个邮箱。
3. **文件同源**：仓库内 `scripts/bookvideo.py`、`SKILL.md`、`references/` 与本包文件同一来源，本包只是按平台规范补齐 frontmatter、图标与打包结构。
4. **无第三方代码**：包内不含任何他人项目的代码片段、许可证文本或第三方素材（图标 `assets/icon.png` 由随包脚本 `make_icon.py` 本地生成）。

## 三、发布关系

- 仓库 = 源码与文档的公开可信源。
- 市场包 = 作者本人基于该仓库做的平台适配发布版（同作者、同代码）。
- 因此「市场包与公开仓库高度相似」属预期行为，请按「同作者自建项目」而非「搬运公开项目」审核。

## 四、如仍需核实

可通过 WorkBuddy 平台登记的开发者邮箱与作者联系，或在 GitHub 上直接联系 `zzall`。

---

更新日期：2026-12-22
