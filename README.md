# NativeCard MC 面板

由我们托管服务运营的 Minecraft 服务器的自托管管理面板。

## 它做什么
- 服务器所有者登录网页面板，管理他们从我们这里租用的 Minecraft 服务器。
- 浏览 Minecraft 模组和模组包，选择与加载器匹配的版本
  （Forge / NeoForge / Fabric）和 Minecraft 版本，然后将其安装在自己的服务器上。
-电源控制、文件管理器、计划重启和控制台访问。

## CurseForge API 的使用方法
-仅限服务器端，通过`GET /v1/mods/search`，`/v1/mods/{id}`，
  `/v1/mods/{id}/files`, `/v1/mods/{id}/files/{fileId}` 和 `.../下载链接`.
- 响应会缓存几分钟；预计流量约为
  每天 1,000-5,000 次请求，平均每秒低于 1 次请求。
- 文件仅在安装时下载一次，直接从官方 CurseForge CDN 下载。
- 如果作者禁用了第三方分发，该文件将被跳过，并且
  显示作者的项目页面。
- 我们从不重新分发、镜像、重新上传或发布下载链接。


## 联系我们
电子邮件：1490668840@qq.com
