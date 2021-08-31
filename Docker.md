你可以使用 Docker 来方便地部署 SYZOJ 2。一般用户推荐使用 Docker Compose 直接部署，也可单独使用各个镜像。

请参考 Docker 官方网站上的[说明](https://docs.docker.com/engine/install/#server)来在 Linux 上安装 Docker。请**不要**从发行版官方软件源中安装 Docker。

**提示**：如果要使用 Docker 部署评测端，请确保宿主机为 Linux，并已按照[评测端部署指南](https://github.com/syzoj/syzoj/wiki/%E8%AF%84%E6%B5%8B%E7%AB%AF%E9%83%A8%E7%BD%B2%E6%8C%87%E5%8D%97)中的介绍来配置内核参数，否则**可能**无法评测。

# Docker Compose

使用 Docker Compose 可以快速部署一组 Docker 容器服务。请**不要**从发行版官方软件源中安装 Docker Compose。

使用以下命令安装 Docker Compose：

```bash
curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
mkdir -p /etc/docker/compose
cat > /etc/systemd/system/docker-compose@.service <<EOF
[Unit]
Description=%i service with docker compose
Requires=docker.service
After=docker.service

[Service]
Type=simple
WorkingDirectory=/etc/docker/compose/%i
EnvironmentFile=/etc/docker/compose/%i/env
ExecStart=/usr/local/bin/docker-compose up --remove-orphans

[Install]
WantedBy=multi-user.target
EOF
```

SYZOJ 2 的 Docker Compose 配置文件位于 https://github.com/syzoj/syzoj-compose 仓库，提供以下几组配置。将对应配置复制到 `/etc/docker/compose` 目录下即可启动，如：

```bash
# 复制配置文件，假设服务名以 my-oj 为例
git clone https://github.com/syzoj/syzoj-compose /tmp/syzoj-compose
cp -r /tmp/syzoj-compose/web-mariadb-redis-judge-rabbitmq /etc/docker/compose/my-oj
# 修改配置（必须！）
cd /etc/docker/compose/my-oj
vim env-app # 修改配置
vim env     # 修改配置
# 尝试启动（第一次启动会下载镜像，如果包含评测端，则需要下载数 GB 的镜像，比较慢）
docker-compose up
# 确认可用后开启 systemd 启动
systemctl enable --now docker-compose@my-oj
```

下列介绍仅为最基本用法，单个 Docker Compose 配置文件中可能有更详细的说明。

## Web + Judge（全套配置）

该配置包含：

- SYZOJ Web
- MariaDB
- Redis
- SYZOJ Judge
- RabbitMQ

推荐用于在内网物理机器，或在高性能 VPS 上搭建全套 SYZOJ。

```env
# env

SYZOJ_WEB_LISTEN=127.0.0.1:5283 # SYZOJ Web 在宿主机监听的 IP 和端口，可留空
```

```env
# env-app

# 三个密钥，请生成随机字符串填写
SYZOJ_WEB_SECRET_SESSION=12331231234555
SYZOJ_WEB_SECRET_JUDGE=32131231231233
SYZOJ_WEB_SECRET_EMAIL=11123321114321
```

若要修改其它配置，可在启动后在后台修改，或在第一次启动后修改 Docker Volume `config` 中的配置文件。  
MariaDB 数据库的数据存放在 Docker Volume `database` 中，网站上传的测试数据等文件存放在 Docker Volume `uploads` 中。

## Web（全套配置）+ Syncthing

该配置包含：

- SYZOJ Web
- MariaDB
- Redis
- Syncthing

推荐用于在 VPS 或（硬盘性能较高的）云服务器（~~即不要在 Azure 上跑这个~~）上部署 SYZOJ 网站，并在其他机器部署评测机。测试数据使用 Syncthing 同步。

```env
# env

SYZOJ_WEB_LISTEN=127.0.0.1:5283     # SYZOJ Web 在宿主机监听的 IP 和端口，可留空
SYNCTHING_GUI_LISTEN=127.0.0.1:8384 # Syncthing 管理面板监听的 IP 和端口，默认仅本即可访问
                                    # 建议不要监听 0.0.0.0，而是使用 ssh -L 远程访问
```

```env
# env-app

# 三个密钥，请生成随机字符串填写
SYZOJ_WEB_SECRET_SESSION=12331231234555
SYZOJ_WEB_SECRET_JUDGE=32131231231233
SYZOJ_WEB_SECRET_EMAIL=11123321114321
```

若要修改其它配置，可在启动后在后台修改，或在第一次启动后修改 Docker Volume `config` 中的配置文件。  
MariaDB 数据库的数据存放在 Docker Volume `database` 中，网站上传的测试数据等文件存放在 Docker Volume `uploads` 中。

请在 Syncthing 中将 `/uploads/testdata` 文件夹共享给评测端。Syncthing 具体的配置方法请启动后自行尝试。

## Web（不含数据库）+ Syncthing

相比上一种配置，`env-app` 中需要手动配置外部数据库连接。推荐在阿里云或者 Azure 上部署 Web 时使用：

```env
# env-app

# MariaDB 连接凭据
SYZOJ_WEB_DB_HOST=databasename.databases.your-cloud-provider.net
SYZOJ_WEB_DB_DATABASE=databasename
SYZOJ_WEB_DB_USERNAME=username
SYZOJ_WEB_DB_PASSWORD=password

# 三个密钥，请生成随机字符串填写
SYZOJ_WEB_SECRET_SESSION=12331231234555
SYZOJ_WEB_SECRET_JUDGE=32131231231233
SYZOJ_WEB_SECRET_EMAIL=11123321114321
```

其它配置均相同。请注意若要成功使用 Syncthing 进行同步，请正确配置云服务器的网络安全组（如全部放行）。

## Judge + Syncthing

该配置包含：

- SYZOJ Judge
- Redis
- RabbitMQ
- Syncthing

推荐用于在物理机上搭建评测端，与远程服务器上的网站端连接。测试数据使用 Syncthing 同步。

```env
# env

SYNCTHING_GUI_LISTEN=127.0.0.1:8384 # Syncthing 管理面板监听的 IP 和端口，默认仅本即可访问
                                    # 建议不要监听 0.0.0.0，而是使用 ssh -L 远程访问
```

```env
# env-app

SYZOJ_JUDGE_WEB_URL=https://your-oj-domain.org # 网站端的 URL，请保证评测机可以正常访问该网址
SYZOJ_WEB_SECRET_JUDGE=32131231231233          # 评测密钥，请填写与 Web 端同名环境变量相同的值
```

若要修改其它配置，可将对应配置文件的覆盖配置放置在 Docker Volume `config` 中。  
测试数据等文件存放在 Docker Volume `testdata` 中。

请在 Syncthing 中将网站端共享的测试数据文件夹设置在 `/testdata` 。Syncthing 具体的配置方法请启动后自行尝试。

# Docker 镜像

SYZOJ 2 提供三个 Docker 镜像：Web、Judge、无 RootFS 版 Judge。其中 Docker Compose 所使用的是前两者，推荐需要自行定制沙盒 RootFS 的用户使用第三者。

具体的 Docker 镜像使用方法，可以参考 `Dockerfile` 或 Docker Compose 配置，这里不再赘述。