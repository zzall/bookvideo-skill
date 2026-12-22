# WorkBuddy 技能市场归属与身份核验声明

本文件用于向 WorkBuddy 开放平台说明：**本仓库与 WorkBuddy 技能市场上的「书单视频生成」技能，属同一作者、同一份代码**。它不是第三方转载，也不是把别人的开源项目打包上架。

## 一、身份对应关系

| 项目 | 值 |
| --- | --- |
| GitHub 账号 | `zzall`（https://github.com/zzall，账号 ID 32048580，2017-09-18 注册） |
| 作者 | Yufon（宇峰） |
| 本仓库 | https://github.com/zzall/bookvideo-skill （由 `zzall` 本人创建并持有） |
| WorkBuddy 技能名称 | 书单视频生成 |
| WorkBuddy 技能 ID | `os_b6a9cd9641d77b3e` |
| 市场落地页 | https://www.workbuddy.cn/share/asset?shareCode=E6p1UACCwGHnqrCNmfUL3p |
| 后端服务 | https://book.yufon.site （作者本人部署运营） |

## 二、如何交叉验证

1. 打开本仓库，能看到 `scripts/bookvideo.py`、`SKILL.md`、`REFERENCES/` 等文件，与 WorkBuddy 市场包内文件同源。
2. 本仓库的提交历史由 `zzall` 账号提交（包括本文件所在的提交）。
3. 本仓库内出现 WorkBuddy 技能 ID `os_b6a9cd9641d77b3e`——这个 ID 只有该技能在市场侧的发布者才能拿到，能与仓库写入权对应上，即证明仓库所有者 = 市场发布者。
4. 市场包内同时附带 `AUTHORS.md` 与 `PROVENANCE.md`，指向本文件。

## 三、发布关系说明

- 本仓库是**源码与文档的公开可信源**（source of truth）。
- WorkBuddy 技能市场里的版本，是作者本人把本仓库代码**按平台规范做适配后的官方发布版**（补齐 frontmatter、`skill.json` 兼容层、市场图标等）。
- 因此“市场包与公开仓库内容相似”是**设计如此**，而非搬运他人在先作品。

## 四、联系方式

如需核实身份或授权关系，请通过 WorkBuddy 平台登记的开发者邮箱与作者联系；也可以在 GitHub 上直接给 `zzall` 发消息。

---

作者：Yufon（`zzall`）
最后更新：2026-12-22
