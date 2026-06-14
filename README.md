# app-list plugin for uiauto.dev

这个插件主要提供给 uiauto.dev server 端，展示 Android 设备上已安装的应用列表，支持搜索包名、查看版本，以及按需获取单个应用的详细信息。

## 安装

```sh
git clone git@github.com:uiautodev-plugins/app-list.git ~/.uiautodev/plugins/app-list
```

## 使用

- 启动 uiauto.dev server 端 <https://desktop.uiauto.dev>
- 选择 Android 设备进入，进入到插件 Tab 页
- 打开「应用列表」插件，浏览、搜索应用包名
- 点击某一行的「详细」按钮，查看应用名称、包名和版本等信息

## 本地调试

```sh
npm install
npm run dev
```

## LICENSE

[MIT](LICENSE)
