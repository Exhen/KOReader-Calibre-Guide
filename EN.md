# KOReader and Calibre Integration Guide

Using Calibre and KOReader together, you can download books to KOReader over the network and keep reading progress and notes in sync across devices.

## What you get

- Download books to KOReader remotely without sideloading from another device
- Sync reading progress and notes across multiple KOReader devices

![OPDS overview](assets/0_0_OPDS示意图.png)

![Remote library and progress sync](assets/0_2_远程书库与进度同步示意.png)

![KOReader and Calibre working together](assets/0_1_KOReader与Calibre联动效果.png)

## Feature overview

- Use Calibre’s built-in OPDS catalog for remote downloads in KOReader
- Deploy a sync server with the Calibre **KOReader Sync Server** plugin
- Sync progress and notes with the **KOSync Plus** plugin in KOReader

## Prerequisites

- A maintained Calibre library with an **ISBN** field
- A machine or server that can run Calibre continuously, ideally reachable from the internet
  - Without public access, downloads and sync work only on your local network

## Remote downloads with Calibre’s OPDS (Web Content Server)

### Step 1. Turn on “Sharing over the net” (Calibre Content Server)

1. In Calibre, open **Preferences** → **Sharing over the net** (通过网络共享).

   ![Sharing over the net in Preferences](assets/1_1_通过网络共享设置.png)

2. Set the port, username, and password.

   ![Port and user settings](assets/1_2_端口与用户配置.png)

   ![Authentication options](assets/1_3_认证相关选项.png)

3. Start the server.

### Step 2. Add an OPDS catalog in KOReader

1. In KOReader, tap the top bar, tap the 🔍 icon, and choose **`OPDS 书目`** (you may need to flip to another page if you do not see it).

   ![Search and OPDS catalogs](assets/2_1_KOReader搜索与OPDS书目.png)

2. Open the top-left menu and choose **`添加书目`** (Add catalog).

   ![Add OPDS catalog](assets/2_2_添加OPDS书目.png)

3. Enter your Calibre host URL (including port), username, and password.

   ![OPDS server URL and credentials](assets/2_3_OPDS服务器地址与凭据.png)

4. Enjoy!

   ![OPDS catalog list](assets/2_4_OPDS书目列表.png)

## Install and configure Calibre KOReader Sync Server

### Step 1. Install the plugin

1. [Download the plugin](https://github.com/Exhen/Calibre-KOReader-Sync-Server/releases/latest/download/calibre_koreader_sync_plugin.zip)
2. In Calibre: **Preferences** → **Plugins** → **Load plugin from file**.

   ![Load plugin from file](assets/3_1_Calibre从文件加载插件.png)

### Step 2. Configure the plugin

1. After installation, restart Calibre. You should see the plugin on the toolbar. If not, add it under **Preferences** → **Toolbars & menus** → **Main toolbar**.

   ![Sync server plugin on the toolbar](assets/3_2_主工具栏同步服务插件.png)

2. Click the plugin’s drop-down arrow, choose **`插件设置`** (Plugin settings), and configure as below.

   ![Listen port and field mapping](assets/3_3_同步插件监听端口与字段映射.png)

3. Option reference (bold items matter most):

   - **Server listen port**: choose any free port; it **must not** be the same as your OPDS / Content Server port.
   - **Bind IP**: leave unchanged unless you know you need to change it.
   - **URL path prefix**: leave unchanged unless you know you need to change it.
   - **Allow new user registration**: lets users sign up from KOReader; usually off.
   - **Return random device_id**: rarely needed.
   - **Field mapping**: defines where progress data is stored—**use “auto-create” from the drop-down for all fields if possible.**
     - **document**: unique key for each book.<details><summary>Expand / collapse details</summary>

       Sync uses the MD5 of the ISBN as the key. A **Composite** column can compute that MD5 automatically. You may use title, file name, etc., instead, but you must keep that value identical in Calibre and on KOReader.

       </details>
     - **progress**: KOReader’s text position / locator string
     - **percentage**: decimal progress <details><summary>Expand / collapse details</summary>

       In column management, set the display template to `{:.1%}` for a percentage view.

       </details>
     - **device**: KOReader device name
     - **device_id**: KOReader device ID
     - **timestamp**: last read time
     - **is_finished**: finished or not (yes / no)
     - **reading_status**: e.g. Reading / Read
   - **Finished threshold**: sometimes “finished” progress is still 99.9%; tune this to treat a book as finished.
   - **User management**: usernames and passwords for sync

4. Start and verify

   - Start the service from the plugin icon; from the same menu, run **`健康检查`** (Health check) to confirm it is running.

## Install and configure KOReader KOSync (Plus)

> **Note**
>
> The stock **KOSync** plugin (Chinese UI label: **进度同步**, “Progress sync”) does **not** support ISBN-based matching.
>
> If you do not need ISBN matching, the built-in plugin is enough; otherwise install the modified **KOSync Plus** plugin.

### Step 1. Install the plugin

1. [Download the plugin](https://github.com/Exhen/kosync_plus.koplugin/archive/refs/heads/main.zip)
2. Unzip so the folder is named exactly `kosync_plus.koplugin` (remove a `-main` suffix if GitHub added one).
3. Copy the `kosync_plus.koplugin` folder into KOReader’s `plugins` directory.

### Step 2. Configure the plugin

1. In KOReader, tap the top bar, tap 🔧, then **`更多工具`** → **`插件管理`** (flip pages if you do not see it).

2. Disable **「进度同步」** (Progress sync), enable **「进度同步 PLUS」** (may appear as **Progress Sync PLUS**).

   ![Plugin manager: Progress Sync PLUS](assets/4_1_KOReader插件管理进度同步PLUS.png)

3. Open any book.

4. Tap 🔧 again and open **`进度同步 PLUS`** (or **Progress Sync PLUS**).

5. Choose **`自定义同步服务器`** (Custom sync server) and enter your Calibre machine’s URL (with port).

   ![Custom sync server URL](assets/4_2_KOReader自定义同步服务器地址.png)

6. Set a device / host display name, e.g. `My Pocket Reader`.

7. Register or sign in with your username and password.

   ![Sync account sign-in](assets/4_3_KOReader同步账户登录.png)

8. Push or pull progress and notes as needed.

9. You can inspect progress or notes in Calibre.

   ![Calibre library: reading progress column](assets/4_4_Calibre书库阅读进度列.png)

   ![KOReader notes detail](assets/4_5_KOReader笔记详情.png)

   ![Calibre notes detail](assets/4_6_Calibre笔记详情.png)

10. Enjoy!

    ![Sync flow complete](assets/4_7_KOReader同步完成界面.png)
