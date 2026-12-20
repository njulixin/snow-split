# 雪迹 · SnowSplit

**最新版本：v0.4.2**（Android 8.0+）

- [下载签名 APK](https://github.com/njulixin/snow-split/raw/refs/heads/main/SnowSplit-v0.4.2.apk)
- [下载完整源码 ZIP](https://github.com/njulixin/snow-split/raw/refs/heads/main/SnowSplit-Source-v0.4.2.zip)
- [校验 SHA-256](https://github.com/njulixin/snow-split/blob/main/SHA256SUMS)

从 v0.3.0、v0.4.0 或 v0.4.1 可直接覆盖安装，不必卸载，保留已有滑行记录。

只保留当前版本。APK 是独立的试用版，下载后可以手动安装。已通过模拟轨迹测试，尚未在实地雪场验证。

离线滑雪记录 Android 试用版，Android 8.0 及以上。使用系统 GPS，无需账号或 Google Play Services。轨迹不上传；底图只请求当前视野的 OpenStreetMap 瓦片。

1. 安装签名 APK，首次打开可先点「看看示例」。
2. 到雪场点「开始一场滑雪」，允许精确位置，等定位成功再起滑。允许通知后，通知栏可直接打开雪迹查看本场；没有一键结束按钮。整场只在 App 内确认后手动结束。
3. 把手机装入口袋正常滑，App 由本次主动启动的定位前台服务记录。不需要每趟点按，进程被系统回收后，系统允许重启服务时会恢复原场次；如果没有自动恢复，打开 App 点「继续本场」。不会在手机开机时主动启动定位。
4. 记录中识别到一趟完成，就能在本场查看轨迹、速度和沿实际滑行路径的坡度；不用结束整场。地图支持单指平移、围绕手指双指缩放和一键回到全程。说明移至二级菜单。轨迹按本趟速度连续渐变，速度图和坡度图均可独立切换时间与累计滑行距离横轴。支持导出单趟、分趟或包含上行的全程 GPX。

首页「后台记录设置」可查看 Android 电池优化状态并跳到系统设置，提供适用于不同 Android 手机的设置关键词。设置由用户手动修改，不申请电池优化豁免权限。

## 读数与限制

- GPS 请求间隔约 1 秒，系统或收星情况可能延迟。锁屏支持通过 Android 定位前台服务实现；手机强制结束应用、关定位或后台管控仍可能中断。已经写入手机的轨迹保留；定位中断期间无法补采，恢复后不会跨中断连接路线。
- 分趟用持续下降、水平位移和运动速度确认下滑；持续上升、久停或长时间定位丢失可以结束一趟。缆车通常被排除，但短滑道、长时间横移/停留、下行缆车或高程漂移可能漏分或误分。
- 路线按 WGS84 / Web Mercator 坐标绘制。OpenStreetMap 底图需联网，无底图时轨迹仍可查看。最高速度做了短窗中值平滑；均速为路径长度除以整趟用时。平均坡度 = atan(净落差 / 水平路径长度)。坡度曲线用约 35 m 水平路径估算。横滑、回转会降低这个值，它不是雪道最大坡度或雪场定级依据。
- 真实雪场、各厂商后台限制及测量误差尚未验证；内置示例和自动测试使用模拟数据。没有代替雪场安全标志的设计。
- 轨迹保存在 App 私有目录，可在本场详情删除；GPX 必须由用户主动导出。底图请求不含原始轨迹或速度；地图服务仍可看到请求瓦片和 IP。

## 源码

用 Android Studio 打开此目录，同步 Gradle 后运行 app（compileSdk 35 / minSdk 26）。也可用 JDK、Android SDK Build Tools 35 和 ECJ 运行 `build-apk.sh`；签名材料由操作者通过环境变量提供，不在源码压缩包中。

`tests/run.sh` 检查双趟、回程、短停、定位断档、缺失海拔、速度尖峰及轨迹导出、地图拖动和捏合的坐标计算、恢复同一场次与断开缺口等逻辑。实际覆盖列表以测试输出为准。

技术参考：[OpenStreetMap 瓦片使用政策](https://operations.osmfoundation.org/policies/tiles/) · [Android 定位前台服务](https://developer.android.com/develop/background-work/services/fgs/service-types#location) · [Location API（定位精度、海拔和速度）](https://developer.android.com/reference/android/location/Location)

## 开源许可

App 源码按 [MIT](LICENSE) 开源。地图数据和底图由 [OpenStreetMap](https://www.openstreetmap.org/copyright) 提供，适用其自己的许可和使用规则。示例滑行是模拟数据，不包含个人滑行记录。
