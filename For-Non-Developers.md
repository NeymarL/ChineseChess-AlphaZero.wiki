请参阅下面的说明，在自己的计算机上运行自我博弈程序来帮助AI变得更强大。这个项目完全取决于向您一样的用户捐赠他们的CPU和GPU时间来改善！

对于非开发者们，我用工具`cx_Freeze`把Python脚本打包成了`.exe`文件，但只在极少数的电脑测试过，不知稳定性如何，如遇到BUG，还请在Issue中反馈。

## Self-Play（跑谱）

客户端下载链接
* [CPU版本 v1.3](http://download.52coding.com.cn/run_self_play-cpu-v1.3.zip)
* [GPU版本 v1.3](http://alphazero-1251776088.cossh.myqcloud.com/client/run_self_play-gpu-v1.3.zip) 注：暂只支持N卡

使用方法
1. 解压到任意目录（若解压中出现文件错误请重新下载）
2. 进入 `run_self_play` 文件夹
3. 找到 `run_self_play.exe`，双击执行
4. 根据提示输入用户名
5. 根据提示选择运行在哪块GPU上：只有一块输入0，运行在第二块输入1，第三块输入2。以此类推...若要同时在多个GPU上运行，只需多开几个`run_self_play.exe`，分别选择不同的GPU即可
6. 根据提示选择运行线程数


生成的对局数据在 `根目录\data\play_data`（自动上传）；程序的日志在`根目录\logs\main.log`

## 下棋

### 自制界面
下载链接
* [CPU版本](https://pan.baidu.com/s/1-8F0GZpqILxQx9t9P7PFiA)
* [GPU版本](https://pan.baidu.com/s/1g-BFftInU70CpQnwqgxntg)

使用方法
1. 解压到任意目录
2. 进入 `play_games` 文件夹
3. 找到 `play_games.exe`，双击执行
4. 根据提示输入蒙特卡洛搜索次数（用GPU跑推荐800；CPU推荐200～400）
5. 根据提示选择执红还是执黑：输入n执红（你先下）；输入y执黑（AI先下）

### UCI引擎

下载链接
* [CPU版本 v1.0](http://download.52coding.com.cn/engine-cpu-v1.0.zip)
* [GPU版本 v1.0](http://alphazero-1251776088.cossh.myqcloud.com/client/engine-gpu-v1.0.zip)

使用方法
1. 解压到任意目录
2. 引擎文件在 `engine-xpu-vx.x\uci.exe`

注：暂只支持每步定时或指定搜索深度（深度=搜索次数），如下图所示（测试软件：冰河4.0）：
![eg](http://download.52coding.com.cn/mode.PNG)

**加载权重方法**：把权重文件重新命名为 `model_best_weight.h5` 放入 `根目录\data\model` 文件夹下；若该目录下没有 `model_best_config.json` 文件，则还需从服务器下载该文件到此目录或从SelfPlay的`根目录\data\model`拷贝过来。

下棋的棋谱保存在 `根目录\data\play_record`里，文件以`.qp`结尾，用文本编辑器打开即可；程序的日志在`根目录\logs\play.log`.

## 实时进展

http://alphazero.52coding.com.cn/

## 使用 Google Colaboratory （谷歌云）跑谱

参见：https://github.com/NeymarL/ChineseChess-AlphaZero/wiki/%E4%BD%BF%E7%94%A8Google-Colaboratory%E8%BF%9B%E8%A1%8C%E8%AE%AD%E7%BB%83

## 疑难解答

**训练中的着法表示**

跑谱过程中，着法采用4位数字表示，如`0001`，每两位组成一个坐标（先横后纵），分别是移动起点坐标和移动终点坐标，即坐标系`00`的棋子挪到`01`的位置。

红方坐标系如下（图片加载不全的见http://alphazero.52coding.com.cn/red.png ）：
![red](http://alphazero.52coding.com.cn/red1.png)

黑方坐标系如下（图片加载不全的见http://alphazero.52coding.com.cn/black.png ）：
![black](http://alphazero.52coding.com.cn/black1.png)

举例，上述棋面中：
* 红方下`炮二平五`，对应的着法记录就是`7242`
* 黑方下`马2进3`，对应的着法记录就是`7062`

