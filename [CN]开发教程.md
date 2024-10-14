# 自定义角色
## ...待制作

# 自定义技能
## ...待制作

# 框架玩家
## 如何正确使用部分属性
> Q:为什么要正确使用方法
A:如果你不使用的话可能会绕过自定义算法
## 增加经验
```cs
fPlayer.AddExp(100, "你玩原神受到的奖励")
```
### 栗子
>这是一个 ``玩家死亡后`` 的EX事件
```cs
public void OnDying(DyingEventArgs args)
{
    args.Attacker?.ToFPlayer().AddExp((ulong)(args.Player.MaxHealth * 0.1f), $"你已成功击杀玩家({args.Player.Nickname})");
}
```
# 自定义玩家
> **<font color=red>自定义玩家数据一定要自己写一套保存功能</font>**
## 实现自定义玩家
```cs
public sealed class TestPlayer : CustomPlayer
```
## ...待制作
## 小提示
``FramePlayer`` 和 ``CustomPlayer`` 属性近乎一样单纯是方便调用
### 添加经验

# 提示(UI)功能

# 自定义算法
## 方法一 适合不需要创建自定义玩家类
### 实现自定义算法
```cs
public sealed class TestAlgorithm : ICustomAlgorithm
```
### 为你的插件设置为主要自定义算法
>这是一个 ``通过中心服务器验证后`` 的EX事件
```cs
private static void OnStaticVerified(VerifiedEventArgs args)
{
    fPlayer.CustomAlgorithm = new TestAlgorithm();
}
```
## 方法二 适合需要创建自定义玩家类
### 实现自定义算法
```cs
public sealed class TestPlayer : CustomPlayer, ICustomAlgorithm
```
### 为你的插件设置为主要自定义算法
```cs
public TestPlayer(FramePlayer player) : base(player)
{
    ...
    player.CustomAlgorithm = this;
}
```