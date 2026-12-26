# 前置概念
无线局域网802.11 有 **Addr1、Addr2、Addr3（最多4个Addr4）**，含义**完全由帧控制字段里的 `To DS`、`From DS` 两个比特决定**
>  **Addr1 = RA（接收地址，这一跳空中无线电信号的接收方）** ，即发给谁
>  **Addr2 = TA（发送地址，这一跳空中无线电信号的发送方）** ，即谁发的
> Addr3 放剩下的：最终源SA / 最终目的DA / BSSID（AP的MAC）
>
> DS = Distribution System（分布式系统，AP背后的有线以太网）

> 对比以太网：以太网只有SA、DA；WiFi因为要经过AP中转，区分【空中这一跳的收发】和【最终目的、报文真正的原始源】，所以多出地址字段。

## 四种场景
| To DS | From DS | 场景 | Addr1（RA） | Addr2（TA） | Addr3 | 说明 |
|---|---|---|---|---|---|---|
| 0 | 0 | Ad-Hoc自组网（IBSS，无AP） | DA（最终目的） | SA（原始源） | BSSID | 同一自组网内终端直传，不经过DS |
| 1 | 0 | 终端 → AP（流量去往有线DS） | BSSID（AP） | SA（发送终端） | DA（最终目的） | 最常考：手机发数据给外网服务器，AP是空中接收方，Addr3是服务器MAC |
| 0 | 1 | AP → 终端（流量从有线DS回来） | DA（接收终端） | BSSID（AP） | SA（原始源） | 服务器回包，AP在空中发，Addr3是服务器MAC |
| 1 | 1 | AP→AP无线桥接（WDS） | RA（对端AP） | TA（本端AP） | DA（最终目的） | **启用Addr4放SA**，4地址模式，一般选择题不考 |

---
## 逐个拆解三个地址（最常考：Infrastructure基础架构，有AP的WiFi）
### 场景1：STA → AP（ToDS=1，FromDS=0，手机发给外网）
- **Addr1：RA = BSSID（AP的MAC）**
  无线电信号在空中发给AP，AP是当前这一跳的接收者
- **Addr2：TA = SA（手机MAC，原始源地址）**
  无线电是手机发出来的，手机是发送方，也是报文原始来源
- **Addr3：DA（最终目的MAC，比如网关/服务器）**
  AP收到这个帧之后，拆掉802.11头，封装成以太网帧转发到有线网络，DA就是以太网帧里的目的MAC

### 场景2：AP → STA（ToDS=0，FromDS=1，外网服务器回包给手机）
- **Addr1：RA = DA（手机MAC，最终目的）**
  无线电信号在空中发给手机
- **Addr2：TA = BSSID（AP的MAC）**
  无线电是AP发出来的
- **Addr3：SA（原始源MAC，服务器/网关MAC）**
  AP从有线收到以太网帧，封装成802.11帧发给手机，Addr3保存原始发送方

### 场景3：Ad-Hoc（ToDS=0，FromDS=0，无AP，终端之间直连）
- **Addr1：RA = DA（接收终端MAC）**
- **Addr2：TA = SA（发送终端MAC）**
- **Addr3：BSSID（这个自组网的标识，随机生成）**
  用来校验两个终端是否在同一个IBSS里

---
## 高频坑点总结
1. ❌ 不要直接把Addr1当成DA、Addr2当成SA！**这是和以太网最大的区别**，WiFi的Addr1/Addr2是【空中链路这一跳】的收发，不是端到端源目；
2. BSSID本质就是AP的无线接口MAC；
3. 只有 `ToDS=1 && FromDS=1` 无线桥接场景才会用到第4个地址Addr4，普通家用WiFi（infrastructure）只用3个地址；
4. 控制帧（ACK/RTS/CTS）、大部分管理帧，只用到1或2个地址，不会有3个地址；**只有数据帧才考3地址**。

## 举个通俗例子
手机（STA：MAC S）→ AP（BSSID：A）→ 有线服务器（MAC D）
- 手机发帧给AP：`ToDS=1 FromDS=0`
  Addr1=A，Addr2=S，Addr3=D
- 服务器回包，AP转发给手机：`ToDS=0 FromDS=1`
  Addr1=S，Addr2=A，Addr3=D
