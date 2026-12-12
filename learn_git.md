# 配置
    1. git config --global user.name "name"
    2. git config --global user.email "email"
    3. git config --global --list

# 上传
    1. git init 初始化仓库
    2. git add .(全部)/指定 上传缓冲区
    3. git commit -m "operation" 上传本地仓库
    4. git branch -M main 分支重命名
    5. git remote add origin https://github.com/user/repository.git
    6. git push -u origin main 

# 下载
    git clone https://github.com/user/repository.git

# 状态
    1. git status 变动
    2. git log --oneline 提交历史
    3. git diff 未add
    4. git diff --staged add未commit

# 分支
    1. git branch -M main 重命名
    2. git branch feature 创建
    3. git switch main 切换
    4. git switch -c main 创建并切换