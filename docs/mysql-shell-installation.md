# MySQL Shell (mysqlsh) 9.4.0 - 全新安装步骤（Linux x86_64，glibc2.28）

本文档说明如何在 Linux 主机上从官方二进制包安装 MySQL Shell 9.4.0（适用于 `glibc2.28` 的 x86_64 架构），并演示如何用 `mysqlsh` 连接 MySQL 数据库进行验证。

注意：本文档假定你有 `root` 或等价的 sudo 权限，并且系统上安装了 `curl`、`tar`。

步骤概览：
- 下载官方 tar.gz 压缩包到临时目录
- 解压到 `/opt`（或你选择的目录）并建立固定的符号链接 `/opt/mysql-shell`
- 在 `/usr/local/bin` 建立指向 `mysqlsh` 的符号链接，方便全局调用
- 验证 `mysqlsh --version`，并用 `mysqlsh` 连接数据库测试

准备
- 下载地址（示例）：
  - `https://dev.mysql.com/get/Downloads/MySQL-Shell/mysql-shell-9.4.0-linux-glibc2.28-x86-64bit.tar.gz`
- 在服务器上执行时，若非 root，可在需要时在命令前加 `sudo`。

安装步骤

1. 下载压缩包到 `/tmp`

   ```bash
   curl -L -o /tmp/mysql-shell-9.4.0.tar.gz \
     "https://dev.mysql.com/get/Downloads/MySQL-Shell/mysql-shell-9.4.0-linux-glibc2.28-x86-64bit.tar.gz"
   ```

2. 解压并放置到 `/opt`，创建一个稳定的符号链接 `/opt/mysql-shell`

   ```bash
   sudo mkdir -p /opt
   cd /opt
   sudo tar xzf /tmp/mysql-shell-9.4.0.tar.gz
   # 解压后会产生类似 mysql-shell-9.4.0-linux-glibc2.28-x86-64bit 的目录
   sudo ln -sfn /opt/mysql-shell-9.4.0-linux-glibc2.28-x86-64bit /opt/mysql-shell
   ```

3. 创建可执行快捷方式（放到 `/usr/local/bin`）

   ```bash
   sudo ln -sfn /opt/mysql-shell/bin/mysqlsh /usr/local/bin/mysqlsh
   sudo chmod +x /opt/mysql-shell/bin/mysqlsh
   ```

4. 验证安装

   ```bash
   mysqlsh --version
   # 应输出示例： mysqlsh   Ver 9.4.0 for Linux on x86_64 - for MySQL 9.4.0
   ```

5. （可选）用 Docker 启动一个 MySQL 实例进行连接测试

   使用 Docker 快速启动一个 MySQL 服务（仅用于测试）：

   ```bash
   docker run --name mysql-test-mshell -e MYSQL_ROOT_PASSWORD=rootpw -p 3307:3306 -d mysql:8.0
   ```

   等待容器启动并就绪后，用 `mysqlsh` 的 SQL 模式连接并执行简单查询：

   ```bash
   mysqlsh --sql --user=root --host=127.0.0.1 --port=3307 --password=rootpw -e "SELECT VERSION();"
   ```

   如果返回 MySQL 版本号，则表示连接成功。

其它提示
- 若要为所有用户持久配置 PATH，也可以将 `/opt/mysql-shell/bin` 加入系统 PATH（例如在 `/etc/profile.d/` 下添加脚本）。
- 若需要卸载：删除 `/opt/mysql-shell` 链接和 `/usr/local/bin/mysqlsh` 即可（本文不详细描述卸载逻辑）。

