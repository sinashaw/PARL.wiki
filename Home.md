#强化学习7日打卡营踩坑
   
百度的强化学习7日打卡营从预备知识到强化学习知识内容非常完备  
https://aistudio.baidu.com/aistudio/education/group/info/1335  

# 友情提示：  
使用GPU环境的话，第四节作业用的paddlepaddle-gpu版本需要用1.6.3.post107,否则不兼容  
另外安装各种包时建议直接使用百度自己的源，不需要从清华和中科大拉，例如  
!pip install paddlepaddle-gpu==1.6.3.post107 -i https://mirror.baidu.com/pypi/simple  
而第五节作业需要用1.6.3.post97  
第五节作业log回顾  
## 收敛速度很快
Steps 992,Test reward: -5355.125124822194  
Steps 10491,Test reward: -2989.0387718117213  
Steps 20044,Test reward: -921.6592342042431  


## 结果超过8000  
Steps 620799,Test reward: 0581,275253807133  
Steps 630191,Test reward: 1917.9482199746649  
Steps 640014,Test reward: 3661.9988727419245  
Steps 650830,Test reward: 6877.894606440921  
Steps 660116,Test reward: 7614.891998143404  
Steps 670056,Test reward: 7652.844726219383  
Steps 680954,Test reward: 8519.002142339617  
   
算法没有问题的情况下，剩下的就是调参之路  
# 算力卡赠送  
cc3258cf113c4133a01f17c7ac206a26  
ce09345a2a1c41438e4a63f2f9e63845  
347bf62957984defafc5ccc6a4553aed  