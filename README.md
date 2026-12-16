# AmazonListingTool

面向 Amazon 卖家的 Windows 桌面工具：AI Listing 文案、POD 批量处理、模板字段识别、父子变体配置与 Excel 上架表导出。

**本仓库仅发布 EXE 下载、操作说明和界面截图，不提供项目源码、配置文件、卡密或 API Key。**

## 下载

[下载 Windows EXE](https://github.com/wengdajie/AmazonListingTool/releases/download/v1.4.0/AmazonListingTool.exe) · [版本发布页](https://github.com/wengdajie/AmazonListingTool/releases/tag/v1.4.0)

- 版本：1.4.0，构建日期 2026-12-16。
- 1.4.0 正式版使用原生编译的授权模块，不包含 PyArmor 试用运行时。授权验证仍需有效卡密；公开下载不等于免费或永久授权。
- 适用于 Windows 桌面环境；使用内置 WebView，需要 Microsoft Edge WebView2 Runtime。
- EXE SHA-256：`749877BEB647FACFD662DFEFFCFEC1C684239C2ACFC7F35C2B21FE7DA0203B5F`。

## 1.4.0 更新

- 左侧六步导航可以收起。按链接核对文案，导出前可直接跳转到待处理项。
- 同一产品可以共用首个文件夹的规格。不同产品可以各自识别全图，或只识别主图。
- 支持核对图片标注，按链接回填商品与包装的长、宽、高及重量。
- 单个独立链接无需型号表。选择对应模式后填写卖家 SKU，再按模板补齐其余必填属性。

已安装旧版的用户可以打开“设置 → 版本与更新 → 检查 GitHub 更新”。更新前请先保存工作。

## 快速开始

1. 下载 `AmazonListingTool.exe`，放入可写入的本地目录，双击启动。
2. 在激活窗口输入有效卡密，完成联网验证。
3. 打开右上角“设置”，选择 AI 服务商，填写自己的 API Key 和模型；可测试 API 或看图能力。调用按所选服务商计费。
4. 填写站点、品牌、类目和已确认的商品资料。单品可多选图片生成文案，POD 模式选择包含各 SKU 子文件夹的总目录，按需选择识图方式并逐条确认。
5. 上传目标站点和类目的 Amazon `.xlsm/.xlsx` 模板，核对自动识别的字段和产品类型。
6. 按实际规格选择独立链接或父子变体，核对待回填的尺寸和重量，补齐必填参数与图片 URL，预览后导出。
7. 在 Seller Central 上传导出的表格，并检查处理报告。软件生成文件不代表平台已接受或商品已上架。

[完整操作手册与故障处理](docs/操作指南.md)

## 主要功能

- 生成和编辑标题、五点、描述、搜索关键词，提供中文核对内容。
- POD 按 SKU 扫描图片，支持主图识别、逐链接全图识别和同款共用规格。
- 读取模板字段、必填提示、下拉选项，配置父子变体。
- 导出前检查标题长度、搜索词 UTF-8 字节、SKU、父 SKU 和变体属性。
- 默认中转在线模型目录同步，支持多种 AI 服务商。
- R2/S3 兼容、七牛及妙手图片空间配置。
- 卡密 RSA v2 验签、本地 DPAPI 缓存、自助解绑换机。
- 内置服务隐藏 API 地址，自定义服务按需输入；GitHub 检查、校验下载、安装与重启。

## 界面截图

以下为同版本界面的实际截图，使用隔离的空配置和演示数据采集；未包含真实密钥或已激活卡密。

### 左侧导航与 POD 识图

![主界面](docs/screenshots/01-main.png)

### AI 与文案设置

![设置](docs/screenshots/02-settings.png)

### Amazon 模板导入

![模板配置](docs/screenshots/03-template-export.png)

### 单个独立链接预览

![单个独立链接预览](docs/screenshots/04-variants.png)

## 反馈

可通过 GitHub Issues 报告问题。请说明版本、操作步骤和错误提示；截图前遮盖卡密、API Key、Cookie、图床密钥与业务数据。

本工具为第三方工具，与 Amazon 官方无隶属关系。类目规则和条件必填以目标站点的最新模板及 Seller Central 处理结果为准。

### 更新与图片空间

![版本与更新](docs/screenshots/05-updates.png)

![图片空间](docs/screenshots/06-storage.png)
