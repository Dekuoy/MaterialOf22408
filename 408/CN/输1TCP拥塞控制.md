# TCP拥塞控制

### 1. 四个核心状态
 慢启动、拥塞避免、快速重传、快速恢复

### 2. 超时丢包的处理算法（按顺序执行）
1. 慢开始门限 $\boldsymbol{\text{ssthresh} = \text{cwnd}/2}$
2. $\boldsymbol{\text{cwnd}=1\times\text{MSS}}$，重新开始慢启动

### 3. 慢启动阶段（$\boldsymbol{\text{cwnd}<\text{ssthresh}}$）
拥塞窗口小于慢开始门限时
每经过一个RTT，拥塞窗口**指数翻倍**。

### 4. 拥塞避免阶段（$\boldsymbol{\text{cwnd}\ge\text{ssthresh}}$）
当拥塞窗口大于等于慢开始门限时，拥塞窗口的动态规则变为
每经过一个RTT，拥塞窗口**线性+1 MSS**。

### 5. 快速重传

发送方一连收到 **3 个重复的 ACK（冗余 ACK）**，代表报文段丢失，但网络还没完全拥塞，**不等超时计时器到期，发送方会立刻重传丢失报文**，这个机制叫快速重传。
> 3 个冗余 ACK 属于相对轻微的丢包信号，≠超时。

### 6. 快速恢复
收到 3 个重复 ACK 之后，即发生快速重传之后，进入快速恢复阶段，处理算法：

1. 慢开始门限 $\boldsymbol{\text{ssthresh} = \text{cwnd}/2}$
2. $\boldsymbol{\text{cwnd}=ssthresh}$，直接进入拥塞避免阶段
3. 注意此阶段和超时时的处理区别在于，**直接进入拥塞避免阶段，不需要回到 1×MSS 重新慢启动**

### 7. 名词解释
- cwnd（cogestion window）：拥塞窗口
- MSS（Maximum Segment Size）：最大报文段长度
- RTT（Round‑Trip Time）：往返时间，一轮发送‑收到全部确认的时间
- ssthresh（Slow‑Start Threshold）：慢开始门限
- ACK（Acknowledgement）：确认报文

---

# 题目
一个TCP连接总是以 1KB 的最大段长发送 TCP 段，发送方有足够多的数据要发送。当拥塞窗口为 16KB 时发生了超时，如果接下来的 4 个 RTT（往返时间）时间内的 TCP 段的传输都是成功的，那么当第 4 个 RTT 时间内发送的所有 TCP 段都得到肯定应答时，拥塞窗口大小是____。
A. 7KB B. 8KB C. 9KB D. 16KB

## 解答
### 1. 超时事件的处理规则
当**超时重传**发生：
1. 慢开始门限 `ssthresh = cwnd / 2`
2. 拥塞窗口 `cwnd = 1 MSS`，进入**慢开始阶段**

>本题：超时时 cwnd=16KB，MSS=1KB
>$$ssthresh = 16/2=\boldsymbol{8KB},\quad cwnd=1KB$$

### 2. 慢‑开始（慢启动）阶段
- 规则：**每经过1个RTT，cwnd翻倍**（收到全部确认后窗口×2）
- 直到 `cwnd ≥ ssthresh`，结束慢开始，转入**拥塞避免阶段**
- 拥塞避免阶段：**每经过1个RTT，cwnd += 1 MSS**（线性增长）

### 3. 4轮RTT逐轮推演（从超时后开始）
- 超时刚发生：`cwnd=1KB`
- 第1个RTT所有报文确认后：$cwnd=1\times2=\boldsymbol{2KB}$
- 第2个RTT所有报文确认后：$cwnd=2\times2=\boldsymbol{4KB}$
- 第3个RTT所有报文确认后：$cwnd=4\times2=\boldsymbol{8KB}$
>此时 `cwnd == ssthresh(8KB)`，切换到拥塞避免
- 第4个RTT所有报文确认后：$cwnd=8+1=\boldsymbol{9KB}$

✅答案：**C. 9KB**

## 二、易混易错点总结
1. 区分两种丢包的不同策略：
    - **超时**：ssthresh减半，cwnd重置为1 MSS，慢启动
    - **3个冗余ACK（快速重传）**：ssthresh减半，`cwnd=ssthresh`，直接进入拥塞避免，不走慢启动
2. 慢启动不是“缓慢增加1KB”，而是**指数增长**（RTT翻倍）
3. 增长切换点：`cwnd < ssthresh` →慢启动；`cwnd ≥ ssthresh`→拥塞避免（+1 MSS）
4. 计数起点：超时后的第一次发送算作第1个RTT
