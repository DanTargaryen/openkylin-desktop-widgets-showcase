# openKylin 桌面小插件在线图鉴

[打开图鉴](https://dantargaryen.github.io/openkylin-desktop-widgets-showcase/docs/index.html#gallery) · [官方源码与安装说明](https://gitee.com/openkylin/openkylin-desktop-widgets/blob/main/atomic-widgets/README.md) · [贡献指南](https://gitee.com/openkylin/openkylin-desktop-widgets/blob/main/CONTRIBUTING.md)

本站展示 19 款插件，共 114 张三档深浅色预览。点击卡片即可比较三档尺寸、切换预览主题并查看单独安装命令。Git 工作台、速算草稿本、输入法助手、专注计划和配色对比度的弹窗还可跳转至贡献者的合并记录。旧版桌面全景和性能图表覆盖原有 14 款插件。

[Git 工作台](https://dantargaryen.github.io/openkylin-desktop-widgets-showcase/docs/index.html?preview=git-desk#gallery)由[李启扬贡献（!13）](https://gitee.com/openkylin/openkylin-desktop-widgets/pulls/13)。在 Peony 大卡中可切换最多 4 个本地仓库，查看文件改动和近 14 天的提交趋势。网页使用示例数据，不会读取本地仓库。单独安装时，在源码的 `atomic-widgets` 目录执行 `./install.sh git-desk`。脚本会按需构建共享后端 `1.1.0+gitdesk1`，请先安装 [Git、CMake、C++ 编译器和 Qt 5 开发依赖](https://dantargaryen.github.io/openkylin-desktop-widgets-showcase/docs/index.html#install)。

速算草稿本的大卡可以复制带公式和数值的 TSV 表格。将内容粘贴到表格软件后即可另存为 XLSX。独立安装包依赖 `qml-module-qtquick-layouts`。

输入法助手需要 Fcitx 5 和包含输入法控制功能的新版原生后端。网页仅提供预览和安装命令。窗口记忆等选项还需配套的 OK 拼音引擎，详见[实际使用条件](https://gitee.com/openkylin/openkylin-desktop-widgets/blob/main/atomic-widgets/README.md#输入法助手)。

## 如何同步预览图

1. 先在官方源码仓库中按贡献指南渲染并检查预览。每款插件有浅色、深色两组图片，每组包含小号 136 × 136、中号 296 × 136 和大号 296 × 296 三张 PNG。圆角外应透明，直接截取黑底窗口会让黑角出现在网页上。
2. 将已合入的图片原样复制到此仓库的同名路径 `atomic-widgets/assets/previews/<插件名>/`。例如专注计划的大图是 `focus-plan/large-light.png` 和 `focus-plan/large-dark.png`。无需上传安装包、虚拟环境或构建缓存。
3. 新增插件时，同步更新 `docs/index.html` 中的 `WIDGETS`、搜索与分类计数、预览入口和安装说明。性能数据应注明实际测量的版本和范围。
4. GitHub Pages 从 `main` 根目录发布。部署完成后，从[站点首页](https://dantargaryen.github.io/openkylin-desktop-widgets-showcase/)进入，检查搜索、筛选、三档切换、弹窗和安装命令。请在桌面与窄屏下分别查看深浅主题，用新浏览器会话排除缓存影响。

## 本地查看

在此仓库根目录运行 `python -m http.server 8000 --bind 127.0.0.1`，访问 <http://127.0.0.1:8000/>。站点使用静态 HTML、CSS 和 JavaScript，不需要前端打包工具。
