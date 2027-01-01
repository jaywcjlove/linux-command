envsubst
===

用环境变量替换模板中的占位符，常用于生成配置文件。

## 补充说明

`envsubst` 由 GNU gettext 提供。它从标准输入读取文本，将 `$VAR` 和 `${VAR}` 形式的变量引用替换成对应的环境变量值，并将结果写到标准输出。参与替换的变量若未设置，对应的引用会变成空字符串。

`envsubst` 不处理 `${VAR:-默认值}` 这样的 shell 默认值语法，也不会执行 `$(...)` 或反引号中的命令。

### 语法

```shell
envsubst [选项] [SHELL-FORMAT]
```

### 选项

```shell
-v, --variables  列出 SHELL-FORMAT 中引用的变量名，每行一个，忽略标准输入
-h, --help       显示帮助并退出
-V, --version    显示版本并退出
```

### 参数

`SHELL-FORMAT` 是包含变量引用的字符串。省略时，替换输入中所有识别到的变量引用。指定时，只替换其中列出的变量，其他引用原样保留。用单引号包住 `SHELL-FORMAT`，防止 shell 提前展开其中的变量引用。使用 `--variables` 时必须提供 `SHELL-FORMAT`。

### 实例

为应用配置填入主机名和端口：

```shell
printf '%s\n' 'host=$APP_HOST' 'port=${APP_PORT}' |
  APP_HOST=api.example.com APP_PORT=8080 envsubst
```

```text
host=api.example.com
port=8080
```

为 Nginx 配置填入上游地址，同时保留 Nginx 自己的 `$host` 变量：

```shell
printf '%s\n' 'proxy_pass http://${UPSTREAM};' 'proxy_set_header Host $host;' |
  UPSTREAM=backend.example.com envsubst '${UPSTREAM}'
```

```text
proxy_pass http://backend.example.com;
proxy_set_header Host $host;
```

列出格式字符串引用的变量名。管道传入的 `$IGNORED` 不参与处理：

```shell
printf '%s\n' '$IGNORED' | envsubst --variables '${APP_HOST} $APP_PORT'
```

```text
APP_HOST
APP_PORT
```

参考 [GNU gettext 手册](https://www.gnu.org/software/gettext/manual/html_node/envsubst-Invocation.html)。
