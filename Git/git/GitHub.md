# 1.生成密钥
```
1.ssh-keygen -t ed25519 -C "邮箱",创建ssh密钥对。
2.复制公钥内容(.pub结尾)，放入github的ssh keys中。
3.ssh -T git@github.com，查看是否成功连接。ssh -T -p 443 git@ssh.github.com

```

# 2.github仓库创建
```
1.点击头像，选择"Repositories"。
2.点击new，输入仓库名称，选择是否公开，点击"Create repository"。

```

# 3.上传代码github
```
1.仓库下方三条分别复制粘贴到目标终端下方。
1.1：寻找仓库地址
1.2：主分支master-main
1.3：优化推送（git push）

```

# 4.最后一步
- git push

# 5.下载（拉取）代码
- git clone 仓库地址