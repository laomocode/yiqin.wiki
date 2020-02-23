欢迎使用yiqin项目的API Wiki！

在这个Wiki中，将会带你了解如何调用yiqin项目的api。

# API的获取
yiqin项目API来自于仓库根目录的`api.py`，此文件以GPLv3许可证开源。

这个Python程序是一个类，会从丁香园获取json数据并变为Python的字典类型。

但`api.py`依赖于requests、BeautifulSoup4和json模块，请先安装对应的依赖包再继续。

你可以通过以下代码进行初始化：
```python
from api import api
yiqin=api()
```
如果你想要自定义请求UA，你可以这么初始化：
```python
from api import api
yiqin=api(ua=请求的UA)
```
# API的相应函数
- `guonei()`函数：获取国内疫情信息
- `guowai()`函数：获取国外疫情信息
- `data()`函数：获取全国总人数信息