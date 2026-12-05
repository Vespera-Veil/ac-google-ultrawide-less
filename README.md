# Google 搜索超宽屏样式

适用于通过 Tampermonkey 使用 AC-baidu 的 Google 搜索用户。`Less.txt` 保留响应式多列，并修复深色主题下结果卡片和综合搜索图片模块的白底。

## 只更新样式

在 Google 搜索结果页点击「自定义」，进入「谷歌配置」，开启「自定义样式表-支持Less.js」。将 [Less.txt](Less.txt) 的内容粘贴到样式框，点「保存谷歌」并刷新。也可以使用原来的 [样式表加载地址](https://raw.githubusercontent.com/Vespera-Veil/ac-google-ultrawide-less/refs/heads/main/Less.txt) 拉取并保存。

## 可选的 AC-baidu 本地修复版

[AC-baidu 27.28.1](userscripts/AC-baidu-google-fixed.user.js) 基于原版 AC-baidu 27.28。在 Tampermonkey 里备份原脚本，用修复版替换现有脚本内容，保存后刷新 Google。宽屏下综合结果会尝试自动展示每行最多 10 张图。Google 没有返回足够的缩略图时会保留可用结果。自动翻页遇到超时、请求错误或空结果时会清除加载提示，并在 Google 页面提供重试入口。

深色样式已在 Chrome 验证。自动展开、追加图片与翻页错误恢复通过本地测试，修复版仍待在 Tampermonkey 中完整实测。修复版关闭了原版自动更新，恢复时可把备份粘贴回原来的脚本。

脚本保留 AC 的署名，按 [GPL-3.0-only](userscripts/COPYING) 分发。原版发布于 [Greasy Fork](https://greasyfork.org/scripts/14178)。
