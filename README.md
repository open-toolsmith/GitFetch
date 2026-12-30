# GitFetch

GitHub 仓库搜索与下载桌面工具（Windows，Python + CustomTkinter）

爱发电主页：https://ifdian.net/a/GitFetch
> 注意：本工具仅支持 Windows 10 / 11 及以上系统。

## 功能特性

### GitHub 搜索与浏览
- 搜索 GitHub 仓库
- 查看仓库简介 Description 与 Topics 标签
- 浏览仓库文件目录
- 查看仓库 Releases 与附件列表

### 下载能力
- 直连 GitHub 优先，失败自动切换镜像
- 内置 17 个免费镜像候选源，下载前真实短时测速
- 智能测速选源，优先选择响应最快的源
- 多镜像并行分摊分片下载
- 分片级动态换源：分片超时或速度明显过低时自动切源并断点续传
- 支持线程数 1–32 调节，默认 4 线程稳定模式
- 支持自动选择较优线程数
- 自适应分片大小，支持 HTTP Range 检测
- 不支持 Range 的源自动回退单线程
- 断点续传，支持暂停/继续/重试
- SHA-256 校验，确保文件完整
- 下载界面显示实时速度、线程数、当前镜像

### 在线镜像列表
- 启动时自动从项目仓库获取最新镜像列表
- 优先直连 raw，失败后使用内置镜像代理和 jsDelivr 备用地址获取
- 获取失败时自动回退到内置的 17 个镜像，不阻塞启动
- 设置页可查看镜像列表来源、更新时间，并允许手动编辑或关闭自动更新
- 请求镜像列表时不携带 GitHub Token，避免泄露

### 版本与更新
- 内置版本更新检查
- 自动读取 GitHub Releases 列表
- 明确区分正式版（Release）与测试版（Beta / Pre-release）
- 允许用户手动选择要下载的版本，不强制最新
- 下载完成后提示保存位置，可打开所在文件夹
- 不热替换正在运行的 GitFetch.exe，避免更新失败

### 其他
- 关于/官网页面，显示项目链接与创作者信息
- 创作者：GitFetch开发者（GitHub: open-toolsmith）
- 项目官网：https://github.com/open-toolsmith/GitFetch
- 保留设置页自定义镜像、线程数等配置

## 版本下载
v1.2.6购买链接：
爱发电：
https://ifdian.net/a/GitFetch
面包多：https://mbd.pub/o/bread/YZaZmJ1rZg==

v1.2.5：以做出但并未发布，预计在2026.12.31日发布

v1.2.0下载链接: https://github.com/open-toolsmith/GitFetch/releases/tag/v1.2.0

v1.1.5-Beta链接:https://github.com/open-toolsmith/GitFetch/releases/tag/v1.1.5-beta

v1.0.1下载链接：https://github.com/open-toolsmith/GitFetch/releases/tag/v1.0.1

v1.0.0下载连接：https://github.com/open-toolsmith/GitFetch/releases/tag/v1.0.0

## 说明

- 本工具为免费开源工具，“爱发电”和“面包多”用于接收赞助、支持后续维护和版本更新。
- 公共镜像由第三方提供，可用性可能变化；如遇下载失败请重试或更换镜像。
- 软件不会将 GitHub Token 发送给第三方镜像。
- 如果网络完全无法访问 GitHub API，搜索也会失败；本工具不能绕过网络封锁。
