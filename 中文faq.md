# kindlepdfviewer FAQ
欢迎大家一起编辑，把自己觉得好玩的技巧和修改都加进来。

## 使用疑问
### 中文显示乱码
**Q**: 为了体验原生系统，特地重新reset to factory defaults 重装了 我的kindle3,越狱后汉化，用字体破解和debug实现，原生系统正常显示中文，但是用kindlepdfviewer打开txt,epub,mobi的文件，中文字体都是???的显示，英文貌似正常……请问这正常吗，还是可能我reset后哪步汉化出错了？看到打开文件有个显示register fonts(大概这个意思，注册字体？)然后打开文件中文一堆乱码……

**A**: 这个是正常的，因为kpv默认使用英文字体，所以中文字体都会显示为???，解决方法是阅读文档时在字体菜单里面选择支持中文的字体，步骤如下：
* 打开电子书
* 点击`f`，调出字体菜单
* 选择任意一个支持中文的字体。kpv自带支持中文的字体有：**Droid Sans Fallback**, **AR PL SungtiL GB**。你也可以把自己喜欢的字体（ttf或cff）放到fonts目录下，kpv在启动时会将其自动载入字体列表中。


## Hacks