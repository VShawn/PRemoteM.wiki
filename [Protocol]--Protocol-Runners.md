- [English](#English) 
- [简体中文](#简体中文)
- [Known runners](#Known-runners)


<p align="center">
    <img src="https://user-images.githubusercontent.com/10143738/143996440-1ca72471-278d-44b4-8b99-cbcc7b54da58.png" width="400"/>
</p>

# English

## What is Protocol Runner

We need some tolls to open the remote sessions, these tools we call the `Protocol Runner`.

Currently, PRemoteM offering some built-in runner for all of the supported protocols:

- RDP Runner based on [Remote Desktop ActiveX control](https://docs.microsoft.com/en-us/windows/win32/termserv/remote-desktop-activex-control)
- SSH Runner is [KiTTY](http://www.9bis.net/kitty/#!index.md),
- VNC Runner based on [VNCSharp](https://github.com/humphd/VncSharp)
- SFTP Runner based on [SSH.NET](https://github.com/sshnet/SSH.NET)
- FTP Runner based on [FluentFTP](https://github.com/robinrodricks/FluentFTP) 

Of course, you can also customize the initiator for some protocol

## Customize your runner

PRemoteM supports custom external `runner`, as long as the external program supports passing parameters through command line or environment variables, you can start them with PRemoteM.

***

### WinSCP

To demonstrate, here we add WinSCP as a SFTP runner.

> WinSCP is a free SFTP, SCP, Amazon S3, WebDAV, and FTP client for Windows, it can open new session through command line.
``` 
winscp.exe sftp://username:password@example.com:22/
winscp.exe ftps://username:password@ftp.example.com/
```

1. First you have to install WinSCP on your computer;

2. In the setting page of PRemoteM，click `Protocol` -> `SFTP` -> `＋`, and input the name of your new Runner;

![image](https://user-images.githubusercontent.com/10143738/143556878-7fb2e6fa-8ed9-47a9-8801-ac2f7883f64e.png)

![image](https://user-images.githubusercontent.com/10143738/143557534-561371a4-a1a8-487b-abf0-448454bcc6ff.png)

3. Click `select` button, select WinSCP.exe path

4. Click `i` button, the Macros will be prompted.

![image](https://user-images.githubusercontent.com/10143738/143556693-2d77080d-1d0e-4b22-a21f-74dc5a77831d.png)

5. Set CMD parameter

since the demo is `sftp://username:password@example.com:22/`

then we set parameter to `sftp://%PRM_USERNAME%:%PRM_PASSWORD%@%PRM_HOSTNAME%:%PRM_PORT%` 

6. Change the default Runner to WinSCP

![image](https://user-images.githubusercontent.com/10143738/141077060-2cbf0449-385d-4ae7-89b5-5ffa5fd76b91.png)

7. Then all the SFTP session will be opened by WinSCP

![image](https://user-images.githubusercontent.com/10143738/141077700-8ff4d6b4-3d80-4a31-8429-d5d198d53e2d.png)


# 简体中文

## 什么是 Protocol Runner

启动会话时我们需要一个工具来将配置转化为会话，这个工具我们称之为 `Protocol Runner`。

例如目前 PRemoteM 内置了许多 `Protocol Runner`

- RDP 的 Runner 基于 [Remote Desktop ActiveX control](https://docs.microsoft.com/en-us/windows/win32/termserv/remote-desktop-activex-control) 开发
- SSH 的 Runner 是 [KiTTY](http://www.9bis.net/kitty/#!index.md),
- VNC 的 Runner 基于 [VNCSharp](https://github.com/humphd/VncSharp) 开发
- SFTP 的 Runner 基于 [SSH.NET](https://github.com/sshnet/SSH.NET) 开发
- FTP 的 Runner 基于 [FluentFTP](https://github.com/robinrodricks/FluentFTP) 开发...

当然你也可以为某些协议自定义启动器

## 定制启动器

现在，PRemoteM 支持自定义外部 `Runner`，只要外部程序支持通过命令行或环境变量传递参数，你就可以用 PRemoteM 来启动它们。

例如 SSH 协议中，PuTTY 可以通过命令 "putty.exe username@192.168.1.100 -pw mypassword"，启动一个 SSH 会话，因此 PuTTY 可以作为 PRemoteM 的外置 Runner。

***

### WinSCP

为演示如何定制自己的 Runner，我们将添加 WinSCP 作为 sftp 的 Runner


> WinSCP 是一款开源图形化 SFTP 客户端，支持通过命令行开启会话
``` 
winscp.exe sftp://username:password@example.com:22/
winscp.exe ftps://username:password@ftp.example.com/
```

1. 首先在你的电脑上安装 WinSCP 软件；

2. 打开 PRemoteM 的设置界面，依次选择`协议` -> “SFTP” -> "＋"，并输入 Runner 名称；

![image](https://user-images.githubusercontent.com/10143738/141071918-6c8ce283-f6c0-4c47-80d8-9f853707283a.png)


3. 点击 “选择” 按钮，选择 WinSCP.exe 的程序路径

4. 点击 “i” 按钮，查看弹出的全局变量名称

![image](https://user-images.githubusercontent.com/10143738/141076456-881ffe90-3b29-45c9-b83c-355df73fc1a8.png)

5. 将 WinSCP 命令行参数中对应的项目改为全局变量

即 `sftp://username:password@example.com:22/` 改为 `sftp://%PRM_USERNAME%:%PRM_PASSWORD%@%PRM_HOSTNAME%:%PRM_PORT%` 

6. 将命令参数填入输入框，然后在顶部下拉栏中把默认 Runner 改为 WinSCP 即可。

![image](https://user-images.githubusercontent.com/10143738/143555985-c00658d8-c570-4486-8ad1-09d692986b16.png)

7. 之后 SFTP 将通过 WinSCP 程序启动

![image](https://user-images.githubusercontent.com/10143738/141077700-8ff4d6b4-3d80-4a31-8429-d5d198d53e2d.png)


# Known runners

here are some supported runner we found:


| APP           | Type | Arguments                                                                                                                      |
| ------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------ |
| WinSCP        | SFTP | sftp://%PRM_USER_NAME%:%PRM_PASSWORD%@%PRM_ADDRESS%:%PRM_PORT%                                                                 |
| FileZilla FTP | SFTP | sftp://%PRM_USERNAME%:%PRM_PASSWORD%@%PRM_HOSTNAME%                                                                            |
| FileZilla FTP | FTP  | ftp://%PRM_USERNAME%:%PRM_PASSWORD%@%PRM_HOSTNAME%                                                                             |
| Kitty         | SSH  | -ssh %PRM_HOSTNAME% -P %PRM_PORT% -l %PRM_USER_NAME% -pw %PRM_PASSWORD% -%PRM_SSH_VERSION% -cmd ""%PRM_STARTUP_AUTO_COMMAND%"" |
| TightVNC      | VNC  | %PRM_HOSTNAME%::%PRM_PORT% -password=%PRM_PASSWORD% -scale=auto                                                                |
| UltraVNC      | VNC  | %PRM_HOSTNAME%:%PRM_PORT% -password %PRM_PASSWORD%                                                                             |