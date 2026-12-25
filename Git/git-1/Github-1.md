# ssh
>生成ssh密钥对
```
1.ssh-keygen -t ed25519 -C "邮箱",创建ssh密钥对。
2.复制公钥内容(.pub结尾)，放入github的ssh keys中。
3.ssh -T git@github.com，查看是否成功连接。
```

# github仓库
>创建github仓库
```
1.点击头像，选择"New repositories"。
2.点击new，输入仓库名称，选择是否公开，点击"Create repository"。
```
>上传代码到github仓库
```
1.仓库下方三条分别复制粘贴到目标终端下方。
1.1：寻找仓库地址
1.2：主分支master-main
1.3：优化推送（git push）
```
>最后一步
- git push

# 下载（拉取代码）
>从github仓库拉取代码
```
1.在目标终端执行git clone 仓库地址，即可拉取代码。
```

