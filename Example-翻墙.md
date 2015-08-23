1. 你需要一台服务器，并拥有管理员权限

2. 在客户端和服务器上安装 Python 3.4 或更高版本

3. 下载源代码压缩包 [master.zip](https://github.com/Loachy/Obfuscate-SSL/archive/master.zip) 并解压缩

4. 将 `config-example-socks5/config.py` 复制到 `src` 目录下，覆盖原 `config.py` 文件

5. 打开命令窗口， `cd` 至 `src` 目录，运行命令 `./make_key.sh`

    你会被要求输入一些信息。对于前几个，请按 `Enter` 采用默认值

    当你被要求输入 `Common Name` 时，请输入一个字符串，如 `myserver.com` ，并记住它

6. 用文本编辑器打开 `src/config.py`，应显示如下内容：

    ```
    # user configuration start
    
    _mode = 'server' # 'server' or 'client'
    _password = 'change me!'
    _hostname = 'myserver.com' # 'Common Name' entered in make_key.sh
    _host = '1.2.3.4' # ip of your server
    
    # user configuration end
    ```

    ```
    ...
    ```

    1. 在 `_password = 'change me!'` 行，将 `change me!` 替换为你希望设置的密码

    2. 记得在第 4 步时输入的 `Common Name` 吗？在 `_hostname = 'myserver.com'` 行，将 `myserver.com` 替换为你输入的 `Common Name`

    3. 在 `_host = '1.2.3.4'` 行，将 `1.2.3.4` 替换为你的服务器的IP地址

    4. 对 `_mode = 'server'` 行，保持默认值

        现在保存 `config.py`，然后将 `src` 文件夹上传到服务器

        修改此行至 `_mode = 'client'`，再次保存，然后将 `src` 文件夹移动到客户端上你认为合适的地方

        **注意：**如果你希望将客户端共享给别人，请先移除 `src/cert.pem` 文件

5. 在服务器上， `cd` 至 `src` 文件夹，运行命令 `sudo python3 main.py` ，输入你的管理员密码（如果需要）

6. 在服务器上， 运行命令 `ssh -N -D 1080 USERNAME@localhost`，其中 `USERNAME` 应替换为你在服务器上的用户名

7. 在客户端上， `cd` 至 `src` 文件夹，运行命令 `python3 main.py`

8. 现在，客户端上将运行一个 `SOCKv5` 服务，地址为 `127.0.0.1：1080`，在浏览器中设置为代理服务器即可翻墙