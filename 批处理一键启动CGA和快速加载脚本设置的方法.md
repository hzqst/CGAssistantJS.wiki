# 快速启动CGA

* 在CGA根目录下创建一个.bat批处理文件，用记事本打开，填入以下内容：

start CGAssistant.exe -gametype=[道具服填4，其他服不支持] -loginuser=[通行证账号] -loginpwd=[通行证密码] -gid=[子账号] -server=[服务器线路填1~10] -character=[左侧角色或者右侧角色分别填1或2] -autologin -loadscript="[指向加载脚本的绝对路径]" -scriptautorestart -injuryprotect -soulprotect -loadsettings="[指向角色配置信息json文件的绝对路径]"

保存以后，双击该批处理文件，即可快速启动CGA并加载脚本和设置。

如果一次开多个账号会连不上服务器可以尝试在每两行start之间增加timeout 30，表示启动两个CAG之间间隔30秒。

* 参数说明：

-gametype 区服

-loginuser 通行证账号

-loginpwd 通行证密码

-gid 子账号

-server 服务器线路

-character 1代表左边角色 2代表右边角色

-autologin 自动登录打勾

-loadscript 加载的脚本路径

-scriptautorestart 脚本自动重启打勾

-injuryprotect 受伤停止脚本打勾

-soulprotect 掉魂停止脚本打勾

-loadsettings 加载的个人配置路径

* 范例

start CGAssistant.exe -gametype=4 -loginuser=***** -loginpwd=***** -gid=hzqst001 -server=8 -character=1 -autologin -loadscript="I:\CGAssistant\build\通用挂机脚本.js" -scriptautorestart -loadsettings="I:\CGAssistant\build\法师黑龙挂机.json"

timeout 10

start CGAssistant.exe -gametype=4 -loginuser=***** -loginpwd=***** -gid=hzqst002 -server=8 -character=1 -autologin -loadscript="I:\CGAssistant\build\通用挂机脚本.js" -scriptautorestart -loadsettings="I:\CGAssistant\build\法师黑龙挂机.json"

# 快速关闭所有CGA和魔力进程

* 创建一个.bat批处理文件，用记事本打开，填入以下内容：

taskkill /f /im:CGAssistant.exe

taskkill /f /im:node.exe

taskkill /f /im:cg_item_6000.exe

保存以后，双击该批处理文件，即可快速关闭所有CGA和魔力进程。

# 账号选项卡提示“登录被服务器拒绝 {result:-3}”

填写的密码不能为空

# 账号选项卡提示“登录被服务器拒绝 {result:-32}”

填写的账号密码有错误导致登录失败