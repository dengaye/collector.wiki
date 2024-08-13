> 一些日常开发中常用的插件或者方法

# 搜索 node_modules 

有两种方式：
### 1. 在配置文件` setting.json `

默认情况下，vscode 会把 node_modules 文件夹从搜索中移除，我们需要的就是把这个移除

打开 setting.json 文件，搜索 search.exclude，把里面的 **/node_modules 移除

项目中有 setting.json 文件的，也可以在配置文件中添加：

```

 "search.exclude": {
    "**/node_modules": false
 }

```


### 2. 使用插件

这里使用的 `node_modules`
使用方法：
- 快捷键 shift + ctrl + p，输入 search node_modules，回车后，可以继续输入想要找的 package

# todo highlight —— 对 TODO 进行高亮

# Error Lens —— 行内显示报错信息，不需要手动在波浪线上 hover 也能看到

# Stats Bar —— 展示 CUP 


