# 如何用 Muse 部署 LibTV
# How to Deploy LibTV with Muse

在云端 Linux 服务器上用 Muse（muse.ai）部署 LibTV CLI（命令行工具，Command Line Interface），用手机浏览器完成登录，登录一次就能在云端程序化操作 LibTV 的画布和项目。

Deploy LibTV CLI on a cloud Linux server with Muse, finish login in a phone browser, and operate LibTV canvases and projects from the cloud.

## 当前版本

- CLI 版本：LibTV CLI 1.1.3
- 登录方式：方式 A，默认本地回环回调 + 手机复制回调链接 + 云端 curl 回放
- 状态：2026-11-26 已登录成功并验证通过

## 可以做什么

- 在云端用 CLI 登录 LibTV 账号，凭据写入 ~/.libtv/credentials.json
- 读取账号信息、workspace list（工作区列表）、project list（项目列表），已验证各返回 61 条
- 按 LibTV 的画布标准继续做图和视频，不用每次都开网页版

## 部署方法

1. 安装 LibTV CLI 1.1.3 到 ~/.libtv/libtv
2. 在云端运行 libtv login web，保持默认的 127.0.0.1 回调地址不要改，记下它打印的登录链接和端口
3. 在手机浏览器打开登录链接，完成登录
4. 登录后浏览器会跳到 http://127.0.0.1:端口/callback?token=...，手机上显示无法访问是正常的，复制地址栏里完整的链接
5. 在云端另一个终端执行 curl "http://127.0.0.1:端口/callback?token=..."，云端收到回调就显示登录成功，凭据写入 ~/.libtv/credentials.json
6. 验证：libtv account info、libtv workspace list、libtv project list 都能通才算完成

注意：libtv login web 默认只等 10 分钟，复制链接和 curl 回放要在 10 分钟内完成。

## 为什么不用别的路

- 网页端只允许跳转到 http://127.0.0.1 或 http://localhost 的本地回环回调，不支持公网隧道域名，换成公网地址页面不会跳转
- Plugin 换令牌被出口代理拦截返回 502，暂不走
- Access Key 入口已下架，手机号登录要过人机验证滑块，CLI 里没有单独的验证页链接

## 使用限制与数据

- 登录凭据只保存在本机 ~/.libtv/credentials.json，不要上传、不要发到公开仓库或聊天里
- 令牌原文和短信验证码不要写入任何文件
- 指南评论说 CLI 登录可能一两天就失效，失效了按上面部署方法重新登录一次
- CLI 调用不能用 0 积分畅用权益，要用权益回网页端画布手工点

## 验证

- 2026-11-26 17:05-17:08 方式 A 一次登录成功，端口 44835
- 17:10 验证通过：账号 158****8723，用户 ID 12654797，豪华版 VIP 12 个月；workspace list 和 project list 各 61 条

## 许可与项目关系

- 本项目不是 LibTV、Liblib 或 Muse 的官方产品
- LibTV、Liblib、Muse 的名称和商标归各自权利人所有
