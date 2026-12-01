# aic智慧社区国赛

智慧社区小车独立巡航迁移备份。快照来自 15 号车，日期为 2026 年 11 月 29 日，已纳入随后为 14 号车部署补做的启动兼容修复。

## 下载

[打开 GitHub Release](https://github.com/zhaoyichen9277/aic-zhihui-shequ-guosai/releases/tag/patrol-20261129)，下载 `dingjie_ws-patrol-car15-20261129.tar.gz`（约 305 MB）。下载后可用同目录的 `SHA256SUMS` 核对文件。

## 迁移包内容

- `dingjie_ws/` 内含巡检程序、内外圈航点、地图、导航控制、ROS 驱动相关文件和识别模型。
- `support/desktop/` 内含「智慧社区巡检」桌面入口。
- `support/README_迁移.md` 说明恢复、启动检查和必要时重新编译的步骤，`support/source_environment.txt` 记录源车环境。

这个快照采用独立巡检流程，省略了红外取图服务、红外温度异常任务和裁判上报。包内排除了历史巡检结果、照片和日志。本地识别结果保存在运行车辆的 `dingjie_ws/vision_runs/`。

## 在目标车恢复

1. 先备份目标车的现有工作空间。解压迁移包，将其中的 `dingjie_ws/` 恢复到 `/home/mowen/dingjie_ws`。
2. 按包内迁移说明准备 Ubuntu 20.04 x86_64、ROS Noetic、Python 3.8 依赖和中文标注字体，检查底盘、雷达、IMU、彩色相机的设备路径和权限。
3. 执行下面的启动配置检查。检查通过后，把桌面入口复制到目标车桌面，启动时在 RViz 确认实际起点和车头朝向，再按回车开始巡检。

```bash
python3 /home/mowen/dingjie_ws/vision_tools/visual_patrol/start_visual_patrol.py --check
```

14 号车已通过启动配置、传感器和识别加载检查。目标车恢复后仍需结合实际场地验证整圈路线和入库。
