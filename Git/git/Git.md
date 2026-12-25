# 1.查看版本
- git --version

# 2.全局配置，只需要设置一次
- git config --global user.name "name"
- git config --global user.email "email"

# 3.初始化git仓库
### 生成隐藏`.git`项目，所有版本管理数据都在该项目中
- git init

# 4.查看git仓库状态
- git status

# 5.添加文件到git暂存区
- git add 文件名
- git add .

# 6.提交暂存区文件到git仓库
- git commit -m "修改说明"

# 7.填写需要git忽略的文件
- 创建`.gitignore`文件，在该文件中填写需要忽略的文件/文件夹路径，一行一条

# 8.查看提交历史
- git log (详细)
- git log --oneline (精简)



