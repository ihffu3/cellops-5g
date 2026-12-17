# When the client exits during a restart

[English overview](../README.md) · [中文概览](../README_CN.md)

A simplified sequence from a lab recovery test. The labels represent roles, with no site identifiers or operational settings.

```mermaid
sequenceDiagram
    participant A as Desktop client
    participant S as Operation record
    participant B as Base station
    participant R as New client
    A->>S: Save snapshot and pending action
    A->>B: Request one controlled restart
    B-->>A: Accepted
    A->>S: Record acknowledgement
    Note over A: Client exits
    R->>S: Load last acknowledged state
    loop Observe until state changes
        R->>B: Check management and read back configuration
        B-->>R: Reachable
    end
    Note over R: N2 still pending
    R->>R: Check N2 and SCTP state
    Note over R: Service test remains separate
```

## Reading the evidence

| Observation | What it establishes | Still unknown |
| --- | --- | --- |
| Device acknowledged the operation | The command was accepted | Whether boot and configuration have completed |
| Management is reachable and parameters match | The expected settings can be read back | Whether the gNB has reconnected to the core |
| N2 signalling is available | The control connection has recovered | Whether the intended UE can register and use data |
| A UE establishes a session and passes data | The tested data path works for that UE | Voice service, other subscribers and sustained load |

## 客户端重开后，先查哪一步

1. 查事务记录。设备已经确认接收重启请求时，新进程接续监测，避免重复重启。
2. 查管理面和参数回读。管理入口可用时，逐项比对目标值，仍保留 N2 待核验状态。
3. 查基站与核心网连接。确认 SCTP 关联与 N2 信令状态后，再安排终端注册、会话建立和数据业务验证。
4. 单独记录各项结果。数据业务验证通过的范围仅限所测终端和链路，语音业务需要另外验证。

If the acknowledgement itself was lost, the operation remains uncertain. Reconcile the device state before deciding whether a retry is appropriate.
