# 自定义算法
## 方法一 适合不需要创建自定义玩家类
### 实现自定义算法
```cs
public sealed class TestAlgorithm : ICustomAlgorithm
```
### 为你的插件设置为主要自定义算法
这是一个EX事件，需要自行注册事件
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