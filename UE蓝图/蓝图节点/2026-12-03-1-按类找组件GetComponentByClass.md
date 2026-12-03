---
date: 2026-12-03
type: 蓝图节点
tags: [UE, 蓝图]
---

# 按类找组件（Get Component by Class）

在 Actor 身上按类型翻出一个组件，翻到第一个就返回。

## 干什么用的

Actor 上挂了一堆组件，但手里只有 Actor 引用的时候，用它把具体那个组件捞出来——比如拿到 `UStaticMeshComponent` 改材质，或者拿到自己写的 `UHealthComponent` 调接口。比 `Get Component by Tag` 更稳，比 Cast 到具体蓝图更松耦合。

## 输入 / 输出

| 引脚 | 类型 | 说明 |
|---|---|---|
| Target | Actor | 在谁身上找，默认是 Self |
| Component Class | Class（Actor Component 子类） | 要找的组件类型，可以是原生类也可以是自己写的组件类 |
| Return Value | Actor Component | 找到的第一个匹配项；没有就返回 None |

## 典型场景

- 玩家 Actor 上找 `Character Movement Component`，临时改速度、改重力
- 找一个自定义的 `UInventoryComponent`，调它的加物品函数
- 敌人死亡时找 `UStaticMeshComponent` 播溶解材质
- 触发器蓝图里找发出重叠的 Actor 有没有某个组件

## 坑

- **只返回第一个**。同一个类挂了两个组件，拿到哪个看注册顺序，别指望它。
- **必须判空**。组件没加、或者类填错了，返回 None，直接调函数就是访问空指针，游戏当场死。
- **别在 Tick 里反复调**。它内部是遍历组件列表逐个 IsA 判断，每帧调一次纯属白烧性能。BeginPlay 里取一次存到变量，后面直接用。
- **蓝图里挂的组件和运行时 Add Component 的不是一回事**。Construction Script 阶段动态加的组件，这个节点不一定拿得到，时序要对。
- 拿到的是父类引用，调用自定义函数前还要 Cast，别以为能直接点出子类的方法。

## 小抄

```text
BeginPlay → Get Component by Class (Component Class = HealthComponent)
          → Is Valid → Cast to HealthComponent → 存到变量 MyHealth
```
