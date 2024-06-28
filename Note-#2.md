# 配置文件详解


## programmablehatches.cfg

### B:FixCircuit

see [Note #1](https://github.com/reobf/Programmable-Hatches-Mod/wiki/Note-%231)

###  B:"Hatch sleep mode"

实验性功能,默认开启,缓冲总成被认为不工作时进入休眠状态,以减轻服务器负载

###  B:"MECover on MEHatch"

允许自身占用ME频道的GT方块允许被贴上ME覆盖版,默认关闭

###  B:appendAddedBy

在tooltips最后加一句Added by ProgrammableHatches,默认开启

###  B:debug

允许你在waila看到一些额外的本mod的调试数据,默认关闭

###  B:skipRecipeAddition

开启后不添加任何配方以方便魔改等行为,默认关闭

###  I:MetaTEOffset

本mod使用的默认的GT机器损害值起始偏移地址,非必要不改动,改动后存档内的本机器可能会丢失

***

## proghatches.mixin.properties

这是用于禁用一些可选mixin的配置文件<br>
**当且仅当**这些选项为**true**时才会**禁用**特定Mixin<br>
如果缺失或者设为其他内容则不禁用<br>
其中一些选项没有出现是正常的,可能是旧版配置,删除这个文件重启游戏就能使其全部生成(如果从来没有手动改动过这个文件,删除此文件是安全的)
默认情况下,所有选项都是false(即:不禁用Mixin/使用Mixin)

###  noPatternEncodingMixin

禁用工具箱一键写入样板功能Mixin,仅客户端有效

###  noFixTossBug=false

禁用修复GT机器的悬浮小窗口拖到主窗口外点击物品槽会丢出物品的bug的Mixin,仅客户端有效

###  noRecipeFilterForDualHatch

禁用让总成继承多方块配方过滤器的Mixin,禁用后总成将无法正常使用输入过滤功能

###  noRemoveUnusedCacheInModularUIContainer

禁用修复一个修复ModularUI潜在的内存泄露问题的Mixin,可以禁用,此问题泄露的内存在关闭ModularUI的GUI后会被释放,一般不会导致太大的问题

###  noFixRecursiveCraft

禁用WIP功能:EU合成套件 相关的一个Mixin

###  noEUCraftingMixins

禁用WIP功能:EU合成套件 的一些Mixin

###  noAEItemSortMixins

禁用使得ME终端中编程电路板有序排列的Mixin,关闭后ME终端中编程电路板会随机排序,仅客户端有效

###  noMigrateProgrammingCircuitMixin

see [Note #1](https://github.com/reobf/Programmable-Hatches-Mod/wiki/Note-%231)
***
