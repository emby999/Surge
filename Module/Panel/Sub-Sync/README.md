<h1 align="center">Sub-Sync</h1>


<p align="center">
<img src="https://raw.githubusercontent.com/emby999/Surge/Master/Module/Panel/Sub-Sync/img/Sub-Sync.PNG" width="300"></img>
</p>

## 功能
2. 自动过滤内置策略与无效回环节点，重名节点自动编号，并透传 `Subscription-Userinfo` 流量及到期信息
4. 面板展示缓存状态、节点数量、DoH / Host 条目数、流量与到期信息及最后同步时间，支持手动点击刷新

## How to use
### 1. 安装环境
**需要支持模块参数（`#!arguments`）与面板功能的 Surge iOS / macOS**

### 2. 相关链接
> **主模块安装链接 :** `https://raw.githubusercontent.com/emby999/Surge/Master/Module/Panel/Sub-Sync/Moore/Sub-Sync.sgmodule`<br>
> **DoH / Host 模块链接 :** `http://sub.sync/module.sgmodule`<br>
> **节点列表链接 :** `http://sub.sync/nodes.list`

### 3. 参数说明
| 参数名 | 默认值 | 说明 |
| --- | --- | --- |
| `doh` | `true` | 是否同步上游加密 DNS（`true` / `false`） |
| `merge_mode` | `override` | DoH 合并模式（`override` / `append` / `insert`） |

### 4. 安装与使用步骤
1. 打开 **Surge → 模块 → 通过 URL 安装**，粘贴主模块安装链接并填写参数（`url` 为必填项）
2. 启用主模块后，在需要引入节点的策略组中配置：`policy-path = http://sub.sync/nodes.list`
3. 如需同步上游加密 DNS 与 Host，在 **Surge → 模块 → 通过 URL 安装** 中添加 `http://sub.sync/module.sgmodule` 并启用

**两次更新之间建议间隔 5 分钟以上，否则可能因 GitHub Raw 缓存未刷新导致更新失败。**

## 作者

---





---



