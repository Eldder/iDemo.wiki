Electron 是一个可以使用 Web 技术如 JavaScript、HTML 和 CSS 来创建跨平台原生桌面应用的框架。借助 Electron，我们可以使用纯 JavaScript 来调用丰富的原生 APIs。

Electron用 web 页面作为它的 GUI，而不是绑定了 GUI 库的 JavaScript。它结合了 Chromium、Node.js 和用于调用操作系统本地功能的 APIs（如打开文件窗口、通知、图标等）

详见 [Electron 快速入门](https://github.com/nodejh/nodejh.github.io/issues/39)。

electron-forge config demo : forge.config.js
~~~JavaScript
module.exports = {
  packagerConfig: {
    "asar": true,
    "overwrite": true,
    "appCopyright": "eldder@qq.com",
    "createDesktopShortIcon": true,
    "createStartMenuShortIcon": true
  },
  rebuildConfig: {},
  makers: [
    {
      name: '@electron-forge/maker-squirrel',
      config: {},
    },
    {
      name: '@electron-forge/maker-zip',
      platforms: ['darwin'],
    },
    {
      name: '@electron-forge/maker-deb',
      config: {},
    },
    {
      name: '@electron-forge/maker-rpm',
      config: {},
    },
  ],
};
~~~