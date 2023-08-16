这个板块主要介绍git上传代码，如果还未下载和配置git，**请参考**[论坛](https://blog.csdn.net/CSDNqinzhike/article/details/128923977)   
>本篇指南参考[教程](https://blog.csdn.net/m0_48319758/article/details/122832675)


一. 分支   
&emsp;  1. `$ git checkout -b [分支名]`  
&emsp;  2. `$ git branch`   
> 打印当前所有分支名  
&emsp;  3. `$ git add .`
> 将当前文件夹所有文件提交
&emsp;  4. `$ git commit -m "自己的注释"`
 
二. 提交pull requests  

&emsp;  5. 首先，决定谁来负责处理合并（merge）代码这一部分。越少的人独立处理合并代码的部分，那么对于一个4人团队来说拥有一个公认的Reviewer或者说Merge Master就更好。（**本项目设置了自动合并，各位自行提交即可**）  

  
&emsp;  6. `$ git push --set-upstream origin [分支名]`  
> 接下来，每一个都使用git push命令push他们各自的分支。origin代表远程仓库     

&emsp;  7. 接下来，进入到github项目仓库界面。你应该会在一个黄框里面看到你刚刚push上的分支，还伴随有一个按钮**Compare & pull request**。（若没有请忽略"二"的后续相关操作，只要确定，branch列表中存在你的分支，在Pull requests页面存在拉取请求即可）    

&emsp;  8.  点击**Compare & pull request**，这会将你带到**Open a pull request**页面。从这里开始，你可以写一些简短的说明介绍你刚刚改变了什么。接下来你可以点击**Reviewers**选择你们团队中的成员决定谁会成为**Mere Master**（本项目提交申请给库的owner）。当你做完这一切之后，点击**Create pull request**。 

三. 合并pull requests    
&emsp;  9. 记住如果你是一名**collaborator**，你可以合并你本人的**pull requests**。但是，如果你在团队里面工作，你们选择一个人来负责合并而其他人提交Pull Requests以及指定Master Merger来确保你们同一时间只在处理一个分支上的冲突。

所以，假定你是那一个负责处理所有合并并且某一个人在一次**pull request**将你指定为了**Reviewer**，当你登录上GitHub时你会看到你收到了一项通知告知你某人将你指定为了**reviewer**。你会看到一个黄条提示你的某一个队友**requested your review on this pull request**。

当你点击Submit review按钮后，你的评论将会在该pull request线中出现。
点击**Add your review**按钮。

&emsp;  10. 当你对该pull request满意后，去到该页面的底部点击Merge pull request。


四. 清除分支
