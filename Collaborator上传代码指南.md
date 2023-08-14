**注：git的配置步骤见底！！！**    

1. 获取deposit   
`$ git clone [deposit的SSH地址]`        
 >将远端仓库克隆到本地    
  <img src="https://github.com/ShaneL67/Guide_for_Webots/blob/main/task2/%E6%8C%87%E5%8D%97/git%E6%8C%87%E5%8D%97/SSH.jpg">     

       
&nbsp;`$ cd [deposit的目录名称]`   

    
2.创建分支           
&nbsp;`$ git checkout -b [分支名]`    
 >分支名可任取，但最好与上传内容有关联

`$ git branch`
>查看分支列表    
    
3.提交Pull Request

`git push --set-upstream origin [分支名]`    
>origin 是远程仓库

接下来你可能会在github项目仓库界面看到一个黄框(没有看到就查看'Pull Request'界面是否有你的下拉申请)，点击'**Compare & pull request**'。(你也可以在文件目录的左上角'branch'中选择你刚刚push的分支，在右手边看到'Pull request'和'Compare'按钮)

4.合并pull request    
你若是一名collaborator，你可以合并你本人的pull request。但若在团队里工作，则需选择一个人来负责'**merge**' pull request到Master，(若需要指定reviewer，请指定deposit的owner，没有可以跳过这一步，然后告知owner进行合并)

5.清除pull request  
在本次branch的pull request的日志中有一个'**delete branch**'按钮，可以清除已经合并的分支

**如果还有疑惑之处！！！！！！**[参考论坛原文](https://blog.csdn.net/m0_48319758/article/details/122832675)     
**还有git的**[配置步骤](https://blog.csdn.net/Charles_Tian/article/details/80842439)