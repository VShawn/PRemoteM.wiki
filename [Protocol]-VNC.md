- [English](#English)
- [简体中文](#简体中文)

由于开源版本的 VNCSharp 只支持到 3.7 的 RFB 协议，因此 PRemoteM 自带的 VNC Runner 只能适应较低版本的 VNC 会话。

若需要启动更高版本的会话，请自行修改 VNC 的 Runner.

Runner 的更换方法：https://github.com/OneRemote/PRemoteM/wiki/Protocol-Runner

参考/FYR：https://github.com/mRemoteNG/mRemoteNG/issues/2025

## Recommend runner configration

### [TightVNC](https://www.tightvnc.com/)

![image](https://user-images.githubusercontent.com/10143738/141401807-2dafc821-d002-45d9-a6b7-458d3f0bcc82.png)

parameter: `%PRM_ADDRESS%::%PRM_PORT% -password=%PRM_PASSWORD% -scale=auto`

### [UltraVNC Viewer](https://www.uvnc.com/)

![image](https://user-images.githubusercontent.com/10143738/141400009-c0f3d836-70b6-4d2d-8262-7187e72a73f3.png)

parameter: `%PRM_ADDRESS%:%PRM_PORT% -password %PRM_PASSWORD% -autoscaling`
