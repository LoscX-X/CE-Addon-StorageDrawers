# CE-Addon-StorageDrawers

简体中文 · [English](README.en.md) · [下载 CE 包](https://raw.githubusercontent.com/LoscX-X/CE-Addon-StorageDrawers/main/CE-Addon-StorageDrawers-CE-resources.zip) · [反馈问题](https://github.com/LoscX-X/CE-Addon-StorageDrawers/issues)

![储物抽屉插画，展示单格、双格和四格木质抽屉](assets/drawers.png)

**储物抽屉**将 [StorageDrawers](https://github.com/jaquadro/StorageDrawers) 移植到 Paper 和 CraftEngine。把挖矿带回的物品分格存放，站在抽屉前就能看见库存。压缩抽屉中的铁块、铁锭和铁粒共用一份库存，存入 9 个铁锭就可以取出 1 个铁块。

## 安装

需要 **Paper 26.3、Java 25、CraftEngine 26.10-SNAPSHOT**。本仓库提供插件源码和配套 CE 包。**ZIP 只含 CE 配置和资源，插件 JAR 需要另行构建。**

1. 按[构建说明](BUILD.md)生成 `CE-Addon-StorageDrawers.jar`，停服后放入 `plugins/`。升级时先移出旧的 `StorageDrawers-CE.jar`。
2. 解压 [CE 包](CE-Addon-StorageDrawers-CE-resources.zip)，确认服务器上存在 `plugins/CraftEngine/resources/storagedrawers/pack.yml`。
3. 启服后执行 `/ce reload all`，让玩家加载新生成的合并资源包。使用 CraftEngine 客户端模组时，先将 CE 的 `resource-pack.generate-mod-assets` 设为 `true`。
4. 在 CraftEngine 物品浏览器找到 **StorageDrawers · 储物抽屉**，放置一个橡木抽屉，用圆石试一次存取。

CoreProtect 为可选依赖，提供容器日志和 `inspect` 查询。请使用与服务器版本匹配的构建。

**旧服升级**请先备份世界和原有 CE 包。本次汉化调整了 22 个物品的显示名，所有物品 ID 保持不变。已有物品如果保留旧名称，可能无法和新物品直接堆叠。

## 玩家操作

对准抽屉正面要操作的格子。

| 操作 | 效果 |
| --- | --- |
| 右键 | 存入手中的物品 |
| 半秒内再次右键同一格 | 继续存入背包里的同类物品，直到装满 |
| 左键 | 取出 1 个 |
| 潜行 + 左键 | 最多取出 1 组 |
| 空手潜行 + 右键 | 打开抽屉管理界面，查看库存和升级 |

木质抽屉有全深、半深和多种分格。用镶框工作台更换外观，用钥匙锁定物品类型。管理器与连接件可以把多个抽屉接入同一网络，配合漏斗和磁力升级收集物品。搬家时，正常挖下的抽屉会保留内容和升级。

[插件配置](src/main/resources/config.yml)默认开启正面数量显示，关闭瞄准时的顶部悬浮提示。可分别调整 `display.front-quantity-default` 和 `aim-hologram.enabled`。

## 开发与许可

在服务器主线程上通过 [`StorageDrawersApi.get()`](src/main/java/com/cendreal/storagedrawers/api/StorageDrawersApi.java) 或 Bukkit `ServicesManager` 访问已加载区块中的抽屉。API 支持库存读写、升级、状态设置和[事件](src/main/java/com/cendreal/storagedrawers/api/event)。

本项目采用 [GPL-3.0](LICENSE)。上游 StorageDrawers 代码和资源保留 [Justin Aquadro 的 MIT 声明](src/main/resources/licenses/StorageDrawers-MIT.txt)。
