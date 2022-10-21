## 简介
  * 安装后无需任何配置，即可为移动端启用双语字幕，Web端解锁全部翻译语言选项，选择任一翻译语言，即为原始语言与翻译语言双语字幕
     * 注：听译字幕以单词为单位分割，不支持双语

## 功能列表
  1. 支持`Web端`的`播放器`全翻译语言选项解锁及双语言
  2. 支持`Web端`和`移动端`有字幕视频的`自动翻译`(不支持`自动生成`的听译字幕)
     * 当选择任意语言`普通字幕`时，双语字幕`首选语言`均为BoxJs中设置的`首选语言`且为翻译字幕（暂未做官方字幕查询）
     * 当选择`自动翻译`中的`翻译字幕`时，双语字幕分别为`原语言`及`目标语言`
  * 注：本插件不适用于`tvOS`上的YouTube app（无法MitM`tvOS`上的`www.youtube.com`）

## 使用说明
### 配置方法
  * 方法1: 直接使用
    * 采用默认配置
      * 默认主语言`中文（自动）`，副语言`英文（自动）`
      * 提供官方中文的平台的语言选项为`官方字幕`和`Google翻译`
      * 未提供中文的平台的语言选项为`Google翻译`
      * 不兼容[^4]平台的替换语言选项为`Google翻译`
  * 方法2: 配合`BoxJs`及订阅使用
    1. 安装`BoxJs`插件并更新引用资源或脚本:
       * 安装方法及下载链接详见: [🧰 BoxJs](./🧰-BoxJs)
    2. 在`BoxJs`的配置面板中进行个性化设置:
      1. 浏览器访问[BoxJs.com](http://boxjs.com)
      2. 在[`应用`](http://boxjs.com/#/app)页面点开`DualSubs`折叠
      3. 根据需要配置每个流媒体平台的设置

## 安装链接
### 🆕V0.4版
  * 因v0.4版结构升级，旧版用户请清空[`DualSubs在BoxJs的全部设置`](./在BoxJs中清除DualSubs的储存数据#清除全部储存数据)后重新设置
  * 本模块不含YouTube平台支持，如需要请单独下载
  * Loon:
    * 🆕点击一键安装: [DualSubs.YouTube.plugin](https://api.boxjs.app/loon/import?plugin=https://raw.githubusercontent.com/DualSubs/DualSubs/main/plugin/DualSubs.YouTube.plugin "🍿 DualSubs for ▶ YouTube") 
    * `插件`链接: [DualSubs.YouTube.plugin](../blob/main/plugin/DualSubs.YouTube.plugin?raw=true "🍿 DualSubs for ▶ YouTube")
  * Quantumult X:
    * 🆕点击一键安装: [DualSubs.YouTube.qxrewrite](https://api.boxjs.app/quanx/add-resource?remote-resource=%7B%22rewrite_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2FDualSubs%2FDualSubs%2Fmain%2Fqxrewrite%2FDualSubs.YouTube.qxrewrite%3Fraw%3Dtrue%2Ctag%3D%EF%BF%BD%EF%BF%BD%20DualSubs%20for%20%E2%96%B6%20YouTube%22%5D%7D "🍿 DualSubs for ▶ YouTube")
    * `重写`链接: [DualSubs.YouTube.qxrewrite](../blob/main/qxrewrite/DualSubs.YouTube.qxrewrite?raw=true "🍿 DualSubs for ▶ YouTube")
  * Surge(Shadowrocket):
    * 🆕点击一键安装(Shadowrocket): [DualSubs.YouTube.sgmodule](https://api.boxjs.app/shadowrocket/install?module=https://raw.githubusercontent.com/DualSubs/DualSubs/main/sgmodule/DualSubs.YouTube.sgmodule "🍿 DualSubs for ▶ YouTube")
    * `模块`链接: [DualSubs.YouTube.sgmodule](../blob/main/sgmodule/DualSubs.YouTube.sgmodule?raw=true "🍿 DualSubs for ▶ YouTube")
  * Stash:
    * `覆写`链接: [DualSubs.YouTube.stoverride](../blob/main/stoverride/DualSubs.YouTube.stoverride?raw=true "🍿 DualSubs for ▶ YouTube")

## 更新日志
  * 
