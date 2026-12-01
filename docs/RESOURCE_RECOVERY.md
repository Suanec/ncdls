# 缺失资源补齐记录

日期：2026-12-01。资源批次 `20261201.1`：补齐资源并打包到现有正式入口，游戏逻辑版本仍为 `20261126.2`。不开放新玩法；同步更新下载说明，数量、大小和进度读取当前清单。发布结果见 `reports/resource-release-20261201.json`。

## 下载来源

资源根地址来自 `config/decoded/resource-index.json`（原 `MediaMetaMap.ani9.base_url`）：

```text
https://cdn.game.chot.cn/resource/carcrewd_ncdls_wx
```

`src/shared/W.js` 的 `LM._u()`（约 17465 行）拼接规则：

```js
base_url + '/' + platform + '/' + (resource.v[platform] || 0) + '/' + resource.res
```

当前微信平台号为 `0`；索引中猫咪与打巨龙使用资源版本 `1`。资源版本不是微信缓存版本 `43`，也不是网页版本号。

例如打巨龙导弹模型：

```text
https://cdn.game.chot.cn/resource/carcrewd_ncdls_wx/0/1/res/other/nuochedajulong/bullet/Item_Missile.lh
```

直接将根地址与 `res/...` 拼接会 404；不能因此认定文件下架。每个文件的确切 URL、资源版本、来源父文件、HTTP 状态和 SHA-256 见 [下载清单](../reports/cdn-resource-recovery.json)。原服务未来可能变化，当前成功不代表永久可用。

## 本次结果

| 分类 | 索引文件 | 额外依赖 | 合计 |
| --- | ---: | ---: | ---: |
| 猫咪 `dls_cat` | 11 | 22（atlas、PNG） | 33 |
| 打巨龙 `other` | 246 | 234（网格、材质、贴图等） | 480 |
| 合计 | 257 | 256 | 513 |

网络原始字节合计 6,560,297（约 6.3 MiB），已归档到 `assets/res/dls_cat/`、`assets/res/other/`；只新增文件，没有覆盖旧资源。更新了资产哈希清单和资源索引缺口报告，没有伪造微信分包或改写 raw 缓存。

检查覆盖 JSON 解析、PNG/JPEG/Laya/Spine/FGUI 头、文件哈希、现有构建解码后的字节一致性；对模型/材质中的文件引用及 Spine 图集递归补齐后，扫描到的缺失依赖为 0。音频等未进行完整解码验收。动态拼接地址、FGUI 二进制内部引用、业务脚本及所有关卡尚未逐项验证，因此不将“下载齐了”表述为“玩法已可用”。

## 仍缺房间 2～12

原索引共 301 项，按源码对应的 `/0/0/res/room_N/...` 请求均返回 404；房间 2 的 `nocache` 路径样本也返回 404。原配置中这些资源使用微信分包，本机版本 43 的缓存当前只有 `room_1`。目前没有确认可用的房间 CDN 下载地址。

补齐路径：在这台 Mac 的微信原小游戏中进入对应房间，让微信完成下载，再运行 `npm run sync:resources`。手机访问网页不会生成 Mac 微信分包缓存。若原游戏升级到其他缓存版本，先核对版本，不混用新旧包。

CDN 恢复文件有独立的下载清单；现有 `sync:resources` 仍只描述微信缓存。它重建 `asset-manifest.json` 时可能不再列出这些 CDN 新文件，但不会删除它们；校验 CDN 资源需同时查看本次独立清单。`npm run resources` 显示的是微信分包状态，不能据此判断 CDN 文件是否齐全。
