Google Colaboratory提供了免费的Tesla K80 GPU来为我们训练神经网络，当然也可以运行AlphaZero，教程见下文。

1. 登录colaboratory

打开网址：https://colab.research.google.com 。登录google账号才能使用（自行注册）。
点击：文件->新建python3记事本

![create](http://alphazero.52coding.com.cn/create.png)

2. 点击：修改->笔记本设置，选择硬件加速器-GPU.

![change](http://alphazero.52coding.com.cn/change.png)

选择硬件加速器-GPU

![gpu](http://alphazero.52coding.com.cn/setgpu.png)

3. 运行

接下来就是四行代码的事情了, 复制粘贴下面代码：
```
!pip install keras==2.0.9
!rm -r ChineseChess-AlphaZero/
!git clone -b distributed https://github.com/NeymarL/ChineseChess-AlphaZero.git
!python ChineseChess-AlphaZero/colaboratory/run.py
```
![code](http://alphazero.52coding.com.cn/code.png)
![result](http://alphazero.52coding.com.cn/result.png)

注意事项:

1. 不能关闭网页，关闭网页等于关闭colaboratory。
2. google clolaboratory最长连接时间是十二个小时，如果你保持网页超过十二小时,你需要重新点击一下运行，让它再工作。
3. 理论可以注册多个Google账号，打开几个不同窗口的浏览器页面，登录不同的账号，同时使用colaboratory。
4. 如果出现下图错误，先把原来代码删掉，执行 `!rm -r ChineseChess-AlphaZero/`，再把上面两行代码粘进去执行。
![bug](http://alphazero.52coding.com.cn/bug.png)

感谢 轉身=☞处 提供教程

## 评测
评测运行的代码为：
```
!pip install tqdm
!rm -r ChineseChess-AlphaZero/
!git clone -b distributed https://github.com/NeymarL/ChineseChess-AlphaZero.git
!python ChineseChess-AlphaZero/colaboratory/eval.py
```

## 自定义跑谱用户名

用户名可以直接加在命令第四行 `run.py` 的后面（中间用空格分隔），如用户名叫 `root`，则执行的命令为：

```
!pip install tqdm
!rm -r ChineseChess-AlphaZero/
!git clone -b distributed https://github.com/NeymarL/ChineseChess-AlphaZero.git
!python ChineseChess-AlphaZero/colaboratory/run.py root
```
