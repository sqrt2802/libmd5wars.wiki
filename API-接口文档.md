### API 接口调用文档

*当前 `main.js` 版本：**Alpha Preview v2***

在游戏中，一个号从字符串输入到生成具体战斗过程的流程如下图：

```text
字符串 -> hashstr/hasharr -> 面板数值、技能
  ↓              ↓               ↓         ---- 共同影响
| <------------- 战斗生成 -------------> |
```

`main.js` 对外暴露一个 class `Player` 用于存储号的属性，其类型结构可在 `main.js` 第 201 行处查看。\
例如，初始化格式 `new Player("1",true)` 表示加载名字 `1` 并计算属性。如果在初始化时传入了 false，会生成一个具有字符串和 hashstr/hasharr，但面板数值和技能均为空白的号，需要自行填入数值（DIY）def后再进行战斗。\
`Player` 的 `mhp`、`atk`、`def`、`spd`、`acr`、`luk` 均为数字变量，分别代表 HP/攻/防/速/技/运 数值。\
与技能相关的 8 个变量均以 c 开头，也是数字（注意不是布尔值），`cdef`、`cbit`、`cpos`、`cup`、`ccrs`、`ccnt`、`cang`、`cslp` 分别表示 防/狂/毒/垂/咒/绊/怒/晕。

用于生成战斗过程接口的函数是 `fightString`，接受两个 `Player` 类型参数，并以字符串形式返回完整战斗过程。

更多示例代码可在仓库的 `examples` 目录下获取。