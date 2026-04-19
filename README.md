# KOReader 与 Calibre 联动指南

借助Calibre和KOReader的强大功能，实现KOReader远程下载图书，并实现多设备间的进度同步、笔记同步。

English：[EN.md](EN.md)

## 效果

- 实现 KOReader 远程下载图书，无需借助外部设备
- 实现 KOReader 多设备间的进度同步、笔记同步

![OPDS示意图](assets/0_0_OPDS示意图.png)

![远程书库与进度同步示意](assets/0_2_远程书库与进度同步示意.png)

![KOReader 与 Calibre 联动效果](assets/0_1_KOReader与Calibre联动效果.png)

## 功能清单

- 使用 Calibre 自带的 OPDS 功能远程下载图书
- 使用 Calibre KOReader Sync Server 插件部署同步服务器
- 使用 KOReader KOSync Plus 插件同步阅读进度和笔记

## 准备条件

- 一个维护好的 Calibre 书库，必须有 ISBN 字段
- 一台可长期运行 Calibre 的机器 / 服务器，最好能公网访问
  - 如果没有公网访问条件，则下载、同步只能在局域网内进行

## 使用 Calibre 自带的 OPDS 功能远程下载图书

### Step 1. 开启 Calibre 的「通过网络共享」功能（即 Calibre Web Content Server）

1. 打开 **Calibre** → **首选项** → **通过网络共享**

   ![通过网络共享设置](assets/1_1_通过网络共享设置.png)
2. 配置端口、用户名、密码

   ![端口与用户配置](assets/1_2_端口与用户配置.png)

   ![认证相关选项](assets/1_3_认证相关选项.png)
3. 启动服务器

### Step 2. 在 KOReader 中增加 OPDS 服务器配置

1. 打开 KOReader，点击顶部，点击 🔍 图标，选择 `OPDS 书目`（找不到的话有可能需要翻页）

   ![KOReader 搜索与 OPDS 书目](assets/2_1_KOReader搜索与OPDS书目.png)
2. 点击左上角，选择 `添加书目`

   ![添加 OPDS 书目](assets/2_2_添加OPDS书目.png)
3. 填写你的 Calibre 机器地址（带端口号）、用户名、密码

   ![OPDS 服务器地址与凭据](assets/2_3_OPDS服务器地址与凭据.png)
4. Enjoy!

   ![OPDS 书目列表](assets/2_4_OPDS书目列表.png)

## 安装并配置 Calibre KOReader Sync Server

### Step 1. 安装插件

1. [下载插件](https://github.com/Exhen/Calibre-KOReader-Sync-Server/releases/latest/download/calibre_koreader_sync_plugin.zip)
2. 打开 **Calibre** → **首选项** → **插件** → **从文件加载插件**

   ![Calibre 从文件加载插件](assets/3_1_Calibre从文件加载插件.png)

### Step 2. 配置插件

1. 安装成功后，重启 Calibre，应在工具栏中看到插件。如果没有，请在 **Calibre** → **首选项** → **工具栏与菜单** → **主工具栏** 中查找并配置

   ![主工具栏同步服务插件](assets/3_2_主工具栏同步服务插件.png)
2. 点击插件图标的倒三角，选择 `插件设置`，并按下图配置

   ![同步插件监听端口与字段映射](assets/3_3_同步插件监听端口与字段映射.png)
3. 配置含义（重点关注加粗项）：

   - **服务器监听端口**：自定义，但**不能**与刚才设置的 OPDS 端口相同
   - **服务器绑定 IP**：若不清楚含义，请勿修改
   - **服务路径前缀**：若不清楚含义，请勿修改
   - **允许新用户注册**：开启后可在 KOReader 上创建用户，一般用不到
   - **返回随机 device_id**：一般用不到
   - **字段映射**：用于配置进度信息存放字段，很重要。**建议全部直接使用下拉框中的「自动创建」。**
     - **document**：用于匹配图书的唯一主键。<details><summary>点击展开 / 收起详细说明</summary>

       同步使用 ISBN 的 MD5 作为唯一主键；此处可使用 Composite 字段自动计算 ISBN 的 MD5。也可改用书名、文件名等作为主键，但需自行维护该字段，并保证 KOReader 与 Calibre 中信息始终一致。

       </details>
     - **progress**：用于储存 KOReader 进度的文字定位索引
     - **percentage**：小数，存放进度 <details><summary>点击展开 / 收起详细说明</summary>

       可在列管理中将该字段显示格式设为 `{:.1%}`，以百分比展示。

       </details>
     - **device**：KOReader 的设备名
     - **device_id**：KOReader 的设备 ID
     - **timestamp**：最后阅读时间
     - **is_finished**：是否读完（是 / 否）
     - **reading_status**：阅读状态（Reading / Read）
   - **读完阈值比例**：有时全书已读完，但推送进度可能为 99.9%；可调此阈值判断是否读完
   - **用户管理**：管理用户名与密码
4. 启动并验证

   - 点击插件图标启动服务；再点击倒三角，选择 `健康检查`，测试运行状态

## 安装并配置 KOReader KOSync 插件

> **注意：**
>
> KOReader 自带的 KOSync 插件（界面中文名「进度同步」）不支持按 ISBN 匹配。
>
> 若不需要 ISBN 匹配，可使用自带 KOSync；否则请安装改写的 **KOSync Plus** 插件。

### Step 1. 安装插件

1. [下载插件](https://github.com/Exhen/kosync_plus.koplugin/archive/refs/heads/main.zip)
2. 解压并保证文件夹名为 `kosync_plus.koplugin`（如有 `-main` 后缀请去掉）
3. 将 `kosync_plus.koplugin` 文件夹放入 KOReader 的 `plugins` 目录

### Step 2. 配置插件

1. 打开 KOReader，点击顶部 🔧 图标，选择 `更多工具` → `插件管理`（找不到时可能需翻页）
2. 关闭「进度同步」插件，启用「进度同步 PLUS」（也可能显示为 Progress Sync PLUS）

   ![KOReader 插件管理进度同步 PLUS](assets/4_1_KOReader插件管理进度同步PLUS.png)
3. 打开任意一本书
4. 点击顶部 🔧 图标，选择 `进度同步 PLUS`（也可能为 Progress Sync PLUS）
5. 选择 `自定义同步服务器`，填入 Calibre 所在机器的地址（含端口号）

   ![KOReader 自定义同步服务器地址](assets/4_2_KOReader自定义同步服务器地址.png)
6. 设置主机名，例如：刘星的小天才电话手表
7. 注册 / 登录，填写用户名与密码

   ![KOReader 同步账户登录](assets/4_3_KOReader同步账户登录.png)
8. 按需选择推送 / 拉取进度或笔记
9. 在 Calibre 中可查看进度或笔记

   ![Calibre 书库阅读进度列](assets/4_4_Calibre书库阅读进度列.png)

   ![Calibre 图书同步进度详情](assets/4_5_KOReader笔记详情.png)

   ![Calibre 笔记或同步字段视图](assets/4_6_Calibre笔记详情.png)
10. Enjoy!

    ![KOReader 同步完成界面](assets/4_7_KOReader同步完成界面.png)
