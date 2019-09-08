# 快速启动CGA

* 在CGA根目录下创建一个.bat批处理文件，用记事本打开，填入以下内容：

start CGAssistant.exe -gametype=[道具服填4，其他服不支持] -loginuser=[通行证账号] -loginpwd=[通行证密码] -gid=[子账号] -server=[服务器线路填1~10] -character=[左侧角色或者右侧角色分别填1或2] -autologin -loadscript="[指向加载脚本的绝对路径]" -scriptautorestart -loadsettings="[指向角色配置信息json文件的绝对路径]"

保存以后，双击该批处理文件，即可快速启动CGA并加载脚本和设置。

* 范例

start CGAssistant.exe -gametype=4 -loginuser=***** -loginpwd=***** -gid=hzqst -server=8 -character=1 -autologin -loadscript="I:\CGAssistant\build\通用挂机脚本.js" -scriptautorestart -loadsettings="I:\CGAssistant\build\法师黑龙挂机.json"

# 快速关闭所有CGA和魔力进程

* 创建一个.bat批处理文件，用记事本打开，填入以下内容：

taskkill /f /im:CGAssistant.exe

taskkill /f /im:node.exe

taskkill /f /im:cg_item_6000.exe

保存以后，双击该批处理文件，即可快速关闭所有CGA和魔力进程。