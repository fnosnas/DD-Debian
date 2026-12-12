#  一键重装命令

执行以下命令更新软件包缓存并安装依赖工具：
```
apt-get update && apt-get install -y curl wget ca-certificates xz-utils
```
下载一键重装脚本:
```
curl -sS -O https://raw.githubusercontent.com/fnosnas/DD-Debian/main/reinstall.sh || wget -qO reinstall.sh https://raw.githubusercontent.com/fnosnas/DD-Debian/main/reinstall.sh
```
一键执行 DD 重装指令:
```
bash reinstall.sh debian 12 --username root --password '你的密码'
```
重启系统重装:
```
reboot
```

# (本仓复刻而来)去支持一下原作者 https://github.com/bin456789/reinstall  
