# Harp NSDI 2026 视频讲稿中英对照

> 来源：USENIX 视频 `vpLa_uEHa3k` 的本地翻译任务输出（job `94bfea9c29ff`）。本文是整理版讲稿：保留时间戳和中英对照，去除明显口头填充，并对 ASR 错听的术语、系统名和毫秒单位做了校订。

## 视频信息

- 题目：Harp: Improving VPC Network Availability via Efficient Failure Detection and Rerouting in Tencent Cloud
- 会议：NSDI 2026
- 演讲者：Hu Jiayu
- 原始视频：https://www.youtube.com/watch?v=vpLa_uEHa3k
- 本地中文配音输出：`output/run_20260617_232726/output_video.mp4`（生成于 `podcast-clean-main` 项目）
- 对照段落数：147

## 快速讲解线索

| 时间段 | 内容 | 讲解作用 |
|---|---|---|
| 00:18-02:50 | VPC 背景与可用性问题 | 建立痛点：物理网络故障会穿透到租户应用。 |
| 02:50-05:54 | 设计要求与 Harp 总览 | 给出评价标准：快速、低开销、兼容旧设备、应用透明。 |
| 05:55-12:31 | 路径控制 | 解释如何把 ECMP 路径变成 host 端可控对象。 |
| 12:32-20:42 | 带内检测与误判处理 | 说明 Harp 如何用真实业务包携带 probe/reply，并通过多周期检查降低误判。 |
| 20:43-23:39 | 生产结果与总结 | 用腾讯云真实故障数据闭环，强调亚秒级恢复和应用层收益。 |

## 中英对照讲稿

### 开场与工作定位 / Opening and Work Positioning

| # | 时间 | English | 中文 |
|---:|---|---|---|
| 1 | 00:18-00:23 | hello, everyone. My name is Hu Jia Yu and I'm very happy to be here to share our work with you. | 大家好，我是胡佳宇，非常荣幸能在这里向大家汇报我们的工作。 |
| 2 | 00:24-00:32 | The work is called Harp, and it is designed to improve VPC network availability in Tencent Cloud. | 这项工作名为 Harp，目标是提升腾讯云 VPC 网络的可用性。 |

### VPC 背景 / VPC Background

| # | 时间 | English | 中文 |
|---:|---|---|---|
| 3 | 00:34-00:37 | before going to the details, let me share some background with you. | 在深入细节之前，我先简要介绍一下背景。 |
| 4 | 00:38-00:48 | VPC is a virtual private cloud, which is proposed to, enable the tenants to customize their network in public cloud. | VPC（虚拟私有云）旨在让租户在公有云中灵活定制专属网络。 |
| 5 | 00:48-00:55 | As you can see in this figure, at each host there is a VPC network infrastructure layer. | 如图所示，每台主机均包含一个 VPC 网络基础设施层。 |
| 6 | 00:55-01:01 | And there are two modules in this layer. One is the control plane module called VPC Agent. | 该层包含两个模块：一个是负责控制平面的 VPC 代理。 |
| 7 | 01:01-01:10 | And it is in charge of configuring the control plane settings, such as routing rules and ACL configurations. | 其职责是配置控制平面参数，包括路由规则与 ACL 策略。 |
| 8 | 01:10-01:18 | And another is the virtual switch, which is in charge of forwarding packets for Vms and for every egress packet from the VM. | 另一模块则是虚拟交换机，负责转发虚拟机的数据包，并处理其所有出站流量。 |
| 9 | 01:19-01:22 | The virtual switch will encapsulate an underlay header for it. | 虚拟交换机将为此封装底层报文头。 |
| 10 | 01:22-01:26 | And in Tencent Cloud, the underlay header is VXLAN based. | 腾讯云的底层报文头基于 VXLAN 构建。 |
| 11 | 01:26-01:30 | And for every tenant, we will assign an unique VPC ID for it. | 此外，系统会为每个租户分配唯一的 VPC ID。 |
| 12 | 01:31-01:35 | And the virtual switch will embed the VPC ID to the packet. | 接着，虚拟交换机会将 VPC ID 写入数据包。 |
| 13 | 01:36-01:51 | And for every ingress packet, the virtual switch will pass the underlay packet header and get the tenant VPC ID and find the destination VM and decaps the underlay header and then deliver the packets to the destination VM. | 每当收到入站数据包，虚拟交换机便解析其底层报文头，从中提取租户 VPC ID 以定位目标虚拟机，接着剥离封装头，将数据直接交付给该虚拟机。 |
| 14 | 01:54-02:00 | however, network failures inevitably, inevitably occur in data centers. | 但数据中心难免会出现网络故障。 |
| 15 | 02:00-02:03 | And here is the data we collected in Tencent Cloud for one year. | 以下是我们在腾讯云历时一年收集到的数据。 |
| 16 | 02:04-02:20 | as you can see, there are around 94% of failures, occurred in hardware switches and around 6% of failures, are due to configuration errors such as blank holes. | 数据显示，约九成四的故障出自硬件交换机，另有约百分之六源于配置失误，比如黑洞路由。 |
| 17 | 02:21-02:28 | and this network failures will cause VPC packet drops and even breaking the service level assurance. | 这些网络故障会导致 VPC 丢包，甚至影响服务等级保障。 |
| 18 | 02:28-02:32 | And of course, this network failures will hurt our business. | 显然，这类网络故障会对我们的业务造成损害。 |

### 问题与设计要求 / Problem and Requirements

| # | 时间 | English | 中文 |
|---:|---|---|---|
| 19 | 02:33-02:43 | So from the perspective of service cloud service provider, we think it's a very important problem to handle the network failures. | 因此，对云服务提供商而言，妥善应对网络故障至关重要。 |
| 20 | 02:44-02:50 | And we think an ideal mechanism to improve the VPC network ability include three requirements. | 在我们看来，理想的 VPC 网络增强机制需具备三大要素。 |
| 21 | 02:51-02:54 | And the first one is the low failure recovery time. | 首要要求是极短的故障恢复时间。 |
| 22 | 02:55-02:58 | And there are many real time applications in Tencent. | 腾讯内部部署了大量实时应用。 |
| 23 | 02:58-03:07 | For example, an online service may consider an operation failed if replies are not returned within 200 milliseconds. | 例如，在线服务可能会规定：如果 200 毫秒内没有收到响应，就认为一次操作失败。 |
| 24 | 03:08-03:24 | Traditional physical-network diagnosis approaches, such as localization followed by mitigation with Pingmesh, do not work for us because locating the faulty component is time-consuming. | 所以，传统物理网络诊断方法，例如先定位故障再用 Pingmesh 缓解，并不能满足需求，因为定位故障组件本身非常耗时。 |
| 25 | 03:25-03:31 | The latency usually, the latency, usually, around tens of seconds or even minutes. | 这类延迟往往长达数十秒，甚至数分钟。 |
| 26 | 03:32-03:43 | And another requirement, it is that the mechanism should be deployable on legacy network devices because in Tencent Cloud, there are many devices only support ipv4. | 此外，该机制还需兼容旧版网络设备，毕竟腾讯云中尚有许多设备仅支持 IPv4。 |
| 27 | 03:43-03:50 | IPv6-based approaches, such as Google's path-repair design, do not work for us either. | 因此，类似 Google 路径修复方案这类基于 IPv6 的方法，也不适用于我们的环境。 |
| 28 | 03:51-03:57 | And the last requirement is that the mechanism should be compatible with existing software. | 最后一项要求是，该机制必须能兼容现有软件。 |
| 29 | 03:57-04:07 | because cloud applications are based on various protocols and as the service, pro cloud service provider, we cannot modify their software. | 毕竟云应用基于多种协议，作为云服务提供商，我们无法修改其软件。 |
| 30 | 04:09-04:16 | This means transport-layer approaches such as MPTCP do not work for us either. | 所以，像 MPTCP 这类基于传输层的方案，对我们而言也行不通。 |

### Harp 总览 / Harp Overview

| # | 时间 | English | 中文 |
|---:|---|---|---|
| 31 | 04:17-04:43 | To solve the problem, we propose Harp. We meet the first requirement with an efficient in-band failure detection mechanism, and use source-port-based path control so the solution can work with legacy devices. | 为解决这个问题，我们提出 Harp：一方面用高效的带内故障检测机制满足快速检测要求，另一方面用基于源端口的路径控制机制，使方案能兼容旧设备。 |
| 32 | 04:44-04:52 | And finally, our solution is in the VPC network infrastructure layer, so it's completely transparent to Vms. | 最后，该方案部署于 VPC 网络基础设施层，对虚拟机完全透明。 |
| 33 | 04:53-04:56 | Now let me introduce the system overview with you. | 下面我来概述一下整个系统。 |
| 34 | 04:58-05:06 | First, Harp is located in the VPC infrastructure layer and monitors the health of physical paths. | 首先，Harp 位于 VPC 基础设施层，负责监测物理路径的健康状态。 |
| 35 | 05:07-05:18 | For VM egress packets, Harp inserts probe messages into the underlay packet header. | 对于 VM 发出的数据包，Harp 会把探测消息插入 underlay 报文头。 |
| 36 | 05:19-05:27 | After detecting a failed path, Harp updates the UDP source port in the underlay UDP header. | 检测到故障路径后，Harp 会更新 underlay UDP 头中的源端口。 |
| 37 | 05:28-05:36 | And after this operation, the ECMP selection on switches will be changed so we can bypass the failed path. | 操作完成后，交换机的 ECMP 选路会自动调整，从而绕过故障路径。 |
| 38 | 05:36-05:48 | Because VM packets are not aware of Harp, the mechanism works transparently for VM applications. | 由于 VM 数据包感知不到 Harp 的存在，这套机制对 VM 应用是透明的。 |
| 39 | 05:50-05:55 | This page shows the modules inside Harp. | 这一页展示 Harp 的内部模块。 |

### 系统模块 / System Modules

| # | 时间 | English | 中文 |
|---:|---|---|---|
| 40 | 05:55-05:59 | Harp mainly has two modules. | Harp 主要包含两个模块。 |
| 41 | 05:59-06:04 | One is called path control and it mainly does three jobs. | 第一个是路径控制模块，主要执行三项任务。 |
| 42 | 06:04-06:20 | The first module uses source-port-based path control to build a physical path pool for each communicating host pair. The flow mapping module then evenly distributes VM packets across the paths in that pool. | 第一个模块使用基于源端口的路径控制，为每对通信主机构建物理路径池；流映射模块再把 VM 流量均匀分布到路径池中的各条路径上。 |
| 43 | 06:21-06:29 | Finally, after a failure occurs, it repairs the mapping by switching affected VM traffic to healthy paths. | 最后，若发生故障，系统会自动修复，将受影响的虚拟机流量切换至健康路径。 |
| 44 | 06:30-06:33 | And the second module is the failure Detection module. | 第二个模块为故障检测模块。 |
| 45 | 06:33-06:39 | It performs in-band failure detection regularly. | 它会定期进行带内故障检测。 |
| 46 | 06:39-07:02 | And, let me introduce the basic workflow here and first for the failure detection module in the source host it will insert the inspection message for used paths and after receiving this packet the failure detection module in the destination host will record it and it will send the information back. | 接下来介绍基本流程：首先，源主机故障检测模块会向在用路径注入探测报文；目的主机模块收包后记录并回传信息。 |
| 47 | 07:02-07:09 | To the source host. After receive the information, the source host will examine whether all used paths are healthy or not. | 随后回传至源主机，由其核查所有在用路径的健康状况。 |

### 路径控制 / Path Control

| # | 时间 | English | 中文 |
|---:|---|---|---|
| 48 | 07:11-07:23 | Now let me introduce the two main approaches in our solution: source-port-based path control and the failure detection mechanism. | 下面介绍方案中的两个核心方法：基于源端口的路径控制，以及故障检测机制。 |
| 49 | 07:25-07:31 | This page shows the network architecture of a pod in our data center. | 这张图展示了我们数据中心中一个 Pod 的网络架构。 |
| 50 | 07:31-07:48 | As you can see in our data center every host connects to two leaf switches, and the leaf switches connect with the spine switches in a full mesh mode and all switches in our data center leverage ECMP as the routing scheme | 如图所示，数据中心内的每台主机都双连至叶交换机，叶交换机与脊交换机间呈全互联拓扑，且全网交换机均基于 ECMP 进行路由。 |
| 51 | 07:50-07:56 | Let us consider the end-to-end path from host A to host B. | 下面我们以主机 A 到主机 B 的端到端路径为例。 |
| 52 | 07:56-08:00 | For hop 1, let us take L1 as an example. | 对于第 1 跳，我们以 L1 为例。 |
| 53 | 08:01-08:07 | It has four possible next hops. So its K is in the range of 0 to 3. | 该节点有四个可能的下一跳，故 K 的取值范围是 0 至 3。 |
| 54 | 08:07-08:10 | For the second hop, take S2 as an example. | 对于第 2 跳，我们以 S2 为例。 |
| 55 | 08:10-08:16 | And it has two possible next hops. So its K is in the range of 0 to 1. | 它有两个可能的下一跳，因此 K 的取值范围是 0 到 1。 |
| 56 | 08:18-08:27 | And this is the fact that in our data center, from the traffic between host a and host B in the 5 tuple, only s port changes. | 实际上，在我们数据中心里，主机 A 和主机 B 间的五元组流量中，只有源端口会变。 |
| 57 | 08:27-08:31 | So it means if we change this table, we can change the value of k. | 换言之，通过修改该表即可调整 k 值。 |
| 58 | 08:31-08:38 | Here is an example. For hop 1, there are four egress ports; let me correct that framing. | 举个例子：在第 1 跳中有 4 个出端口，这里作者对表述做了一次修正。 |
| 59 | 08:39-08:47 | This means we can further divide egress ports into port groups, where the ECMP results are the same inside each group. | 这意味着可以把出端口进一步划分为多个端口组，组内端口的 ECMP 结果相同。 |
| 60 | 08:48-09:00 | For hop 1, each key value maps to one egress-port group, and each group has two ports. | 来看第一跳的例子：每个键值对应一个出端口组，每组内含两个端口。 |
| 61 | 09:01-09:06 | For hop 2, each egress-port group has four egress ports. | 对于第 2 跳，每个出端口组包含 4 个出端口。 |
| 62 | 09:07-09:10 | And let us do the, intersection. | 下面我们来求一下交集。 |
| 63 | 09:11-09:31 | Taking the intersection of the egress-port groups of hop 1 and hop 2 yields eight egress-port collections. We call each collection an RPath. | 把第 1 跳和第 2 跳的出端口组取交集，可以得到 8 个出端口集合；每个集合称为一条 RPath。 |
| 64 | 09:31-09:39 | As shown here, we get eight RPaths, and each RPath contains only one egress port. | 如图所示，我们得到 8 条 RPath，每条 RPath 只包含 1 个出端口。 |
| 65 | 09:40-09:49 | And after validating in our data center, we find the R path has one feature that is, oh, here is an example. | 我们在数据中心验证后发现，R 路径有一个显著特征，请看这个例子。 |
| 66 | 09:49-10:05 | The fourth RPath is the intersection of the second egress-port group of hop 1 and hop 2, and it maps flows to the red highlighted path in the figure. | 第 4 条 RPath 是第 1 跳和第 2 跳的第二出端口组的交集，它会把流映射到图中红色高亮的路径。 |
| 67 | 10:05-10:13 | The sixth RPath is the intersection of the third egress-port group and the second egress-port group. | 第 6 条 RPath 是第三出端口组和第二出端口组的交集。 |
| 68 | 10:13-10:17 | It maps traffic to the purple path in the figure. | 它会把流量映射到图中的紫色路径。 |
| 69 | 10:19-10:22 | Oh, let me continue. the topic. | 好，那我继续讲这个话题。 |
| 70 | 10:23-10:37 | We find that egress ports from different egress-port groups have an important property: they definitely lead flows to distinct physical paths. | 我们发现，不同出端口组中的出端口有一个重要性质：它们一定会把流量导向不同的物理路径。 |
| 71 | 10:43-10:52 | yeah. But, if we change the, sip and DEST IP, the things get a little bit different. | 确实如此。但若变更源 IP 与目的 IP，情形便会大不相同。 |
| 72 | 10:53-11:04 | for example, that we change the host a and host B into Host C and Host D, we can see with the same, our path, the physical path, will be changed. | 举个例子，当我们把主机 A 和 B 换成主机 C 和 D 时，可以看到，虽然逻辑路径没变，但物理路径却变了。 |
| 73 | 11:04-11:07 | This is because the source IP and DEST IP changes. | 这是因为源 IP 和目的 IP 变了。 |
| 74 | 11:07-11:14 | The ECMP result will change as well, but the distinct-path property still holds even if the source IP and destination IP change. | 因此 ECMP 结果也会变化，但即使源 IP 和目的 IP 改变，这个“导向不同路径”的性质仍然成立。 |
| 75 | 11:14-11:36 | In summary, with eight RPaths, Harp can map VM traffic to eight physical paths and use this feature to control physical path selection. | 总结来说，借助 8 条 RPath，Harp 可以把 VM 流量映射到 8 条物理路径，并利用这一特性控制物理路径选择。 |
| 76 | 11:37-11:43 | But and for the first link from the source host to the hop 1 switches. | 至于从源主机到第一跳交换机的首条链路， |
| 77 | 11:44-11:55 | this, this link is selected by the link interface in the host and for the last link that's from the hop 3 switch to the destination host, this link is fixed. | 首段链路由主机接口选定，末段（第三跳交换机至目标主机）则固定不变。 |
| 78 | 11:55-12:04 | Harp can combine the link interface and the egress port from an RPath to control an end-to-end physical path. | Harp 可以把链路接口与 RPath 中的出端口结合起来，控制端到端物理路径。 |
| 79 | 12:06-12:14 | Based on this technique, we build a path pool for each communicating host pair. | 基于这项技术，我们为每对通信主机构建路径池。 |
| 80 | 12:14-12:17 | In this example, the path pool looks like this. | 本例中的路径池结构如下。 |
| 81 | 12:17-12:28 | There are 16 paths, and each path is a combination of ingress port, egress port, link interface, and source port. | 这里共有 16 条路径，每条路径由入端口、出端口、链路接口和源端口组合而成。 |

### 带内故障检测 / In-Band Failure Detection

| # | 时间 | English | 中文 |
|---:|---|---|---|
| 82 | 12:32-12:36 | Oh, so now let me introduce our failure detection mechanism with you. | 接下来，我将为大家介绍我们的故障检测机制。 |
| 83 | 12:37-12:42 | Harp uses an in-band failure detection mechanism with three steps. | Harp 使用一种带内故障检测机制，分为 3 个步骤。 |
| 84 | 12:43-12:50 | The first step is that the source host sends inspection messages for every used path. | 首先，源主机会向所有已用路径发送检测消息。 |
| 85 | 12:50-13:06 | For example, at T2, when a VM flow on the source host sends packets to the destination host, Harp's flow mapping module first maps the flow to a physical path; here it is path 1. | 例如在 T2，源主机上的 VM 流向目的主机发包时，Harp 的流映射模块会先把该流映射到一条物理路径；本例中是路径 1。 |
| 86 | 13:07-13:16 | So in the packets routed through path 1 it will carry an inspection message and the inspection message contains two fields. | 因此，经路径 1 转发的数据包将携带一条含两个字段的检测消息。 |
| 87 | 13:17-13:23 | The message has two fields: the path ID, here path 1, and the time interval. | 这条消息包含两个字段：路径 ID（本例中是路径 1）和时间区间。 |
| 88 | 13:24-13:27 | we call this time interval as inspection period. | 我们将这一时间段称为检测周期。 |
| 89 | 13:27-13:31 | This is the time interval during which the path status is pending confirmation. | 这就是路径状态等待确认的时间区间。 |
| 90 | 13:32-13:51 | After receiving the inspection message, the destination host records the received path ID, here P1. At T4, the VM sends packets for another flow, flow 1, and Harp maps it to path 2. | 目的主机收到检测消息后，会记录收到的路径 ID（这里是 P1）。在 T4，VM 又为另一个流 flow 1 发包，Harp 将它映射到路径 2。 |
| 91 | 13:53-13:58 | At this time, the packets will also carry one inspection message. | 此刻，数据包中将同时携带一条检测消息。 |
| 92 | 13:59-14:04 | But, unfortunately the path, the P2 path is failed due to network failure. | 然而不幸的是，P2 路径因网络故障而中断。 |
| 93 | 14:04-14:21 | Therefore, this inspection message does not reach the destination host. At T5, the VM on the destination host sends packets for flow 3, and Harp on the destination host selects a path for it. | 因此，这条检测消息没有到达目的主机。在 T5，目的主机上的 VM 为 flow 3 发包，目的端 Harp 为它选择一条路径。 |
| 94 | 14:21-14:33 | And in this example is path 3 and at this time the packets will carry an reply message and the reply message includes all received path ID during the past period. | 本例中即为路径 3。此时，数据包会携带一条回复消息，涵盖此前一段时间内接收到的所有路径 ID。 |
| 95 | 14:34-14:37 | So in the reply message, it also contains two information. | 所以，这条回复消息里还包含两项信息。 |
| 96 | 14:38-14:42 | One field is the Active Paths summary, and the other is the time interval. | 一个字段是活跃路径摘要，另一个字段是时间区间。 |
| 97 | 14:42-14:51 | The time interval includes two parts. The first part is, is highlighted in, in purple and we call it reply processing delay. | 此时间间隔包含两部分：第一部分是图中紫色高亮所示的“回复处理延迟”。 |
| 98 | 14:52-14:59 | it is time interval from now to the time step of of receiving the last inspection message. | 即从当前时刻起，至收到最后一条检测消息为止的时间间隔。 |
| 99 | 14:59-15:13 | And another part is the time interval carried in the inspection message, and the sum of this, the two types is the time interval carried in the reply message. | 另一部分则是探测消息携带的时间间隔，两者之和即构成响应消息中的时间间隔。 |
| 100 | 15:13-15:35 | We call it the examination period. After the source host receives the reply message, it checks whether all used paths are healthy. A path is considered faulty if it was used but not replied to by the destination host. | 我们把它称为检查周期。源主机收到回复消息后，会检查所有在用路径是否健康；如果一条路径被使用过但目的主机没有回复，就认为它发生故障。 |
| 101 | 15:36-15:43 | Because P1 and P2 are used but the peer only replies with P1, Harp considers P2 failed. | 因为 P1 和 P2 都被使用过，但对端只回复了 P1，Harp 因此认为 P2 发生故障。 |

### 误判处理 / Handling False Positives and False Negatives

| # | 时间 | English | 中文 |
|---:|---|---|---|
| 102 | 15:46-16:12 | A key feature is that all inspection and reply messages are embedded into existing packets, so there is no extra network overhead. This also lets the mechanism run at high frequency and enables fast failure recovery. | 至关重要的是，本机制将所有检测与回复消息整合至单一数据包中，不仅消除了额外网络开销，更支持高频运行，从而实现极速故障恢复。 |
| 103 | 16:14-16:25 | However, the network situation is. Very complex, and congestion or occasional packet drops will cause some false negative or false positive. | 但网络环境错综复杂，拥塞或偶发丢包都可能引发误报或漏报。 |
| 104 | 16:26-16:32 | Here is an example where Harp misjudges a healthy path as faulty. | 这里展示一个例子：Harp 可能把一条健康路径误判为故障。 |
| 105 | 16:33-16:46 | In this example, the source host sends an inspection message for P1 at T2, and sends another inspection message for P2, path 2, at T4. | 在这个例子中，源主机在 T2 为 P1 发送检测消息，并在 T4 为 P2（路径 2）发送另一条检测消息。 |
| 106 | 16:46-17:13 | This message is delayed by congestion and reaches the destination host only after the peer has sent its reply. Under the basic in-band mechanism, the reply at T5 will not include P2, so Harp considers P2 failed. | 然而，这条消息因网络拥塞被延迟，直到对端发出回复后才到达目的主机。按照基础带内检测机制，T5 的回复不会包含 P2，因此 Harp 会认为 P2 故障。 |
| 107 | 17:13-17:22 | But P2 has not actually failed; only the inspection message was delayed. This is a false positive. | 但 P2 实际上并没有故障，只是检测消息被延迟了，所以这是一次误报。 |
| 108 | 17:22-17:44 | Another example is a false negative. At T2, the source host sends an inspection message through path 1, but path 1 has failed. At T3 and T4, it sends inspection messages for path 2 and path 3, and those two packets reach the destination host. | 再来看一个假阴性的例子：T2 时刻，源主机沿路径 1 发送检测报文，但该路径此时已故障；接着在 T3 和 T4 时刻，它又分别向路径 2 和路径 3 发送了检测报文。然而，后两条报文却成功抵达了目的主机。 |
| 109 | 17:44-17:56 | Out of order. And based on the basic mechanism, we will calculate the examination period as T3 minus T1 and t7 minus T6. | 出现乱序。依据该基本机制，检测周期将被计算为 T3 与 T1 之差，以及 T7 与 T6 之差。 |
| 110 | 17:56-18:05 | And as you can see, within the examination period we will not cover the inspection message for P1 send at T2. | 可见，在此检测周期内，T2 时刻发往 P1 的检测消息将被遗漏。 |
| 111 | 18:05-18:09 | As a result, Harp does not know that P1 has failed. | 因此，Harp 不会知道 P1 已经故障。 |
| 112 | 18:09-18:11 | This is a false negative. | 这就是所谓的漏报。 |
| 113 | 18:13-18:19 | To solve this problem, Harp requires the examination period to span multiple detection cycles. | 为解决这个问题，Harp 要求检查周期覆盖多个检测周期。 |
| 114 | 18:19-18:23 | And here is an example of how this approach works. | 接下来我们通过一个示例，看看该方法是如何工作的。 |
| 115 | 18:24-18:36 | In this example, the detection cycle is 8 milliseconds, and the minimum examination period is 24 milliseconds. | 在这个例子中，检测周期为 8 毫秒，最小检查周期为 24 毫秒。 |
| 116 | 18:38-18:47 | That means every 8 milliseconds, the destination host sends a reply message back to the source host. | 这意味着目的主机每隔 8 毫秒向源主机回送一条回复消息。 |
| 117 | 18:48-19:02 | For example, the inspection message for path 2 sent at T3 reaches the destination host only after the reply message has already been sent. | 例如，T3 发出的路径 2 检测消息在回复消息已经发出之后才到达目的主机。 |
| 118 | 19:02-19:11 | Because the examination period must be at least 24 milliseconds, within this period | 由于检查周期至少为 24 毫秒，因此在这个周期内 |
| 119 | 19:13-19:16 | the path summary will include path 1 and path 2. | 因此，路径摘要会同时包含路径 1 和路径 2。 |
| 120 | 19:17-19:21 | As you can see both P1 and P 2 are replied. | 可以看到，P1 和 P2 均已有回复。 |
| 121 | 19:21-19:25 | Therefore, Harp on the source host does not consider P2 failed. | 因此，源主机上的 Harp 不会认为 P2 发生了故障。 |
| 122 | 19:26-19:56 | Here is another example for the false-negative case. At T2, path 3 fails due to a network failure. The inspection messages for P1 and P2 reach the destination host out of order, and the reply message is sent at T7. | 接下来再看一个漏报案例：T2 时路径 3 因网络故障中断，P1 和 P2 的检测消息乱序到达目的主机，回复消息在 T7 发出。 |
| 123 | 19:58-20:03 | In this reply message, the examination period is also 24 milliseconds. | 在这条回复消息中，检查周期同样是 24 毫秒。 |
| 124 | 20:04-20:16 | So with this examination, with this reply message, the examination period at t7 can cover P3's inspection message at t2. | 因此，基于该回复消息，T7 时的检测窗口可覆盖 T2 时发出的 P3 探测报文。 |
| 125 | 20:17-20:22 | Therefore, Harp can know that path 3, P3, has failed. | 因此，Harp 可以判断路径 3（P3）已经故障。 |
| 126 | 20:24-20:27 | so, let me make some conclusion. | 下面我来总结一下。 |
| 127 | 20:28-20:34 | there are three advantages in, in our, failure detection mechanism. | 我们的故障检测机制具备三大优势。 |
| 128 | 20:34-20:42 | The first advantage is that knowing the state of all paths increases the success probability of path switching. | 第一大优势是，由于能全面掌握各路径状态，路径切换的成功率得以大幅提升。 |

### 优势、生产结果与总结 / Benefits, Production Results, and Conclusion

| # | 时间 | English | 中文 |
|---:|---|---|---|
| 129 | 20:43-20:54 | Second, because Harp uses in-band failure detection, it can run the mechanism at millisecond intervals and ensure very low failure recovery latency. | 第二，由于 Harp 使用带内故障检测，该机制可以按毫秒级间隔运行，从而保证很低的故障恢复延迟。 |
| 130 | 20:55-21:05 | Finally, because the probed paths are exactly the paths used by VM traffic, Harp achieves very high path coverage. | 最后，由于被探测的路径正是 VM 流量实际使用的路径，Harp 能获得很高的路径覆盖率。 |
| 131 | 21:06-21:08 | Let us see some performance number. | 下面展示一些性能数据。 |
| 132 | 21:08-21:12 | Harp has been deployed in Tencent Cloud for more than two years. | Harp 已经在腾讯云部署两年多。 |
| 133 | 21:13-21:32 | All data is collected from production. As shown in the slides, there are eight real-world failures that occurred in Tencent Cloud. | 所有数据都来自生产环境。幻灯片中展示的是腾讯云发生过的 8 起真实故障。 |
| 134 | 21:32-21:53 | The failures include intra-switch, cross-switch, and DCI switch failures. Harp's P25 latency is below 65.5 milliseconds, the P50 latency is below 98 milliseconds, and the P75 latency is below 207 milliseconds. | 这些故障包括交换机内部故障、跨交换机故障和 DCI 交换机故障。Harp 的 P25 延迟小于 65.5 毫秒，P50 延迟小于 98 毫秒，P75 延迟小于 207 毫秒。 |
| 135 | 21:53-21:57 | The P75 latency is less than 207 milliseconds. | P75 延迟小于 207 毫秒。 |
| 136 | 21:58-22:02 | As you know, the typical TCP RTO is 200 milliseconds. | 大家知道，典型的 TCP RTO 是 200 毫秒。 |
| 137 | 22:02-22:08 | It means around 75% of paths can be repaired within one RTO. | 也就是说，约七成五的路径故障可在一个 RTO 内恢复。 |
| 138 | 22:10-22:14 | And the P95 latency is a little bit higher. | P95 延迟略高。 |
| 139 | 22:15-22:24 | The P95 latency is higher, ranging from 140 milliseconds to 1,280 milliseconds. | P95 延迟更高一些，范围大约是 140 毫秒到 1,280 毫秒。 |
| 140 | 22:25-22:31 | We also compare Harp with the Pingmesh-based approach used in Tencent Cloud. | 我们还将 Harp 与腾讯云使用的 Pingmesh-based 方案进行对比。 |
| 141 | 22:32-22:39 | And here is the data and the y axis is the outage time reduction. | 图中数据显示，Y 轴为停机时长的缩减比例。 |
| 142 | 22:39-22:49 | As we can see, Harp reduces VPC network outage time by 78.71% to 99.97%. | 可以看到，Harp 将 VPC 网络中断时间降低了 78.71% 到 99.97%。 |
| 143 | 22:51-22:53 | And we also measure the VM performance. | 我们还评估了虚拟机的性能表现。 |
| 144 | 22:54-22:58 | And the left figure is the, increments of TCP RTO. | 左图为 TCP 重传超时（RTO）的增量。 |
| 145 | 22:59-23:06 | And the right figure is the, number of, and the number of failed TCP, TCP connection attempts. | 右图则显示了失败的 TCP 连接尝试次数。 |
| 146 | 23:07-23:15 | The y-axis is the CDF. As we can see, both metrics are significantly reduced with Harp. | 纵轴是 CDF。可以看到，引入 Harp 后，这两项指标都显著降低。 |
| 147 | 23:16-23:39 | To conclude, Harp has been deployed in Tencent Cloud for over two years across almost all regions. It detects failures and restores VPC network connectivity at sub-second timescales, requires no special hardware support, and is completely transparent to cloud applications. Thank you. | 最后总结：Harp 已在腾讯云部署两年多，覆盖几乎所有区域。它能在亚秒级检测故障并恢复 VPC 网络连通性，不需要特殊硬件支持，并且对云应用完全透明。谢谢。 |
