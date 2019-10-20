### 项目介绍

此项目提供一个发表博客，提供博客分类、标签功能，网站会帮助你分类、标签、日期归档。网站支持评论、支持 markdown， 提供 rss 订阅功能。

### 项目本地部署

项目可支持在 windows、linux 上运行，默认使用 sqlite3 数据库，可在 sites/settings.py 中配置

```python
# SECURITY WARNING: don't run with debug turned on in production!
ENABLED_SQLITE3 = True
if ENABLED_SQLITE3:
    class SqliteDeployInformation:
        pgsql_address = ("", "")
        redis_address = ("127.0.0.1", "6379")

    def email_host_password():
        return "ix508ij"
    DEPLOY_INFO = deploy_info = SqliteDeployInformation()
    DEBUG = True
elif platform.system() == "Windows":
    class WinDeployInformation:
        pgsql_address = ("127.0.0.1", "5432")
        redis_address = ("127.0.0.1", "6379")

    def email_host_password():
        return "ix508ij"
    DEPLOY_INFO = deploy_info = WinDeployInformation()
    DEBUG = True
else:
    from etc.deploy import create_deploy_information, email_host_password
    DEPLOY_INFO = deploy_info = create_deploy_information()
    DEBUG = deploy_info.debug
```

ENABLED_SQLITE3: 默认选项，值为 True,  不使用时修改为 False，使用 postgresql 数据库。

此外， 项目支持在服务器上运行， 支持 docker

### 服务器部署

Django 自带的建议服务器只适合在开发中使用， 生产环境中需使用 Gunicorn/ uwsgi  等 wsgi 应用服务器。

+ Django + Postgresql + Gunicorn + Nginx

1. 安装虚拟环境

   ```bash
   pip3 install virtualenv
   
   virtualenv -p /usr/bin/python3 /home/pysp
   ```

   代码放在 /home/code 下

2. 安装 nginx 并且把项目下的 etc/nginx/conf/blog_187.conf 软连接到 nginx 下

```bash
sudo ln -s /home/zjp/waterlawblog/etc/nginx/conf/blog_187.conf /etc/nginx/conf.d/blog_187.conf
```

3. 安装 postgresql 并创建 blog 数据库

4. 安装配置 gunicorn

```bash
pip install gunicorn && pip install gevent
```

在 sites/settings.py 中增加

```python
INSTALLED_APPS = [
    ...
    'gunicorn',
    ...
]
```
或者直接使用 第 7 步中的脚本启动，脚本中使用 gunicorn 模块启动 gunicorn

5. 安装 docker 并构建 docker 容器

   从项目中的 Dockfile 中构建 docker 容器， 并打上标签名为 waterlaw:blog

   ```bash
   docker build -t waterlaw:blog .
   ```

6.  安装 screen

   ```bash
   apt install screen
   ```

   通过 screen 管理会话, 每个会话管理一个组件， 组件有 pgsql, gunicorn, celery, redis

7. 通过 ctl 控制脚本启动 gunicorn

   先通过 screen 创建一个会话, 名字为 gunicorn

   ```bash
   screen -S gunicorn
   ```

   gunicorn 启动脚本放在 etc/run_gunicorn.py,  控制脚本 ctl, 执行

   ```bash
   python3 ./ctl gunicorn
   ```

   启动 gunicorn

8. 免费获取网站 ssl 证书

   我用的是  [Let's Encrypt](https://www.laozuo.org/tag/lets-encrypt) ， 先去注册下账号， 这个证书有效期只有三个月，过了之后要重新生成，我在项目在写了个脚本 certbot-auto.sh, 使用这个脚本并且在域名解析中添加一条 TXT 类型的名为 _acme-challenge.域名 的主机记录，并且在 nginx 上配置证书路径即可。