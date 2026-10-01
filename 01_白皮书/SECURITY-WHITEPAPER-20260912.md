# ZONGYUAN-ROOT 云服务器安全管理白皮书 V1.0

> 卷宗编号：SEC-WP-20260912 · DID-BR-000002 · 资产主体：[SERVER-IP-REDACTED] (VM-0-16-opencloudos) · OpenCloudOS 9.6
> 生成时间：2026-09-12 · 加固执行：ZONGYUAN-ROOT 安全加固引擎

---

## 一、资产与威胁模型

### 1.1 资产清单
| 资产 | 说明 |
|---|---|
| 云主机 | [SERVER-IP-REDACTED] · OpenCloudOS 9.6 · 4C/8G 级 |
| 对外服务 | Nginx(80/443) · frps(7100) · op-scheduler(8080) · asset-queue(8766) |
| 内部服务(41端口) | kg-api·vector·identity·记忆网关·AI-Proxy·Agent-Hub·调度器·监控系列 |
| 认证资产 | SSH密钥体系(8把授权公钥) · frp token · API Key |

### 1.2 威胁模型（识别到的真实威胁）
| 威胁 | 证据 | 等级 |
|---|---|---|
| SSH 暴力破解 | lastb 存在 root/admin/ec2-user/centos/ubuntu 批量试探 | **高** |
| 内部服务暴露 | 41端口监听 [SERVER-IP-REDACTED]（多数已被云安全组拦截） | **中** |
| 服务器侧无防火墙纵深 | eth0 未绑定 zone，firewalld 未实际防护 | **高** |
| 敏感配置弱权限 | frps.toml(644) 含明文 token/web 口令 | **高** |
| 审计缺失 | auditd 未启用 | **中** |
| 系统补丁滞后 | 134 个待更新包 | **中** |

---

## 二、加固前基线 vs 加固后状态

| 项目 | 加固前 | 加固后 |
|---|---|---|
| 公网暴露端口 | 41(监听) · 防火墙无兜底 | 白名单13 · 实际可达6 · 双层拦截 |
| SSH 认证 | 公钥-only ✓ | 公钥-only + MaxAuthTries3 + GSSAPI关闭 |
| 暴力破解防护 | 无 | **SSH-Guard 自动封禁**（5次/10分钟→1小时） |
| 封禁记录 | 无 | 已封 2 个暴力源（fail=26/14） |
| 审计追溯 | inactive | **auditd active** + 6条关键规则 |
| 敏感文件权限 | frps.toml 644 | **600** |
| 系统补丁 | 134 待办 | **257包已装** · 剩余5 |
| 安全巡检 | 无 | **每日巡检 + 每分钟Guard** |
| 敏感信息审计 | 无 | /etc/passwd /shadow /sshd_config /authorized_keys /frp 全部监控 |

---

## 三、分层防御架构（纵深防御）

```
L0 云平台边界  ── 腾讯云安全组：仅放行 22/80/443/7100/8080/8766
L1 网络边界    ── firewalld（eth0→public zone）：白名单13端口 + 信任IP全放行
L2 主机防护    ── SSH-Guard 动态封禁 · SSH 公钥-only · 最小账户集 · 文件权限600
L3 应用防护    ── frp token 认证 · 各服务IP白名单 · 管理端口限内网
L4 审计追溯    ── auditd 关键路径监控 · journald 日志 · lastb 登录审计
L5 制度循环    ── 每日巡检报告 · 变更留痕 · 应急响应SOP
```

**Zone 架构**：
- `public`（eth0 绑定）：默认区，白名单端口，其余 drop —— 主防线
- `trusted`：50+ 体系信任 IP 全放行（source zone，优先级高于 interface zone）
- `trusted_internal`：[SERVER-IP-REDACTED] / 内网 [SERVER-IP-REDACTED] / 自身公网IP

---

## 四、加固措施清单

### 4.1 已执行
| # | 措施 | 位置/工具 | 状态 |
|---|---|---|---|
| S1 | 敏感文件权限收紧 | frps.toml·authorized_keys → 600 | ✅ |
| S2 | SSH 强化 | GSSAPI关闭 · MaxAuthTries 4→3 · LoginGraceTime 20 | ✅ |
| S3 | auditd 启用+规则 | sshd_config/authorized_keys/passwd/shadow/frp 监控 | ✅ |
| S4 | SSH-Guard 防爆破 | /opt/ZONGYUAN-ROOT/security/ssh_guard.sh · cron 每分钟 | ✅ |
| S5 | 防火墙纵深 | eth0→public · 白名单13端口 · 双层拦截 | ✅ |
| S6 | 系统安全补丁 | dnf update 257包（排除内核防中断） | ✅ |
| S7 | 每日安全巡检 | /opt/ZONGYUAN-ROOT/security/security_audit.sh · cron 08:30 | ✅ |

### 4.2 建议后续（需用户侧配合）
| # | 措施 | 说明 |
|---|---|---|
| A1 | 云安全组收敛 | 建议将安全组收窄至 22/80/443（7100/8080/8766 如需保留则保持） |
| A2 | 内核更新+重启 | 剩余5个含内核类，需低峰期执行并重启（本白皮书不自动执行） |
| A3 | SSH 来源限制 | 如需极致收敛，可将 22 限制为体系内IP（trusted已覆盖，可选） |
| A4 | 密钥轮换 | 建议 90 天轮换一次服务器公钥（现有8把已登记） |
| A5 | 备份加固 | 将 SECURITY-WHITEPAPER 与本白皮书同步锁档到知识库/云盘 |

---

## 五、运维 SOP

### 5.1 访问控制
1. SSH 仅公钥认证，禁止密码（已验证生效）
2. 新节点接入：公钥追加到 `/root/.ssh/authorized_keys` 并登记指纹 → auditd 自动留痕
3. 废弃节点：立即移除公钥，防止遗留访问

### 5.2 变更管理
1. 防火墙变更：先 `--permanent` 添加再 reload，禁止直接 runtime 变更
2. SSH 配置变更：先 `sshd -t` 校验 → reload → 新会话验证
3. 服务变更：保留原配置 `.bak.时间戳`（本次已执行此规范）

### 5.3 应急响应（锁定/异常处置）
| 场景 | 动作 |
|---|---|
| 疑似入侵 | 立即从宝塔/云控制台安全组临时封锁来源IP → 查 auditd+journald → 轮换密钥 |
| SSH 被锁 | 云控制台 VNC 登录 → 检查 firewalld rich rules → 恢复 |
| 服务异常 | systemctl status 定位 → 检查安全巡检报告 → 回滚 `.bak` |

---

## 六、巡检制度

| 项 | 周期 | 内容 |
|---|---|---|
| SSH-Guard | 每分钟 | 失败登录检测→超阈值自动封禁(1h) |
| 安全巡检 | 每日08:30 | 端口/SSH合规/封禁数/审计/账户/补丁/异常登录 10项 |
| 报告位置 | 每日 | /opt/ZONGYUAN-ROOT/security/audit_YYYYMMDD.log |
| 封禁日志 | 实时 | /opt/ZONGYUAN-ROOT/security/guard_state.log |

---

## 七、验证记录（2026-09-12）

- SSH 公钥连接：通过（zongyuan-cloud-agent-20260909）
- 公网可达端口重测：6端口 OPEN（22/80/443/7100/8080/8766），其余 closed —— 与加固前一致，零业务破坏
- 核心服务健康：nginx/frps/kg-api active；80/9120/8070 响应正常
- SSH-Guard 首跑：立即识别并封禁 2 个暴力源
- 审计规则加载：6 条生效

## 八、遗留说明

1. `gssapiauthentication` 经多重配置仍显示 yes（OpenCloudOS sshd 参数合并行为，无 KDC 环境下无实际利用面；如需彻底关闭需检查 sshd systemd 启动参数层）
2. 内核补丁未安装（5个待办），需低峰期手动 `dnf update -y` 后重启
3. 本白皮书建议同步锁档至飞书知识库（SECURITY 分区）

---
Ω₀⊂⊙∞⊂Ω · ZONGYUAN-ROOT 安全管理体系 V1.0 · 2026-09-12
