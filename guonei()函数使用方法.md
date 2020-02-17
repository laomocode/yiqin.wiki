首先，你要选择对应的省份，排序从疫情最严重的地区到疫情最不严重的地区。将由项数来表示。例如下面的代码：
```python
data=yiqin.guonei()
print(data[0])
```
将输出疫情最严重的省份（也就是湖北）以字典的方式输出数据。

在省份的数据的字典中，有几个项目您可以调用：
- `provinceName`：字符串格式，省份名称
- `provinceShortName`：字符串格式，没有“省”字的省份名称
- `currentConfirmedCount`：数字格式，现存确诊人数
- `confirmedCount`：数字格式，累计确诊人数
- `curedCount`：数字格式，治愈人数
- `deadCount`：数字格式，死亡人数

如果要获取这个省的其他市的数据，您可以选择`cities`选项，顺序和省份一样，将由项数来表示。例如下面的代码：
```python
print(data[0]['cities'][0])
```
将会输出疫情最严重的省份中的最严重的城市的相关信息的字典数据（也就是湖北武汉）。

在城市的字典中，有几个项目你可以调用：
- `cityName`：字符串格式，城市的名称
- `currentConfirmedCount`：数字格式，现存确诊人数
- `confirmedCount`：数字格式，累计确诊人数
- `curedCount`：数字格式，治愈人数
- `deadCount`：数字格式，死亡人数