##卸载node.js
### 用自带的包管理先删除一次
windows 可以下载nodejs安装包   如果已经安装  会有提示删除 修复等选项  
### 手动删除残留

进入 /usr/local/lib 删除所有 node 和 node_modules文件夹

进入 /usr/local/include 删除所有 node 和  node_modules 文件夹

检查 ~ 文件夹里面的"local"   "lib"  "include"  文件夹，然后删除里面的所有  "node" 和  "node_modules" 文件夹

可以使用以下命令查找

<code>find ~/ -name node </code>  
    
<code>find ~/ -name node_modules </code>

###  记得删除之前的环境变量   重新安装的时候会再次自动添加