# vmbackup + vmrestore for TerraMaster TOS

在 NAS 终端使用 vmbackup 归档 VictoriaMetrics 存储快照，并使用 vmrestore 恢复文件。上游开发者为 VictoriaMetrics，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载符合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-vmutils/releases)

```sh
vmbackup -storageDataPath=/Volume1/vm-data -snapshotName=SNAPSHOT -dst=fs:///Volume1/vm-backup
vmrestore -src=fs:///Volume1/vm-backup -storageDataPath=/Volume1/vm-restored
```

请先依上游文档创建快照，并把 SNAPSHOT 换成实际名称。建议恢复到新的空目录，再检查并使用恢复数据。

## 来源

本安装包使用已核对摘要的官方 Linux 可执行文件，并附带对应版本的上游许可。 [官方 Release](https://github.com/VictoriaMetrics/VictoriaMetrics/releases/tag/v1.157.0) · [对应版本源码](https://github.com/VictoriaMetrics/VictoriaMetrics/tree/v1.157.0)
