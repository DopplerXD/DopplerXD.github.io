# Lecture 9：网络安全

## 学习目标

理解传输层与网络层安全、移动网络与无线局域网认证，以及拒绝服务攻击的基本原理。

## 1. TLS

传输层安全协议（Transport Layer Security，TLS）在应用与传输协议之间保护通信。握手协商算法和密钥，并通过证书等机制认证服务器；双方随后用会话密钥保护数据的机密性和完整性。客户端必须验证证书链和目标域名。

前向保密（forward secrecy）使用临时密钥协商，使长期私钥以后泄露时，过去记录的会话通常仍受到保护。课件中的握手是简化模型；不同 TLS 版本的实际消息顺序不同。实现错误即使发生在正确的密码算法旁，也可能破坏认证。

## 2. IPsec 与密钥协商

互联网协议安全（Internet Protocol Security，IPsec）在网络层保护 IP 通信。互联网密钥交换（Internet Key Exchange，IKE）协商安全关联、认证对端并建立密钥。课件所示的两阶段和主模式、野蛮模式属于 IKEv1 的讲解；分析时应区分所使用的版本。

认证头（Authentication Header，AH）提供认证和完整性保护，不加密数据，并保护部分不可变 IP 头字段。封装安全载荷（Encapsulating Security Payload，ESP）可提供机密性和认证，具体取决于配置，通常不保护外层 IP 头。

传输模式（transport mode）保护原 IP 包的载荷，适用于主机间通信；隧道模式（tunnel mode）封装整个原 IP 包并添加新的外层 IP 头，常用于网关间或远程访问虚拟专用网络（Virtual Private Network，VPN）。

## 3. 移动网络

全球移动通信系统（Global System for Mobile Communications，GSM）使用用户身份模块（Subscriber Identity Module，SIM）中的长期密钥和挑战-响应认证用户。认证中心根据随机挑战和密钥计算预期响应与会话密钥；长期密钥不需发送给基站。

GSM 的历史弱点包括对网络的单向认证、部分算法弱点及空中接口保护范围有限，伪基站可利用这些缺陷。临时身份标识可以减少永久身份暴露，但不等于完整匿名。

第三代合作伙伴计划（3rd Generation Partnership Project，3GPP）的认证与密钥协商（Authentication and Key Agreement，AKA）引入网络与用户双向认证、新鲜性检查，以及分别用于加密和完整性保护的密钥。

## 4. 无线局域网

有线等效保密（Wired Equivalent Privacy，WEP）使用 RC4 和短初始化向量，配合不具密码认证能力的 CRC 校验；密钥流及协议设计弱点使其不再适合保护无线网络。

Wi-Fi 保护访问（Wi-Fi Protected Access，WPA）及 WPA2 改进密钥管理和加密；WPA 的临时密钥完整性协议（Temporal Key Integrity Protocol，TKIP）仍基于 RC4，WPA2 常使用基于 AES 的 CCMP。密钥重装攻击（Key Reinstallation Attack，KRACK）利用握手重传处理缺陷造成密钥重装和 nonce 重置，可能导致密钥流复用；应更新受影响设备。

## 5. 拒绝服务与僵尸网络

拒绝服务（Denial of Service，DoS）使合法用户无法使用资源；分布式拒绝服务（Distributed Denial of Service，DDoS）由多个来源协同发起。攻击可耗尽带宽、连接状态、处理能力、存储或电力，也可干扰无线信号。

放大（amplification）使攻击者的小请求引发受害者更大的资源消耗。Smurf 攻击利用伪造源地址和广播请求，使多个主机向受害者回复。TCP SYN 洪泛则针对连接建立时的状态资源。

僵尸网络（botnet）由受控设备及命令与控制（Command and Control，C&C）设施组成，可被用于 DDoS、垃圾邮件等活动。课件中的 Mirai 案例说明，物联网设备中的默认或硬编码密码可以造成大规模感染。

## 复习重点

比较 TLS 与 IPsec 的保护层次；区分 AH、ESP 和两种封装模式；理解 GSM 与 AKA 的认证差异；解释 WEP、KRACK 和 DDoS 的关键弱点。
