本次是通过下载deb包安装的。

# 下载安装

从[搜狗拼音输入法 for linux](http://pinyin.sogou.com/linux/) 官网上面可以看到下载链接。下载最新版**搜狗输入法 for Linux v1.2.0.0056**。 

下载下来的文件为：sogoupinyin_1.2.0.0056_amd64.deb

因为系统是Ubuntu 14.04，所以安装非常简单。双击打开下载的文件之后会自动进入ubuntu软件中心进行安装。只需要等待全部安装完毕就行了。但目前还没法立即使用。

接下来去**Languages Support > Language**看看**Keyboard input method system**选项，在我的系统里面可以看到**fcitx**、**IBus**和**NONE**三个选项，是不是选择**fcitx**。确认无误就可以注销，然后重新登陆。

重新登陆回来后，发现顶部条右上角的键盘图标变了，点击该图标，接着点击里面的配置，就进入**fcitx**的配置界面，里面添加搜狗输入法即可。然后就可以使用*Ctrl+Space*快捷键切换输入法了。

# 使用

基本该有的功能都有了，很强大的。然后Fcitx还带有附加组件的功能，完整看了一遍才知道，搜狗输入法是实现了众多强大的Fcitx附加组件。

数了下，里面集成了16个附加组件：

* **Clipboard** 剪贴板
* **Quickphrase** 快速输入
* **Input method selector** 输入法选择器
* **Spell** 拼写检查
* **Simplified Chinese To Traditional Chinese** 简体转繁体
* **Auto English Mode** 自动英文模式
* **Keyboard Layout** 键盘布局
* **Sogou Cloud Pinyin** 搜狗云拼音
* **Sogou Pinyin** 搜狗拼音
* **kimpanel** kim面板 Fcitx的用户界面，基于DBus开发。
* **X Keyboard Integration** X集成键盘
* **Punctuation Support** 支持中文标点符号
* **Fullwidth Character** 支持中文全角字符
* **Classic** 经典Fcitx界面
* **Fcitx Unicode Typing Support** 支持Unicode编码
* **Virtual Key Board** 支持虚拟键盘

# 技巧

1 剪贴版功能

默认已安装剪贴板附加组件。按 `Ctrl+;`  快捷键进入该剪贴板插件的剪贴板模式，显示缓存在剪贴板的记录，按数字键进行黏贴操作。

2 词组快速输入功能

需要先配置**~/.config/fcitx/data/QuickPhrase.mb**文件，以`key value`的方式配置，即输入key就可以输出value。

```
$ cat .config/fcitx/data/QuickPhrase.mb 
smile （・∀・）
kira (ゝ∀･)
angry (￣ー￣)
angry ヽ(｀д´)ﾉ
cry (つД`)
shock (°Д°)
satisfy (￣ˇ￣)
```

默认是按semicolon（分号）键，会进入Quickphrase模式，但这里会跟搜狗输入法冲突，所以按官方wiki的[建议](https://fcitx-im.org/wiki/QuickPhrase)将快捷键改为`` Super+` ``。

# 快捷键

`Ctrl + Space` 切换输入法，感觉`Shift`键起同样的功能

`Ctrl + .` 切换中文/英文标点

`Ctrl + Shift + B` 切换虚拟键盘

`Ctrl + Shift + F` 切换简体/繁体字

`Shift + Space` 切换半角/全角符号

# 问题

1 系统的**Text Entry**设置里面是找不到搜狗输入法的？

可能是ubuntu的**Text Entry**设置默认是用IBus输入法的？

2 在**fcitx**的配置界面添加搜狗输入法，接着切换到搜狗输入法后，就找不到**fcitx**的配置界面了？

经过一番查看，找到进入**fcitx**配置界面的地方了，依次在**搜狗拼音输入法设置>高级>Fcitx设置**这个位置。

# 参考

1. [搜狗输入法 for linux](http://pinyin.sogou.com/linux/)
2. [Fcitx - Fcitx](https://fcitx-im.org/wiki/Fcitx) 对应的中文页面 [小企鹅输入法 (Fcitx) - Fcitx](https://fcitx-im.org/wiki/Fcitx/zh-cn)
3. [Category:Addon-Fcitx](https://fcitx-im.org/wiki/Category:Addon)对应的中文页面[分类: 附加组件 - Fcitx](https://fcitx-im.org/wiki/Category:Addon/zh-cn)


