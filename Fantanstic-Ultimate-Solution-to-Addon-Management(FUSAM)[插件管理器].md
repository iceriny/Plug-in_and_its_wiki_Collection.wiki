## [链接](https://gitlab.com/Sidiousious/bc-addon-loader)

## 简介
这是一个一站式的插件管理器，基本集成了所有的常用插件（BCX、FBC等），常用的插件都可以在这里看到介绍和加载安装，并绑定BC账户激活。

## 详情说明

## 安装(搬运自->[这里](https://sidiousious.gitlab.io/bc-addon-loader/)，本站翻译)
要运行FUSAM，请选择以下提到的其中一种方法。
所有方法都将始终启动最新版本的FUSAM，无需在您这一端做任何更改。
FUSAM是开源的。

- 自动TamperMonkey加载器：
    1. 安装Tampermonkey（商店链接：[Chrome](https://chromewebstore.google.com/detail/%E7%AF%A1%E6%94%B9%E7%8C%B4/dhdgffkkebhmkfjojejmpbldmpobfkfo)，[Firefox](https://addons.mozilla.org/en-US/firefox/addon/tampermonkey/)，[Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/%E7%AF%A1%E6%94%B9%E7%8C%B4/iikmkjmpaadaobahmlepeloendndfphd)）
    2. 打开以下页面并确认脚本安装：[链接](https://sidiousious.gitlab.io/bc-addon-loader/loader.user.js)

- 手动书签加载器（桌面）：
    1. 将下面代码内容选中拖到您的书签栏：
    2. 在俱乐部（或登录界面）时点击该书签
```javascript
javascript:(function(){if(window.FUSAM===undefined){let n=document.createElement("script");n.type="module";n.setAttribute("src","https://sidiousious.gitlab.io/bc-addon-loader/fusam.js?_=%22+Date.now());document.head.appendChild(n);}})();
```

- 手动书签加载器（移动：Android）：
    1. 复制下面代码字段中的所有内容
    2. 点击“三个点” -> 书签星号 -> 编辑（出现在弹出窗口底部）
    3. 长按URL中的文本（或全选）并粘贴已复制的文本
    4. 使用左上角的返回箭头退出书签菜单
```javascript
javascript:(function(){if(window.FUSAM===undefined){let n=document.createElement("script");n.type="module";n.setAttribute("src","https://sidiousious.gitlab.io/bc-addon-loader/fusam.js?_="+Date.now());document.head.appendChild(n);}})();
```
    - 激活方法：
        1. 进入俱乐部
        1. 点击URL栏
        1. 输入您保存的书签名称
        1. 点击它（左侧会有星号）
        1. 不要尝试从书签列表中选择书签，这样无法工作！

- 手动书签加载器（移动：iOS）：
    1. 选中段落末代码字段中的所有内容
    1. 点击“分享” -> “添加书签”并保存
    1. 打开书签列表 -> 点击“编辑”（在弹出窗口底部）
    1. 选择您刚刚保存的书签
    1. [如果适用] 选择“更多” -> “编辑书签”
    1. 点击URL旁边的“x”以清除并粘贴已复制的URL
    1. 使用右上角的“完成”退出书签菜单
```JavaScript
javascript:(function(){if(window.FUSAM===undefined){let n=document.createElement("script");n.type="module";n.setAttribute("src","https://sidiousious.gitlab.io/bc-addon-loader/fusam.js?_="+Date.now());document.head.appendChild(n);}})();
```
    - 激活方法：
        1. 进入俱乐部
        1. 打开书签列表
        1. 点击您保存的书签