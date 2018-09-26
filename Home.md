# 中文 MineWatch wiki
欢迎来到这个由官方维护的 MineWatch 中文 wiki。在这里你将可以获取到从源代码角度得出的关于 MineWatch 角色、地图、游戏机制的权威数据与一些技巧。

# MineWatch 简介
MineWatch 是由 Command Block Logic 小组制作的一个适用于 Minecraft: Java 版 的多人游戏地图。该地图为使用一个过气游戏（Minecraft）向另一个过气游戏（Overwatch）的致敬之作。

# 致谢名单（字母序）
- 服务器：空白  
- 地  图：HerobrineXia 铃子 Mars_Cloud SPGoding  
- 数据包：SPGoding  
- 资源包：  
    - 贴图：Mars_Cloud _Minecraft_ 折君  
    - 模型：SPGoding 折君  
    - 音效：_Minecraft Overwatch_  
- 发  电：[赞助者名单](http://spgoding.com/lovers/)  
- 平  台：[MCBBS](http://www.mcbbs.net) [爱发电](https://afdian.com) [GitHub](https://github.com)

# 游戏机制
部分游戏地图采用抢点机制。地图为中心对称，中心为**目标点**。比赛开始前 30 秒目标点为封锁阶段，在封锁阶段不能占点。目标点解锁以后，双方队伍可以在目标点中站立进行占点操作。当目标点中只剩下一个队伍的人员时，开始记录占领进度，目标点内人数越多，占领时间越短，下表是具体的数据：

| 人数 | 占领时间（秒） |
| - | - |
| 1 | 10 |
| 2 | 8 |
| 3.. | 6 |

当占领途中目标点内没有该队伍队员时，占领进度会随时间减少；当占领途中有敌方角色进入目标点时，占领进度暂停，待只剩下一个队伍的角色以后重新计算占领进度。

当占领进度增满以后，目标点会自动随时间增加该队伍的百分比（每 1.5 秒增加 1%）。

写得真乱，以后再说。

# 角色
在游戏进行过程中，玩家可以在任意时间在重生点更换自己使用的角色。下面将详细介绍每一个角色。

**请为每一个角色建立新 Page。**

## 元素使：pca
![元素使：pca 技能打断表](https://i.loli.net/2018/09/09/5b94ad73b6f90.png)

## 末影人
![末影人 技能打断表](https://i.loli.net/2018/09/09/5b94ae27a20f4.png)