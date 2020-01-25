## CGAssistant.exe不是有效的Win32程序

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/31.png?raw=true)

CGA不支持XP，建议换win10或者win7。

## 运行脚本显示Cannot find module 'bindings'

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/23.png?raw=true)

CGA主目录的CGAHook.dll被杀软删除，请检查杀软隔离区。

## 附加进程失败，读取共享内存失败

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/19.png?raw=true)

1、尝试以管理员权限启动CGAssistant

2、如果(1)不行，则在cmd中输入netstat -ano查看是什么进程占用的4396端口，0.0.0.0开头的和127.0.0.0开头都要看。

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/20.png?raw=true)

如果有进程占用4396端口，则根据PID（最右边那一列）在任务管理器里寻找到该进程，将其结束。

如果任务管理器里没有PID这一列，你可以通过如图所示方式打开。

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/21.png?raw=true)

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/22.png?raw=true)

## 为什么脚本自动寻路到某个地图之后就原地站着不继续走了？为什么脚本走到某个地方就会卡住？

因为地图没探完，没有探索的黑色的区域是无法自动寻路的，你可以手动走一遍或者使用地图选项卡中的“下载地图”功能（可能需要等待几十秒才能下载完地图。

## 如何设置自动堆叠？

物品选项卡中右键物品->添加到自动堆叠-> 在"物品名|"后面打上最大堆叠数量 比如 风的水晶碎片|999 或者 长老之证|3，然后回车即可。

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/1.png?raw=true)

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/2.png?raw=true)

* 如何自动堆叠“未开光深蓝/开光深蓝”这种同名但id不一样的两种物品？

在自动堆叠输入框填入#15630|3 回车，#18526|3 回车即可。
（15630是未开光深蓝的id，18526是开光深蓝的id，未鉴定即物品名是“药？”的情况下不会被自动堆叠）

## 如何删除现有的自动堆叠设置？

选中那一条设置，按下DELETE键即可。

## 如何设置自动丢弃？

右键物品->添加到自动丢弃即可。或者手动在自动丢弃的输入框里输入物品名或者 #加上物品id 如 #15630 之后回车 即可。

## 如何删除现有的自动丢弃设置？

选中那一条设置，按下DELETE键即可。

## 如何在灵堂刷声望？

加载 通用挂机脚本.js->灵堂门口->子插件添加回补提醒->ok->回廊护士回补->固定组队->回补血量随意写->5蓝回补

不带宠（记得把装备全下了或者带800回力，否则很快身上装备就烂光了），如果是气绝可以把15改成5：

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/12.png?raw=true)

带宠（推荐7级以上的猪人，230的血量足够支撑你烧1500的蓝而不被小石像怪打死，太高级的可能会因为调教等级问题忠诚不够出现nono），如果是气绝可以把15改成5：

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/13.png?raw=true)

## 如何刷咬花

加载 咬花.js 勾上 自动重启脚本，并如下设置

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/14.png?raw=true)

一般职业：

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/15.png?raw=true)

圣骑暗骑（不想逃跑损失声望上限）：

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/16.png?raw=true)

## 封印如何刷精灵盟约？

自动战斗界面添加使用物品：@40

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/25.png?raw=true)

加载 通用挂机脚本.js->自己选择合适的练级地点(推荐营地)->子插件添加[回补提醒]->子插件添加[买封印卡]->ok->回廊护士回补->固定组队->设置一个合适的回补血量蓝量

![](https://github.com/hzqst/CGAssistantJS/blob/master/img/26.png?raw=true)

## 任务脚本如何使用？为什么我组队启动脚本之后就登出了？

主目录下提供的几乎所有任务脚本都支持组队跑/单跑。组队跑需要自己先组好队，然后**队员先启动脚本，队长最后启动脚本**。如果是转职保证书脚本则必须在所有人启动脚本之后再输入数字启动指令。

## 高速行走为什么会掉线？

高速行走期间不可丢弃物品，不可使用物品，不可更换装备，否则有较高几率掉线。（CGA自身的自动丢弃只有在站着不动时才会工作）

如果服务器触发了“不遇敌BUG”（即全服所有玩家自带深蓝九号效果）或者队伍里有人吃了深蓝九号（包括自己），则不能超过300%移速，否则被服务器回滚坐标时必掉线。

## 为什么自动战斗逃跑会让游戏闪退？

自动战斗+逃跑必须开启高速战斗，否则有极高概率会闪退。

## 账号选项卡提示“登录被服务器拒绝 {result:-3}”

填写的通行证密码不能为空

## 账号选项卡提示“登录被服务器拒绝 {result:-31}”

填写的通行证账号不存在

## 账号选项卡提示“登录被服务器拒绝 {result:-32}”

填写的通行证密码有错误导致登录失败

## 账号选项卡提示“解析登录器返回结果失败”

1.尝试重新下载CGAssistant

2.如果(1)不行，尝试卸载易玩通，清理易玩通的注册表，进入易玩通安装目录（一般是“C:\Program Files (x86)\易玩通\“易玩通”娱乐平台”）清理所有残留文件，重新启动电脑，再重新安装易玩通。

## 账号选项卡提示“正在请求子账号列表”一直卡着

考虑易玩通本身服务器问题，你可以试试用易玩通手动登录看会不会也卡着。

## 账号选项卡提示“更新检查失败！”

一般是因为易玩通的更新服务器炸了。如果你之前成功使用过CGA自动登录功能的话，可以尝试把“禁用登录器更新”勾上

## 为什么我的通用挂机脚本在XX练级不会回补？

1.你没有添加回补提醒插件

2.队友虽然有添加回补提醒插件，但是队长没有添加监听回补插件

3.你没有从城里启动脚本，而是直接在练级地/野外直接启动了。这种情况下虽然脚本能正常出去遇敌，但回补功能可能不能正常工作。