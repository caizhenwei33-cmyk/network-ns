# 🌐 Linux 网络命名空间实战教程 / Linux Network Namespace Hands-on Tutorial

> **掌握 Linux 网络命名空间的核心概念与实战操作，构建隔离的网络环境**
> **Master the core concepts and hands-on operations of Linux network namespaces to build isolated network environments**

---

## 📋 目录 / Table of Contents

- [1. 概述 / Overview](#1-概述--overview)
- [2. 原理讲解 / Principles](#2-原理讲解--principles)
- [3. 环境准备 / Environment Setup](#3-环境准备--environment-setup)
- [4. 基础操作 / Basic Operations](#4-基础操作--basic-operations)
- [5. 网络互联 / Network Interconnection](#5-网络互联--network-interconnection)
- [6. 部署方式 / Deployment Methods](#6-部署方式--deployment-methods)
  - [6.1 原生方式 / Native Method](#61-原生方式--native-method)
  - [6.2 Docker 方式 / Docker Method](#62-docker-方式--docker-method)
- [7. 配置示例 / Configuration Examples](#7-配置示例--configuration-examples)
- [8. 常用命令 / Common Commands](#8-常用命令--common-commands)
- [9. 常见问题 / FAQ](#9-常见问题--faq)
- [10. 进阶技巧 / Advanced Tips](#10-进阶技巧--advanced-tips)
- [11. 参考资源 / References](#11-参考资源--references)
- [☕ 支持 / Support](#-支持--support)

---

## 1. 概述 / Overview

### 中文

**网络命名空间（Network Namespace）** 是 Linux 内核提供的一项轻量级虚拟化技术，它允许在同一个 Linux 系统上创建多个相互隔离的网络栈。每个网络命名空间拥有自己独立的网络接口、路由表、ARP 表、iptables 规则、socket 等网络资源。

网络命名空间是容器技术（如 Docker、Podman）的基石之一。理解网络命名空间的工作原理和操作方式，对于深入掌握容器网络、构建自定义网络环境、排查网络问题至关重要。

**核心价值：**
- 🔒 **隔离性**：不同命名空间的网络完全隔离，互不干扰
- 🔗 **灵活性**：通过 veth pair、bridge 等虚拟设备灵活连接
- ⚡ **轻量级**：无需启动虚拟机，直接利用内核特性
- 🐳 **容器基础**：Docker、Kubernetes 等底层核心技术

### English

**Network Namespace** is a lightweight virtualization technology provided by the Linux kernel that allows creating multiple isolated network stacks on a single Linux system. Each network namespace has its own independent network interfaces, routing tables, ARP tables, iptables rules, sockets, and other network resources.

Network namespaces are one of the cornerstones of container technologies (such as Docker and Podman). Understanding how network namespaces work and how to operate them is essential for mastering container networking, building custom network environments, and troubleshooting network issues.

**Core Values:**
- 🔒 **Isolation**: Networks in different namespaces are completely isolated
- 🔗 **Flexibility**: Flexibly connect via virtual devices like veth pairs and bridges
- ⚡ **Lightweight**: Leverages kernel features directly without VMs
- 🐳 **Container Foundation**: Core technology underlying Docker, Kubernetes, etc.

---

## 2. 原理讲解 / Principles

### 中文

#### 2.1 什么是网络命名空间？

Linux 命名空间（Namespace）是内核级别的资源隔离机制。网络命名空间（`net` namespace）专门用于隔离网络资源。当系统启动时，默认有一个"根"网络命名空间（root network namespace，也称为初始命名空间）。用户可以在根命名空间中创建多个子命名空间。

每个网络命名空间包含：
| 资源类型 | 说明 |
|---------|------|
| 网络接口 (lo, eth0 等) | 独立的网络设备列表 |
| IPv4/IPv6 协议栈 | 独立的 TCP/IP 协议栈 |
| 路由表 | 独立的路由规则 |
| ARP 表 | 独立的邻居发现表 |
| iptables/ip6tables 规则 | 独立的防火墙规则 |
| Socket 文件描述符 | 独立的 socket 连接 |
| /proc/net 目录 | 独立的网络统计信息 |

#### 2.2 网络命名空间中的关键虚拟设备

| 设备类型 | 作用 |
|---------|------|
| **veth pair** | 虚拟以太网线缆，一端在 NS1，另一端在 NS2 或根命名空间 |
| **Linux Bridge** | 虚拟交换机，连接多个命名空间 |
| **TUN/TAP** | 虚拟三层/二层设备，用于隧道 |
| **MACVLAN/IPVLAN** | 多 MAC/IP 共享物理接口 |

#### 2.3 通信路径示例

```
┌─────────────────────────────────┐
│   Root Network Namespace        │
│  ┌───────────┐  ┌───────────┐   │
│  │ veth0.1   │  │   br0     │   │
│  └─────┬─────┘  └─────┬─────┘   │
│        │              │         │
│   ┌────┴────┐    ┌────┴────┐    │
│   │ veth0.2 │    │ veth1.2 │    │
│   └────┬────┘    └────┬────┘    │
└────────┼──────────────┼─────────┘
         │              │
    ┌────┴────┐    ┌────┴────┐
    │  NS1    │    │  NS2    │
    │ 10.0.0.1│    │10.0.0.2│
    └─────────┘    └─────────┘
```

### English

#### 2.1 What is a Network Namespace?

Linux namespaces are kernel-level resource isolation mechanisms. The network namespace (`net` namespace) is specifically designed to isolate network resources. When the system boots, there is a default "root" network namespace (also called the initial namespace). Users can create multiple child namespaces within the root namespace.

Each network namespace contains:
| Resource Type | Description |
|--------------|-------------|
| Network Interfaces (lo, eth0, etc.) | Independent list of network devices |
| IPv4/IPv6 Protocol Stack | Independent TCP/IP stack |
| Routing Tables | Independent routing rules |
| ARP Table | Independent neighbor discovery table |
| iptables/ip6tables Rules | Independent firewall rules |
| Socket File Descriptors | Independent socket connections |
| /proc/net Directory | Independent network statistics |

#### 2.2 Key Virtual Devices in Network Namespaces

| Device Type | Purpose |
|------------|---------|
| **veth pair** | Virtual Ethernet cable — one end in NS1, the other in NS2 or root NS |
| **Linux Bridge** | Virtual switch connecting multiple namespaces |
| **TUN/TAP** | Virtual Layer 3/2 devices for tunneling |
| **MACVLAN/IPVLAN** | Multiple MAC/IP addresses sharing one physical interface |

---

## 3. 环境准备 / Environment Setup

### 中文

#### 系统要求

- **操作系统**: Linux (kernel ≥ 2.6.24，推荐 ≥ 4.18)
- **必要工具**: `ip` (iproute2 包)、`bridge-utils`、`curl`、`ping`
- **权限**: root 或 sudo 权限

#### 检查内核支持

```bash
# 检查内核配置
cat /boot/config-$(uname -r) | grep CONFIG_NET_NS
# 期望输出: CONFIG_NET_NS=y

# 检查当前命名空间（默认在根命名空间）
ls -la /proc/$$/ns/net
# 输出：lrwxrwxrwx ... net -> net:[4026531840]
# 每个命名空间有唯一的 inode 号

# 查看所有网络命名空间
ip netns list
```

#### 安装必要工具

```bash
# Debian/Ubuntu
apt-get update && apt-get install -y iproute2 bridge-utils curl net-tools

# CentOS/RHEL/Fedora
yum install -y iproute bridge-utils curl net-tools

# Alpine
apk add iproute2 bridge curl
```

### English

#### System Requirements

- **OS**: Linux (kernel ≥ 2.6.24, recommended ≥ 4.18)
- **Required Tools**: `ip` (iproute2 package), `bridge-utils`, `curl`, `ping`
- **Privileges**: root or sudo access

#### Check Kernel Support

```bash
# Check kernel configuration
cat /boot/config-$(uname -r) | grep CONFIG_NET_NS
# Expected: CONFIG_NET_NS=y

# Check current namespace (default is root NS)
ls -la /proc/$$/ns/net
# Output: lrwxrwxrwx ... net -> net:[4026531840]
# Each namespace has a unique inode number

# List all network namespaces
ip netns list
```

#### Install Required Tools

```bash
# Debian/Ubuntu
apt-get update && apt-get install -y iproute2 bridge-utils curl net-tools

# CentOS/RHEL/Fedora
yum install -y iproute bridge-utils curl net-tools

# Alpine
apk add iproute2 bridge curl
```

---

## 4. 基础操作 / Basic Operations

### 中文

#### 4.1 创建和删除命名空间

```bash
# 创建网络命名空间
ip netns add ns1
ip netns add ns2

# 查看已创建的命名空间
ip netns list
# 输出：
# ns2
# ns1

# 在命名空间中执行命令
ip netns exec ns1 ip addr
ip netns exec ns1 ping 127.0.0.1

# 进入命名空间的交互式 shell
ip netns exec ns1 bash
# 退出命名空间
exit

# 删除命名空间
ip netns delete ns1
```

#### 4.2 命名空间中的回环接口

```bash
# 创建命名空间
ip netns add ns1

# 查看接口（lo 默认是 DOWN 状态）
ip netns exec ns1 ip link
# 1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN ...

# 启用 lo 接口
ip netns exec ns1 ip link set lo up

# 验证
ip netns exec ns1 ping 127.0.0.1 -c 3
```

#### 4.3 查看命名空间级别信息

```bash
# 查看路由表
ip netns exec ns1 ip route

# 查看 ARP 表
ip netns exec ns1 ip neigh

# 查看 iptables 规则
ip netns exec ns1 iptables -L -n

# 查看 socket 状态
ip netns exec ns1 ss -tln

# 查看网络接口统计
ip netns exec ns1 ip -s link
```

### English

#### 4.1 Creating and Deleting Namespaces

```bash
# Create network namespaces
ip netns add ns1
ip netns add ns2

# List created namespaces
ip netns list

# Execute commands in a namespace
ip netns exec ns1 ip addr
ip netns exec ns1 ping 127.0.0.1

# Enter interactive shell in namespace
ip netns exec ns1 bash
# Exit namespace
exit

# Delete namespace
ip netns delete ns1
```

#### 4.2 Loopback Interface in Namespace

```bash
# Create namespace
ip netns add ns1

# View interfaces (lo is DOWN by default)
ip netns exec ns1 ip link

# Bring lo up
ip netns exec ns1 ip link set lo up

# Verify
ip netns exec ns1 ping 127.0.0.1 -c 3
```

#### 4.3 Viewing Namespace-level Information

```bash
# View routing table
ip netns exec ns1 ip route

# View ARP table
ip netns exec ns1 ip neigh

# View iptables rules
ip netns exec ns1 iptables -L -n

# View socket status
ip netns exec ns1 ss -tln

# View interface statistics
ip netns exec ns1 ip -s link
```

---

## 5. 网络互联 / Network Interconnection

### 中文

#### 5.1 使用 veth pair 连接两个命名空间

veth（Virtual Ethernet）pair 是一对虚拟网卡，像一根网线一样连接两端。

```bash
# 创建两个命名空间
ip netns add ns1
ip netns add ns2

# 创建 veth pair
ip link add veth0 type veth peer name veth1

# 将两端分别移动到两个命名空间
ip link set veth0 netns ns1
ip link set veth1 netns ns2

# 配置 IP 并启用接口
ip netns exec ns1 ip addr add 10.0.1.1/24 dev veth0
ip netns exec ns1 ip link set veth0 up
ip netns exec ns1 ip link set lo up

ip netns exec ns2 ip addr add 10.0.1.2/24 dev veth1
ip netns exec ns2 ip link set veth1 up
ip netns exec ns2 ip link set lo up

# 测试连通性
ip netns exec ns1 ping 10.0.1.2 -c 4
# 成功输出：64 bytes from 10.0.1.2: icmp_seq=1 ttl=64 time=0.0xx ms
```

#### 5.2 使用 Linux Bridge 连接多个命名空间

Linux Bridge 相当于虚拟交换机，可以连接多个 veth 设备。

```bash
# 创建命名空间
for i in ns1 ns2 ns3; do ip netns add $i; done

# 创建网桥
ip link add br0 type bridge
ip link set br0 up

# 创建三个 veth pairs 并将一端连接到网桥
for i in 1 2 3; do
    ip link add veth$i type veth peer name veth${i}_br
    ip link set veth${i}_br master br0
    ip link set veth${i}_br up
    ip link set veth$i netns ns$i
    ip netns exec ns$i ip addr add 10.0.0.1$i/24 dev veth$i
    ip netns exec ns$i ip link set veth$i up
    ip netns exec ns$i ip link set lo up
done

# 测试连通性（从 ns1 ping ns2）
ip netns exec ns1 ping 10.0.0.12 -c 4

# 验证 ARP 表
ip netns exec ns1 ip neigh
```

**网络拓扑：**

```
        ┌──────────────────────────┐
        │     br0 (Linux Bridge)    │
        │   10.0.0.0/24            │
        └───┬──────┬──────┬────────┘
            │      │      │
     veth1_br  veth2_br  veth3_br
            │      │      │
         veth1  veth2   veth3
            │      │      │
          ns1     ns2     ns3
        10.0.0.11 10.0.0.12 10.0.0.13
```

#### 5.3 命名空间访问外部网络（NAT）

```bash
# 在根命名空间中创建 veth pair
ip netns add ns1
ip link add veth0 type veth peer name veth1
ip link set veth1 netns ns1

# 配置根命名空间端
ip addr add 10.0.0.1/24 dev veth0
ip link set veth0 up

# 配置 ns1 端
ip netns exec ns1 ip addr add 10.0.0.2/24 dev veth1
ip netns exec ns1 ip link set veth1 up
ip netns exec ns1 ip link set lo up

# 在根命名空间设置 NAT（假设 eth0 是物理网卡）
iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE
echo 1 > /proc/sys/net/ipv4/ip_forward

# 在 ns1 中设置默认路由
ip netns exec ns1 ip route add default via 10.0.0.1

# 测试访问外网
ip netns exec ns1 ping 8.8.8.8 -c 4
```

#### 5.4 连接命名空间与宿主机上的服务

```bash
# 创建端口转发（将宿主机 8080 转发到命名空间 ns1 的 80 端口）
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 10.0.0.2:80

# 或者在根命名空间开启 IP 转发后直接访问
ip netns exec ns1 python3 -m http.server 80 &
# 在宿主机上访问
curl http://10.0.0.2:80
```

### English

#### 5.1 Connecting Two Namespaces with veth Pair

A veth (Virtual Ethernet) pair is a pair of virtual NICs that act like a network cable connecting two ends.

```bash
# Create two namespaces
ip netns add ns1
ip netns add ns2

# Create veth pair
ip link add veth0 type veth peer name veth1

# Move each end to a namespace
ip link set veth0 netns ns1
ip link set veth1 netns ns2

# Configure IPs and bring up interfaces
ip netns exec ns1 ip addr add 10.0.1.1/24 dev veth0
ip netns exec ns1 ip link set veth0 up
ip netns exec ns1 ip link set lo up

ip netns exec ns2 ip addr add 10.0.1.2/24 dev veth1
ip netns exec ns2 ip link set veth1 up
ip netns exec ns2 ip link set lo up

# Test connectivity
ip netns exec ns1 ping 10.0.1.2 -c 4
```

#### 5.2 Connecting Multiple Namespaces with Linux Bridge

A Linux Bridge acts like a virtual switch connecting multiple veth devices.

```bash
# Create namespaces
for i in ns1 ns2 ns3; do ip netns add $i; done

# Create bridge
ip link add br0 type bridge
ip link set br0 up

# Create three veth pairs and connect one end to the bridge
for i in 1 2 3; do
    ip link add veth$i type veth peer name veth${i}_br
    ip link set veth${i}_br master br0
    ip link set veth${i}_br up
    ip link set veth$i netns ns$i
    ip netns exec ns$i ip addr add 10.0.0.1$i/24 dev veth$i
    ip netns exec ns$i ip link set veth$i up
    ip netns exec ns$i ip link set lo up
done

# Test connectivity
ip netns exec ns1 ping 10.0.0.12 -c 4
```

#### 5.3 Namespace Access to External Network (NAT)

```bash
# Create veth pair in root namespace
ip netns add ns1
ip link add veth0 type veth peer name veth1
ip link set veth1 netns ns1

# Configure root namespace side
ip addr add 10.0.0.1/24 dev veth0
ip link set veth0 up

# Configure ns1 side
ip netns exec ns1 ip addr add 10.0.0.2/24 dev veth1
ip netns exec ns1 ip link set veth1 up
ip netns exec ns1 ip link set lo up

# Set up NAT in root namespace (assuming eth0 is physical NIC)
iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE
echo 1 > /proc/sys/net/ipv4/ip_forward

# Set default route in ns1
ip netns exec ns1 ip route add default via 10.0.0.1

# Test external access
ip netns exec ns1 ping 8.8.8.8 -c 4
```

---

## 6. 部署方式 / Deployment Methods

### 6.1 原生方式 / Native Method

#### 中文

原生方式直接在宿主机上操作网络命名空间，无需容器化依赖。适用于：

- 学习网络命名空间原理
- 快速原型验证
- 在服务器上创建独立的网络环境
- 容器底层网络调试

**完整脚本：创建隔离的 Web 服务环境**

```bash
#!/bin/bash
# 文件名: create_web_ns.sh
# 功能：在隔离命名空间中部署 Nginx Web 服务

set -e

NS_NAME="web-ns"
BR_NAME="br-web"
VETH_HOST="veth-web-host"
VETH_NS="veth-web-ns"
NS_IP="10.100.0.2/24"
HOST_IP="10.100.0.1/24"
GATEWAY="10.100.0.1"

# 1. 创建命名空间
echo "Creating namespace: $NS_NAME"
ip netns add $NS_NAME

# 2. 启用回环接口
ip netns exec $NS_NAME ip link set lo up

# 3. 创建网桥
echo "Creating bridge: $BR_NAME"
ip link add $BR_NAME type bridge
ip link set $BR_NAME up

# 4. 创建 veth pair
ip link add $VETH_HOST type veth peer name $VETH_NS
ip link set $VETH_HOST master $BR_NAME
ip link set $VETH_HOST up

# 5. 将 veth 另一端移至命名空间
ip link set $VETH_NS netns $NS_NAME
ip netns exec $NS_NAME ip addr add $NS_IP dev $VETH_NS
ip netns exec $NS_NAME ip link set $VETH_NS up

# 6. 配置宿主机端 IP
ip addr add $HOST_IP dev $BR_NAME

# 7. 设置默认路由
ip netns exec $NS_NAME ip route add default via $GATEWAY

# 8. 启用 IP 转发和 NAT（使命名空间能访问外网）
echo 1 > /proc/sys/net/ipv4/ip_forward
iptables -t nat -A POSTROUTING -s 10.100.0.0/24 -j MASQUERADE 2>/dev/null || true

# 9. 在命名空间中安装并启动 Nginx
ip netns exec $NS_NAME bash -c '
    apt-get update -qq && apt-get install -y -qq nginx 2>/dev/null || yum install -y -q nginx 2>/dev/null || apk add nginx 2>/dev/null
    echo "<h1>Hello from Network Namespace!</h1>" > /var/www/html/index.html
    nginx -g "daemon off;" &
    sleep 1
    echo "Nginx started in namespace!"
'

# 10. 测试
echo ""
echo "=== Testing ==="
echo "Ping namespace from host:"
ping -c 2 10.100.0.2
echo ""
echo "Curl from host:"
curl -s http://10.100.0.2 || echo "Nginx may not be running yet"
echo ""
echo "=== Done ==="
echo "Namespace: $NS_NAME"
echo "Bridge: $BR_NAME"
echo "NS IP: $NS_IP"
echo ""
echo "To enter namespace: ip netns exec $NS_NAME bash"
echo "To cleanup: ip netns del $NS_NAME && ip link del $BR_NAME"
```

**清理脚本：**

```bash
#!/bin/bash
# 清理命名空间和虚拟设备

NS_NAME="web-ns"
BR_NAME="br-web"

# 删除命名空间（自动删除其中的 veth 设备）
ip netns del $NS_NAME 2>/dev/null || true

# 删除网桥（自动删除连接在网桥上的接口）
ip link del $BR_NAME 2>/dev/null || true

# 清理 NAT 规则
iptables -t nat -D POSTROUTING -s 10.100.0.0/24 -j MASQUERADE 2>/dev/null || true

echo "Cleanup complete."
```

#### English

The native method operates network namespaces directly on the host, requiring no container dependencies. Suitable for:

- Learning network namespace principles
- Rapid prototyping and verification
- Creating isolated network environments on servers
- Debugging container networking

**Full Script: Isolated Web Service Environment**

```bash
#!/bin/bash
# File: create_web_ns.sh
# Purpose: Deploy Nginx web service in an isolated namespace

set -e

NS_NAME="web-ns"
BR_NAME="br-web"
VETH_HOST="veth-web-host"
VETH_NS="veth-web-ns"
NS_IP="10.100.0.2/24"
HOST_IP="10.100.0.1/24"
GATEWAY="10.100.0.1"

# 1. Create namespace
echo "Creating namespace: $NS_NAME"
ip netns add $NS_NAME

# 2. Bring up loopback
ip netns exec $NS_NAME ip link set lo up

# 3. Create bridge
echo "Creating bridge: $BR_NAME"
ip link add $BR_NAME type bridge
ip link set $BR_NAME up

# 4. Create veth pair
ip link add $VETH_HOST type veth peer name $VETH_NS
ip link set $VETH_HOST master $BR_NAME
ip link set $VETH_HOST up

# 5. Move veth other end to namespace
ip link set $VETH_NS netns $NS_NAME
ip netns exec $NS_NAME ip addr add $NS_IP dev $VETH_NS
ip netns exec $NS_NAME ip link set $VETH_NS up

# 6. Configure host-side IP
ip addr add $HOST_IP dev $BR_NAME

# 7. Set default route
ip netns exec $NS_NAME ip route add default via $GATEWAY

# 8. Enable IP forwarding and NAT
echo 1 > /proc/sys/net/ipv4/ip_forward
iptables -t nat -A POSTROUTING -s 10.100.0.0/24 -j MASQUERADE 2>/dev/null || true

# 9. Install and start Nginx in namespace
ip netns exec $NS_NAME bash -c '
    apt-get update -qq && apt-get install -y -qq nginx 2>/dev/null || yum install -y -q nginx 2>/dev/null || apk add nginx 2>/dev/null
    echo "<h1>Hello from Network Namespace!</h1>" > /var/www/html/index.html
    nginx -g "daemon off;" &
    sleep 1
    echo "Nginx started in namespace!"
'

# 10. Test
echo ""
echo "=== Testing ==="
echo "Ping namespace from host:"
ping -c 2 10.100.0.2
echo ""
echo "Curl from host:"
curl -s http://10.100.0.2 || echo "Nginx may not be running yet"
echo ""
echo "=== Done ==="
echo "Namespace: $NS_NAME"
echo "Bridge: $NS_NAME Bridge"
echo "NS IP: $NS_IP"
```

### 6.2 Docker 方式 / Docker Method

#### 中文

Docker 容器天然使用网络命名空间做隔离。你可以直接操作容器的网络命名空间来理解其工作原理。

**查看容器的网络命名空间：**

```bash
# 运行一个容器
docker run -d --name demo --rm nginx:alpine

# 获取容器的 PID
CONTAINER_PID=$(docker inspect --format '{{.State.Pid}}' demo)

# 通过 PID 查看容器的网络命名空间
ls -la /proc/$CONTAINER_PID/ns/net

# 使用 nsenter 进入容器的网络命名空间
nsenter -t $CONTAINER_PID -n ip addr
nsenter -t $CONTAINER_PID -n ip route
nsenter -t $CONTAINER_PID -n iptables -L -n

# 在容器的命名空间中执行命令
nsenter -t $CONTAINER_PID -n ping 8.8.8.8 -c 3
```

**手动创建 Docker 风格的网络环境：**

```bash
#!/bin/bash
# 模拟 Docker 的桥接网络模式

# 创建网桥（类似 docker0）
ip link add docker0 type bridge
ip addr add 172.17.0.1/16 dev docker0
ip link set docker0 up

# 创建命名空间（模拟容器）
ip netns add container1

# 创建 veth pair
ip link add c1-eth0 type veth peer name c1-peer
ip link set c1-peer master docker0
ip link set c1-peer up

# 配置容器端
ip link set c1-eth0 netns container1
ip netns exec container1 ip addr add 172.17.0.2/16 dev c1-eth0
ip netns exec container1 ip link set c1-eth0 up
ip netns exec container1 ip link set lo up
ip netns exec container1 ip route add default via 172.17.0.1

# 配置 NAT
echo 1 > /proc/sys/net/ipv4/ip_forward
iptables -t nat -A POSTROUTING -s 172.17.0.0/16 ! -o docker0 -j MASQUERADE

# 测试
ip netns exec container1 ping 8.8.8.8 -c 3
```

**使用 Docker compose 隔离网络：**

```yaml
# docker-compose.yml
version: '3.8'

services:
  app1:
    image: nginx:alpine
    networks:
      - frontend
      - backend

  app2:
    image: nginx:alpine
    networks:
      - backend

  app3:
    image: alpine
    command: sleep 3600
    networks:
      - frontend

networks:
  frontend:
    driver: bridge
    ipam:
      config:
        - subnet: 10.0.1.0/24
  backend:
    driver: bridge
    ipam:
      config:
        - subnet: 10.0.2.0/24
```

#### English

Docker containers naturally use network namespaces for isolation. You can directly manipulate a container's network namespace to understand how it works.

**Viewing a Container's Network Namespace:**

```bash
# Run a container
docker run -d --name demo --rm nginx:alpine

# Get container PID
CONTAINER_PID=$(docker inspect --format '{{.State.Pid}}' demo)

# View container's network namespace
ls -la /proc/$CONTAINER_PID/ns/net

# Enter container's network namespace with nsenter
nsenter -t $CONTAINER_PID -n ip addr
nsenter -t $CONTAINER_PID -n ip route
nsenter -t $CONTAINER_PID -n iptables -L -n

# Execute commands in container's namespace
nsenter -t $CONTAINER_PID -n ping 8.8.8.8 -c 3
```

---

## 7. 配置示例 / Configuration Examples

### 中文

#### 示例 1：多租户隔离环境

| 租户 | 命名空间 | 子网 | VLAN |
|------|---------|------|------|
| Tenant A | tenant-a | 10.10.1.0/24 | 100 |
| Tenant B | tenant-b | 10.10.2.0/24 | 200 |
| Tenant C | tenant-c | 10.10.3.0/24 | 300 |

```bash
# 创建隔离的租户环境
for tenant in a b c; do
    NS="tenant-$tenant"
    BR="br-tenant-$tenant"
    VLAN_ID=$([ "$tenant" = "a" ] && echo "100" || [ "$tenant" = "b" ] && echo "200" || echo "300")
    SUBNET="10.10.$([ "$tenant" = "a" ] && echo "1" || [ "$tenant" = "b" ] && echo "2" || echo "3")"

    # 创建命名空间
    ip netns add $NS

    # 创建网桥
    ip link add $BR type bridge
    ip link set $BR up

    # 创建 veth pair 并连接
    ip link add veth-$NS-host type veth peer name veth-$NS-ns
    ip link set veth-$NS-host master $BR
    ip link set veth-$NS-host up
    ip link set veth-$NS-ns netns $NS

    # 配置 IP
    ip addr add ${SUBNET}.1/24 dev $BR
    ip netns exec $NS ip addr add ${SUBNET}.2/24 dev veth-$NS-ns
    ip netns exec $NS ip link set veth-$NS-ns up
    ip netns exec $NS ip link set lo up
    ip netns exec $NS ip route add default via ${SUBNET}.1
done
```

#### 示例 2：VPN 隧道网络

```bash
# 创建 WireGuard 接口到独立命名空间
ip netns add wg-ns

# 启动 WireGuard（在命名空间中）
ip netns exec wg-ns bash -c '
    wg-quick up wg0
    ip route add default via 10.0.0.1
'

# 所有流量经过 WireGuard 隧道
ip netns exec wg-ns curl --interface wg0 https://ifconfig.me
```

#### 示例 3：网络模拟 — 限制带宽和延迟

```bash
# 在命名空间中设置流量控制
ip netns add test-ns

# 连接命名空间
ip link add veth-test type veth peer name veth-peer
ip link set veth-peer netns test-ns
ip addr add 10.200.0.1/24 dev veth-test
ip link set veth-test up
ip netns exec test-ns ip addr add 10.200.0.2/24 dev veth-peer
ip netns exec test-ns ip link set veth-peer up

# 在宿主机端设置限速
tc qdisc add dev veth-test root handle 1: htb default 30
tc class add dev veth-test parent 1: classid 1:1 htb rate 1mbit
tc class add dev veth-test parent 1:1 classid 1:10 htb rate 512kbit
tc class add dev veth-test parent 1:1 classid 1:20 htb rate 512kbit

# 添加延迟
tc qdisc add dev veth-test parent 1:10 handle 10: netem delay 100ms 20ms
tc qdisc add dev veth-test parent 1:20 handle 20: netem delay 200ms 50ms

# 从命名空间测试
ip netns exec test-ns ping 10.200.0.1 -c 5
```

### English

#### Example 1: Multi-Tenant Isolation Environment

| Tenant | Namespace | Subnet | VLAN |
|--------|----------|--------|------|
| Tenant A | tenant-a | 10.10.1.0/24 | 100 |
| Tenant B | tenant-b | 10.10.2.0/24 | 200 |
| Tenant C | tenant-c | 10.10.3.0/24 | 300 |

#### Example 2: VPN Tunnel Network

```bash
# Create WireGuard interface in isolated namespace
ip netns add wg-ns

# Start WireGuard (inside namespace)
ip netns exec wg-ns bash -c '
    wg-quick up wg0
    ip route add default via 10.0.0.1
'

# All traffic goes through WireGuard tunnel
ip netns exec wg-ns curl --interface wg0 https://ifconfig.me
```

#### Example 3: Network Simulation — Bandwidth and Latency Limitation

```bash
# Setup traffic control in namespace
ip netns add test-ns

# Connect namespace
ip link add veth-test type veth peer name veth-peer
ip link set veth-peer netns test-ns
ip addr add 10.200.0.1/24 dev veth-test
ip link set veth-test up
ip netns exec test-ns ip addr add 10.200.0.2/24 dev veth-peer
ip netns exec test-ns ip link set veth-peer up

# Set rate limiting on host side
tc qdisc add dev veth-test root handle 1: htb default 30
tc class add dev veth-test parent 1: classid 1:1 htb rate 1mbit
tc class add dev veth-test parent 1:1 classid 1:10 htb rate 512kbit
tc class add dev veth-test parent 1:1 classid 1:20 htb rate 512kbit

# Add latency
tc qdisc add dev veth-test parent 1:10 handle 10: netem delay 100ms 20ms
tc qdisc add dev veth-test parent 1:20 handle 20: netem delay 200ms 50ms

# Test from namespace
ip netns exec test-ns ping 10.200.0.1 -c 5
```

---

## 8. 常用命令 / Common Commands

### 中文

| 命令 | 说明 |
|------|------|
| `ip netns add <name>` | 创建网络命名空间 |
| `ip netns delete <name>` | 删除网络命名空间 |
| `ip netns list` | 列出所有网络命名空间 |
| `ip netns exec <name> <cmd>` | 在命名空间中执行命令 |
| `ip netns exec <name> bash` | 进入命名空间的交互 shell |
| `ip link add veth0 type veth peer name veth1` | 创建 veth pair |
| `ip link set veth0 netns <name>` | 将虚拟网卡移入命名空间 |
| `ip link add br0 type bridge` | 创建 Linux 网桥 |
| `ip link set eth0 master br0` | 将接口添加到网桥 |
| `iptables -t nat -A POSTROUTING -s <subnet> -j MASQUERADE` | 设置 NAT |
| `nsenter -t <PID> -n <cmd>` | 进入指定 PID 的命名空间 |
| `lsns -t net` | 列出所有网络命名空间（含 PID） |
| `ls -la /proc/<PID>/ns/net` | 查看进程的网络命名空间 |
| `unshare -n <cmd>` | 在新命名空间中运行命令 |
| `ip netns pids <name>` | 查看命名空间中运行的进程 PID |
| `ip netns identify <PID>` | 查看进程所在的命名空间名称 |

### English

| Command | Description |
|---------|-------------|
| `ip netns add <name>` | Create a network namespace |
| `ip netns delete <name>` | Delete a network namespace |
| `ip netns list` | List all network namespaces |
| `ip netns exec <name> <cmd>` | Execute command in namespace |
| `ip netns exec <name> bash` | Enter interactive shell in namespace |
| `ip link add veth0 type veth peer name veth1` | Create a veth pair |
| `ip link set veth0 netns <name>` | Move veth interface into namespace |
| `ip link add br0 type bridge` | Create a Linux bridge |
| `ip link set eth0 master br0` | Add interface to bridge |
| `iptables -t nat -A POSTROUTING -s <subnet> -j MASQUERADE` | Set up NAT |
| `nsenter -t <PID> -n <cmd>` | Enter namespace of a given PID |
| `lsns -t net` | List all network namespaces (with PIDs) |
| `ls -la /proc/<PID>/ns/net` | View process's network namespace |
| `unshare -n <cmd>` | Run command in a new namespace |
| `ip netns pids <name>` | Show PIDs of processes in namespace |
| `ip netns identify <PID>` | Identify namespace name of a PID |

---

## 9. 常见问题 / FAQ

### 中文

#### Q1: 为什么创建 veth pair 后无法 ping 通对方？

**可能原因和解决方案：**

| 原因 | 解决方案 |
|------|---------|
| 接口未启用 | `ip link set <interface> up` |
| IP 地址不在同一子网 | 检查并配置正确的子网掩码 |
| 防火墙规则阻挡 | `iptables -F` 临时清空规则测试 |
| veth 端在同一个命名空间中 | 确认两端在不同命名空间 |
| 回环接口未启用 | `ip link set lo up` |

#### Q2: 命名空间中的进程如何访问外部网络？

需要配置 NAT（网络地址转换）。在根命名空间设置：
```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
iptables -t nat -A POSTROUTING -s <namespace_subnet> -j MASQUERADE
```
并在命名空间中设置默认路由指向宿主机。

#### Q3: 如何持久化网络命名空间配置？

网络命名空间默认是临时的，重启后丢失。持久化的方式：
- 使用 systemd 服务在启动时创建
- 将配置写入脚本，通过 rc.local 或 systemd 执行
- 使用 Docker / Podman 等容器运行时管理

#### Q4: Docker 容器和网络命名空间有什么关系？

每个 Docker 容器默认拥有自己独立的网络命名空间。Docker 在创建容器时自动创建命名空间，并通过 veth pair 连接容器的命名空间到宿主机的 docker0 网桥。

#### Q5: 如何限制命名空间的网络带宽？

使用 `tc` (traffic control) 工具：
```bash
tc qdisc add dev vethX root handle 1: htb default 30
tc class add dev vethX parent 1: classid 1:1 htb rate 10mbit
```

#### Q6: 为什么 `ip netns list` 看不到我创建的命名空间？

可能的原因：
- 权限不够，需要使用 root
- `/var/run/netns/` 目录不存在或不可访问
- 命名空间已被删除

#### Q7: 如何让两个不同主机的命名空间通信？

使用 VXLAN、GRE 或 WireGuard 等隧道技术将命名空间内的流量封装并通过物理网络传输。

### English

#### Q1: Why can't I ping between veth pair endpoints?

**Possible causes and solutions:**

| Cause | Solution |
|-------|----------|
| Interface not up | `ip link set <interface> up` |
| IPs not in same subnet | Check and configure correct subnet mask |
| Firewall blocking | `iptables -F` to temporarily clear rules |
| Both veth ends in same namespace | Ensure ends are in different namespaces |
| Loopback not up | `ip link set lo up` |

#### Q2: How can processes in a namespace access external networks?

Configure NAT in the root namespace:
```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
iptables -t nat -A POSTROUTING -s <namespace_subnet> -j MASQUERADE
```
And set the default route in the namespace pointing to the host.

#### Q3: How to persist network namespace configurations?

Network namespaces are temporary by default and lost on reboot. Persist them by:
- Using systemd services to create them at boot
- Writing configuration in scripts executed via rc.local or systemd
- Using container runtimes like Docker/Podman for lifecycle management

#### Q4: How are Docker containers related to network namespaces?

Each Docker container has its own independent network namespace by default. Docker automatically creates the namespace when creating a container and connects it to the docker0 bridge via veth pairs.

#### Q5: How to limit network bandwidth in a namespace?

Use the `tc` (traffic control) tool:
```bash
tc qdisc add dev vethX root handle 1: htb default 30
tc class add dev vethX parent 1: classid 1:1 htb rate 10mbit
```

#### Q6: Why doesn't `ip netns list` show my created namespace?

Possible causes:
- Insufficient permissions, need root
- `/var/run/netns/` directory missing or inaccessible
- Namespace has been deleted

#### Q7: How to make namespaces on different hosts communicate?

Use tunneling technologies like VXLAN, GRE, or WireGuard to encapsulate namespace traffic and transport it over the physical network.

---

## 10. 进阶技巧 / Advanced Tips

### 中文

#### 技巧 1：使用 unshare 创建匿名命名空间

```bash
# 创建匿名命名空间并立即运行命令
unshare -n ping 8.8.8.8
# 这个命名空间没有名称，只能通过 PID 访问

# 获取这个匿名命名空间的 PID
echo $$
```

#### 技巧 2：将物理网卡直接分配给命名空间

```bash
# 将物理网卡 eth1 直接分配给 ns1（需要先 down）
ip link set eth1 down
ip link set eth1 netns ns1
ip netns exec ns1 ip addr add 192.168.1.100/24 dev eth1
ip netns exec ns1 ip link set eth1 up
```

#### 技巧 3：使用 macvlan/ipvlan

```bash
# 在物理网卡上创建 macvlan 并将其分配到命名空间
ip link add macvlan0 link eth0 type macvlan mode bridge
ip link set macvlan0 netns ns1
ip netns exec ns1 ip addr add 192.168.1.200/24 dev macvlan0
ip netns exec ns1 ip link set macvlan0 up
```

#### 技巧 4：监控命名空间网络流量

```bash
# 在宿主机关联命名空间的 veth 设备
# 找到 veth peer 的另一端
ip netns exec ns1 ethtool -S veth-ns | grep peer
# 或者用 tcpdump 在宿主机的 veth 端抓包
tcpdump -i veth-host -n
```

#### 技巧 5：systemd 管理网络命名空间服务

```ini
# /etc/systemd/system/netns-myapp.service
[Unit]
Description=My App in Network Namespace
After=network.target

[Service]
Type=simple
ExecStartPre=/bin/sh -c 'ip netns add myapp-ns || true'
ExecStartPre=/bin/sh -c 'ip link add veth-host type veth peer name veth-ns'
ExecStartPre=/bin/sh -c 'ip link set veth-ns netns myapp-ns'
ExecStartPre=/bin/sh -c 'ip addr add 10.0.0.1/24 dev veth-host && ip link set veth-host up'
ExecStartPre=/bin/sh -c 'ip netns exec myapp-ns ip addr add 10.0.0.2/24 dev veth-ns'
ExecStartPre=/bin/sh -c 'ip netns exec myapp-ns ip link set veth-ns up && ip link set lo up'
ExecStart=/usr/bin/ip netns exec myapp-ns /usr/bin/myapp
ExecStopPost=/bin/sh -c 'ip netns del myapp-ns || true'
ExecStopPost=/bin/sh -c 'ip link del veth-host || true'
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### English

#### Tip 1: Anonymous Namespace with unshare

```bash
# Create an anonymous namespace and run a command immediately
unshare -n ping 8.8.8.8
# This namespace has no name, access it only via PID

# Get the PID of this anonymous namespace
echo $$
```

#### Tip 2: Assign Physical NIC Directly to Namespace

```bash
# Assign physical eth1 directly to ns1 (must be down first)
ip link set eth1 down
ip link set eth1 netns ns1
ip netns exec ns1 ip addr add 192.168.1.100/24 dev eth1
ip netns exec ns1 ip link set eth1 up
```

#### Tip 3: Using macvlan/ipvlan

```bash
# Create macvlan on physical NIC and assign to namespace
ip link add macvlan0 link eth0 type macvlan mode bridge
ip link set macvlan0 netns ns1
ip netns exec ns1 ip addr add 192.168.1.200/24 dev macvlan0
ip netns exec ns1 ip link set macvlan0 up
```

#### Tip 4: Monitor Namespace Network Traffic

```bash
# On the host, inspect namespace's veth peer
ip netns exec ns1 ethtool -S veth-ns | grep peer
# Or capture packets on the host's veth end
tcpdump -i veth-host -n
```

#### Tip 5: systemd Managed Network Namespace Service

```ini
# /etc/systemd/system/netns-myapp.service
[Unit]
Description=My App in Network Namespace
After=network.target

[Service]
Type=simple
ExecStartPre=/bin/sh -c 'ip netns add myapp-ns || true'
ExecStartPre=/bin/sh -c 'ip link add veth-host type veth peer name veth-ns'
ExecStartPre=/bin/sh -c 'ip link set veth-ns netns myapp-ns'
ExecStartPre=/bin/sh -c 'ip addr add 10.0.0.1/24 dev veth-host && ip link set veth-host up'
ExecStartPre=/bin/sh -c 'ip netns exec myapp-ns ip addr add 10.0.0.2/24 dev veth-ns'
ExecStartPre=/bin/sh -c 'ip netns exec myapp-ns ip link set veth-ns up && ip link set lo up'
ExecStart=/usr/bin/ip netns exec myapp-ns /usr/bin/myapp
ExecStopPost=/bin/sh -c 'ip netns del myapp-ns || true'
ExecStopPost=/bin/sh -c 'ip link del veth-host || true'
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

---

## 11. 参考资源 / References

### 中文

- Linux 官方文档: [network_namespaces(7)](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)
- ip-netns 命令手册: [ip-netns(8)](https://man7.org/linux/man-pages/man8/ip-netns.8.html)
- Linux 网桥文档: [Linux Bridge](https://wiki.linuxfoundation.org/networking/bridge)
- Docker 网络文档: [Docker Network Overview](https://docs.docker.com/network/)
- 网络命名空间深入指南: [Linux Network Namespace Deep Dive](https://blogs.igalia.com/dpino/2016/04/10/network-namespaces/)

### English

- Linux Manual: [network_namespaces(7)](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)
- ip-netns Manual: [ip-netns(8)](https://man7.org/linux/man-pages/man8/ip-netns.8.html)
- Linux Bridge Documentation: [Linux Bridge](https://wiki.linuxfoundation.org/networking/bridge)
- Docker Network Overview: [Docker Network Overview](https://docs.docker.com/network/)
- Linux Network Namespace Deep Dive: [Linux Network Namespace Deep Dive](https://blogs.igalia.com/dpino/2016/04/10/network-namespaces/)

---

## ☕ 支持 / Support

如果这个教程对你有帮助，欢迎请我喝杯咖啡：

**USDT (TRC20)**
```
TVbQerV1SF4MXB1JCcAzQxarewHwEPYTKm
```
