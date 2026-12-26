## 指令周期的常用 RTL 写法
### RTL:Register Transfer Language（寄存器传送语言）

---

### 四大周期

注意数据流动的顺序是从箭头尾部到头部，有两种写法，第一种是  **从左到右** 第二种是 **从右到左** ，以下均为从左到右
> **取指周期**
PC → MAR
M[MAR] → MDR
MDR → IR
PC + 1 → PC

> **间指周期**
IR(addr) → MAR
M[MAR] → MDR
MDR → IR(addr)

> **执行周期** *举例：加法指令 ADD X*
IR(addr) → MAR
M[MAR] → MDR
AC + MDR → AC

> **中断周期**
PC → MAR
0 → PC
M[MAR] → MDR   （保存断点）

## RTL 节拍规则（考研核心）见 [note8RTL节拍规则](note8RTL节拍规则.md)
## 数据通路各部件概述 见 [note9数据通路各部件概述](note9数据通路各部件概述.md)


