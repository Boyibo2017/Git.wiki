# Welcome to the Git wiki!
**Git 版本控制系统**

	由linux创始人莱纳斯创作 -- 两周 C语言编写
	功能：备份（记录多版本文件的功能）
		 记录操作时间线（查看历史操作，进行版本回滚、前进功能）
		 多端共享代码（代替云盘的功能）
		 自动合并多端代码（解决多人开发冲突的问题）

	分布式：git去中心化 githu的fork功能

	git init 在本地仓库初始化

	   工作区	    缓存区     本地仓库
	workspace   Stage    LocalRepo

	本地仓库中存放多个版本，能够进行回滚

	git操作

	Linux命令下，在相应的文件夹下，打开bash页面，进行git操作
	git init 初始化git仓库
	git add 文件名：将文件推送到缓存区
	git commit -m “Once” 文 件名：

	git status:查看当前状态
	git diff:对最近版本相对比有什么区别
	git log:记录了 版本详情

	git reset --hard ^  : 进行对上一个版本的回滚
	git reset --hard ^^ : 进行对上两个版本的回滚，以此类推
	git reset --hard 版本ID : 对向前的版本进行回滚，ID前6位即可

	git reflog : 查看每次操作仓库内的信息（commit），
				 当关闭控制台后，仍然能够通过命令来查找版本Id

	缓存区与仓库的区别操作：
	git diff : 比较工作区和缓存区的区别
	git diff --cached:比较缓存区和仓库区之间的区别
	git diff HEAD: 比较工作区和仓库之间的区别

	git checkout --<file>: 
	git checkout : 仓库区覆盖到缓存区

	创建分支：
	git branch : 检查当前分支以及显示当前所有分支
	git branch dev : 开发出一个新的分支
	git checkout dev: 创建一个名叫dev的分支，在分支上进行开发
	git branch -d dev : 删除名叫dev分支
	git merge dev : 将dev分支合并到master主干中

	git stash：保存工作现场；git pop：恢复工作现场；
	
	github 远程仓库 Remote (必须到本地的目录下git clone) 
	git push 从本地仓库推送到github上
	git pull 从github上拉取文件到本地仓库
	git clone 将远程的github上的文件克隆到本地当前文件夹
	
	个人开发：直接clone，推送到dev分支上去
	多人开发：master分支必须经过上级审批，会驳回。

	可通过hexo框架开发博客
