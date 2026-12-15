# Week 8: hosting notes

## My server's log

Three lines from the terminal, and what each means:

1. ::1 - - [10/Dec/2026 19:51:22] "GET / HTTP/1.1" 200 -
   本机(::1，即 localhost)请求网站根路径 /，服务器返回 200，把 index.html 发给了浏览器。
2. ::1 - - [10/Dec/2026 19:51:22] "GET /style.css HTTP/1.1" 200 -
   浏览器解析 HTML 后发现需要样式表，请求 style.css，服务器返回 200。
3. ::1 - - [10/Dec/2026 19:51:22] "GET /script.js HTTP/1.1" 200 -
   浏览器请求 JavaScript 文件，服务器返回 200。


## Status codes I saw

| Code | when I saw it |
|---|---|
| 200 | 打开首页时，服务器成功返回 index.html、style.css、script.js |
| 404 | 访问 /products.html 时，因为这个文件在文件夹里不存在 |
| 304 | 刷新页面时，浏览器已有最新版本，直接用缓存 |

## The secret-notes test

What happened, and what it taught me:
访问 /design/ 时，服务器显示了 "Directory listing for /design/"，把文件夹里
所有文件（hosting-notes.md、users.md、wireframe 图片、xss-test.html 等）都列成
可点击的链接，我点开就能直接看到内容。

这告诉我：服务器会共享它启动的那个文件夹里的**一切**，不只是网站页面。
如果文件夹里有笔记、密码、设计稿这类不该公开的东西，任何人访问到那个路径
就能全部下载。真实网站通常会关闭目录列表功能，或者用 index.html 挡住。

## Addresses

- My laptop's IP address (on the hotspot): 10.132.254.143
- The address I typed on my phone: http://10.132.254.143:8000
- My phone's address (from the server's log): 10.132.254.20

## The visit from my phone in my log

::ffff:10.132.254.20 - - [10/Dec/2026 20:05:48] "GET / HTTP/1.1" 200 -
::ffff:10.132.254.20 - - [10/Dec/2026 20:05:48] "GET /style.css HTTP/1.1" 200 -
::ffff:10.132.254.20 - - [10/Dec/2026 20:05:48] "GET /script.js HTTP/1.1" 200 -

手机(10.132.254.20)请求首页和两个资源文件，服务器都返回 200，
店铺页面成功显示在手机上。::ffff: 前缀只是表示这是个普通 IPv4 地址。

另外还出现了几条 400 Bad Request，日志里是 \x16\x03\x01 开头的乱码。
那是 TLS 握手字节——手机浏览器尝试用 HTTPS 连接，而 Python 的
http.server 只支持明文 HTTP，看不懂加密握手，所以返回 400。

## Network tab

| Name | Status | Type |
|---|---|---|
| 10.132.254.143:8000/ | 200 | document |
| style.css | 200 | stylesheet |
| script.js | 200 | script |
| favicon.ico | 404 | other |

Remote Address: 10.132.254.143:8000

## Reflection

Why is it dangerous to start a web server in your home folder?
服务器会共享启动时所在的那个文件夹及其所有子文件夹。如果在 home 目录
(C:\Users\张善翔) 启动，那么 Documents、Downloads、Desktop、OneDrive 里的
所有私人文件——作业、照片、密码记录、聊天记录——全部会暴露在网络上。
任何人只要知道我的 IP 地址和端口 8000，就能浏览并下载这些文件。
所以启动服务器前必须先用 pwd 确认当前目录，只在网站自己的文件夹里启动。

## Step 18: where does the JavaScript run?

在手机上点 Add 时，服务器日志里没有任何新行出现，订单列表只在手机浏览器里变化。
说明服务器只负责**发送**那三个文件，之后就退场了。JavaScript 是在手机上
（浏览器里）运行的，不是在我的笔记本上运行的。
这种服务器只负责传文件、不处理业务逻辑的网站叫**静态网站**（static site）。

## Step 19: stopping the server

按 Ctrl+C 停止服务器后，手机刷新页面打不开了。
说明网站只在我的笔记本运行服务器时才存在，服务器一停，网站就消失了。
这也是为什么真正的网站需要一台 24 小时开机的服务器。