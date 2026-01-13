# 就业指导 AI Agent 部署完整指南

本文档详细介绍就业指导AI Agent的完整部署流程，包括本地测试、云服务器部署、Railway平台部署等多种方式。

---

## 目录

1. [环境准备](#环境准备)
2. [本地部署](#本地部署)
3. [云服务器部署](#云服务器部署)
4. [Railway平台部署](#railway平台部署)
5. [ngrok临时访问](#ngrok临时访问)
6. [常见问题](#常见问题)

---

## 环境准备

### 1. 系统要求

- **操作系统**：Linux / macOS / Windows (推荐Linux)
- **Python版本**：Python 3.9+
- **内存**：至少2GB RAM（推荐4GB+）
- **磁盘空间**：至少1GB可用空间

### 2. 必需的软件

- **Python**：3.9或更高版本
- **pip**：Python包管理器
- **Git**：用于代码管理（可选）

### 3. 环境变量配置

Agent运行需要以下环境变量：

| 环境变量 | 说明 | 示例值 |
|---------|------|--------|
| `COZE_WORKSPACE_PATH` | 项目工作目录 | `/workspace/projects` |
| `COZE_WORKLOAD_IDENTITY_API_KEY` | API密钥 | 由平台自动配置 |
| `COZE_INTEGRATION_MODEL_BASE_URL` | 模型服务地址 | 由平台自动配置 |

**注意**：在Coze平台上，这些环境变量会自动配置。如果本地测试，需要手动设置。

---

## 本地部署

### 步骤1：克隆或下载项目代码

```bash
# 如果使用Git
git clone <repository-url>
cd projects

# 或直接下载项目包并解压
unzip projects.zip
cd projects
```

### 步骤2：安装Python依赖

```bash
# 确保使用Python 3.9+
python --version

# 安装项目依赖
pip install -r requirements.txt
```

**注意事项**：
- 如果某些包安装失败，可以使用国内镜像源：
  ```bash
  pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
  ```
- 系统可能需要安装额外的依赖库：
  ```bash
  # Ubuntu/Debian
  sudo apt-get update
  sudo apt-get install -y python3-dev build-essential

  # CentOS/RHEL
  sudo yum install -y python3-devel gcc
  ```

### 步骤3：设置环境变量

创建 `.env` 文件（可选，用于本地开发）：

```bash
cat > .env << EOF
COZE_WORKSPACE_PATH=/workspace/projects
EOF
```

或者直接设置环境变量：

```bash
export COZE_WORKSPACE_PATH=/workspace/projects
```

### 步骤4：初始化目录

```bash
# 创建必要的目录
mkdir -p assets/reports
mkdir -p logs
```

### 步骤5：测试Agent（无需启动HTTP服务）

```bash
# 使用项目提供的运行脚本
bash scripts/local_run.sh -m agent -i "你好，我想了解金融行业的就业情况"
```

或直接运行Python：

```bash
python -m src.main -m agent -i "你好，我想了解金融行业的就业情况"
```

### 步骤6：启动HTTP服务（可选）

如果需要提供API服务，启动HTTP模式：

```bash
# 使用脚本启动（默认端口8000）
bash scripts/http_run.sh

# 指定端口
bash scripts/http_run.sh -p 5000

# 或直接运行
python -m src.main -m http -p 5000
```

服务启动后，可以通过以下方式访问：

```bash
# 健康检查
curl http://localhost:5000/health

# 运行Agent（完整结果）
curl -X POST http://localhost:5000/run \
  -H "Content-Type: application/json" \
  -d '{
    "type": "query",
    "session_id": "test_session",
    "content": {
      "query": {
        "prompt": [{
          "type": "text",
          "content": {"text": "我想了解前端开发的就业市场"}
        }]
      }
    }
  }'

# 流式获取回复
curl -X POST http://localhost:5000/stream_run \
  -H "Content-Type: application/json" \
  -d '{
    "type": "query",
    "session_id": "test_session",
    "content": {
      "query": {
        "prompt": [{
          "type": "text",
          "content": {"text": "我是计算机专业应届生，会Python，想找后端开发工作"}
        }]
      }
    }
  }'
```

### 步骤7：查看生成的报告

如果Agent生成了HTML报告，可以在 `assets/reports/` 目录下查看：

```bash
ls -lh assets/reports/
```

在浏览器中打开 `.html` 文件查看完整报告。

---

## 云服务器部署

### 前提条件

- 一台云服务器（阿里云、腾讯云、华为云等）
- 服务器操作系统：Linux（推荐Ubuntu 20.04+或CentOS 7+）
- 服务器已配置好Python 3.9+环境

### 步骤1：连接服务器

```bash
# 使用SSH连接服务器
ssh username@your-server-ip

# 例如
ssh root@192.168.1.100
```

### 步骤2：安装必要的系统依赖

**Ubuntu/Debian：**

```bash
sudo apt-get update
sudo apt-get install -y \
    python3.9 \
    python3-pip \
    python3-dev \
    build-essential \
    git \
    nginx \
    supervisor
```

**CentOS/RHEL：**

```bash
sudo yum update -y
sudo yum install -y \
    python39 \
    python39-pip \
    python39-devel \
    gcc \
    git \
    nginx \
    supervisor
```

### 步骤3：克隆或上传项目代码

```bash
# 方式1：使用Git克隆
cd /opt
git clone <repository-url> projects
cd projects

# 方式2：使用SCP上传
# 在本地机器上执行
scp -r projects root@your-server-ip:/opt/projects
```

### 步骤4：安装Python依赖

```bash
cd /opt/projects

# 创建虚拟环境（推荐）
python3.9 -m venv venv
source venv/bin/activate

# 安装依赖
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 步骤5：配置环境变量

```bash
# 创建环境变量文件
cat > /opt/projects/.env << EOF
COZE_WORKSPACE_PATH=/opt/projects
EOF

# 或者设置系统环境变量
echo 'export COZE_WORKSPACE_PATH=/opt/projects' >> ~/.bashrc
source ~/.bashrc
```

### 步骤6：创建必要的目录

```bash
cd /opt/projects
mkdir -p assets/reports
mkdir -p logs
```

### 步骤7：使用Supervisor管理进程

创建Supervisor配置文件：

```bash
sudo vi /etc/supervisor/conf.d/employment-agent.conf
```

添加以下内容：

```ini
[program:employment-agent]
command=/opt/projects/venv/bin/python -m src.main -m http -p 8000
directory=/opt/projects
user=root
autostart=true
autorestart=true
stderr_logfile=/opt/projects/logs/agent.err.log
stdout_logfile=/opt/projects/logs/agent.out.log
environment=COZE_WORKSPACE_PATH="/opt/projects"
```

启动服务：

```bash
# 重新加载配置
sudo supervisorctl reread
sudo supervisorctl update

# 启动服务
sudo supervisorctl start employment-agent

# 查看状态
sudo supervisorctl status
```

### 步骤8：配置Nginx反向代理

创建Nginx配置文件：

```bash
sudo vi /etc/nginx/sites-available/employment-agent
```

添加以下内容：

```nginx
server {
    listen 80;
    server_name your-domain.com;  # 替换为你的域名或IP

    client_max_body_size 50M;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket支持
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

启用配置：

```bash
# 创建软链接
sudo ln -s /etc/nginx/sites-available/employment-agent /etc/nginx/sites-enabled/

# 测试配置
sudo nginx -t

# 重启Nginx
sudo systemctl restart nginx
```

### 步骤9：配置HTTPS（推荐）

使用Let's Encrypt免费证书：

```bash
# 安装Certbot
sudo apt-get install -y certbot python3-certbot-nginx

# 获取证书并自动配置
sudo certbot --nginx -d your-domain.com

# 自动续期
sudo certbot renew --dry-run
```

### 步骤10：验证部署

```bash
# 健康检查
curl http://your-domain.com/health

# 或
curl http://your-server-ip/health
```

---

## Railway平台部署

Railway是一个简单的云平台，适合快速部署应用。

### 前提条件

- Railway账号（https://railway.app）
- 项目代码已上传到GitHub/Gitee

### 步骤1：准备项目

1. 确保项目代码已推送到GitHub/Gitee
2. 确认项目根目录有 `requirements.txt` 文件

### 步骤2：创建Railway项目

1. 登录Railway控制台：https://railway.app
2. 点击 "New Project"
3. 选择 "Deploy from GitHub repo"
4. 选择你的项目仓库
5. 点击 "Deploy Now"

### 步骤3：配置环境变量

在Railway项目设置中添加环境变量：

1. 点击项目名称进入设置
2. 选择 "Variables" 标签
3. 添加以下环境变量：
   - `COZE_WORKSPACE_PATH` = `/workspace`
   - `COZE_WORKLOAD_IDENTITY_API_KEY` = `<你的API密钥>`
   - `COZE_INTEGRATION_MODEL_BASE_URL` = `<模型服务地址>`

### 步骤4：配置启动命令

Railway会自动检测Python项目，但我们可以手动配置：

1. 在项目设置中选择 "Settings"
2. 找到 "Build & Deploy Settings"
3. 设置启动命令：
   ```bash
   python -m src.main -m http -p $PORT
   ```

### 步骤5：部署

Railway会自动构建和部署。点击 "Deploy" 按钮，等待部署完成。

### 步骤6：获取访问地址

部署完成后，Railway会提供一个公网地址，例如：
```
https://your-project.up.railway.app
```

### 步骤7：测试

```bash
# 健康检查
curl https://your-project.up.railway.app/health
```

---

## ngrok临时访问

ngrok可以快速创建一个公网访问通道，适合临时测试和演示。

### 步骤1：安装ngrok

访问 https://ngrok.com 下载对应系统的版本。

**Linux：**

```bash
# 下载
wget https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-stable-linux-amd64.zip

# 解压
unzip ngrok-stable-linux-amd64.zip

# 移动到PATH
sudo mv ngrok /usr/local/bin/

# 授权（需要注册ngrok账号并获取authtoken）
ngrok authtoken YOUR_AUTH_TOKEN
```

### 步骤2：启动本地服务

```bash
# 启动Agent的HTTP服务
python -m src.main -m http -p 5000
```

### 步骤3：创建ngrok隧道

在另一个终端窗口中：

```bash
# 创建HTTP隧道
ngrok http 5000
```

ngrok会显示一个公网地址，例如：
```
Forwarding  https://random-id.ngrok.io -> http://localhost:5000
```

### 步骤4：通过公网地址访问

```bash
# 使用ngrok提供的地址
curl https://random-id.ngrok.io/health
```

### 注意事项

- ngrok的免费版会随机生成地址，每次启动都不一样
- 免费版有连接数和流量限制
- 适合临时测试，不适合生产环境

---

## 常见问题

### 1. pip install失败

**问题**：某些包安装失败，提示缺少依赖。

**解决方案**：

```bash
# 安装系统依赖
sudo apt-get install -y python3-dev build-essential

# 使用国内镜像源
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 2. 端口被占用

**问题**：启动HTTP服务时提示端口已被占用。

**解决方案**：

```bash
# 查看端口占用情况
lsof -i :8000

# 或
netstat -tulnp | grep 8000

# 使用其他端口
python -m src.main -m http -p 9000
```

### 3. Agent无法调用模型

**问题**：Agent运行时提示模型调用失败。

**解决方案**：

检查环境变量是否正确配置：

```bash
echo $COZE_WORKSPACE_PATH
echo $COZE_WORKLOAD_IDENTITY_API_KEY
echo $COZE_INTEGRATION_MODEL_BASE_URL
```

### 4. 生成的HTML报告无法访问

**问题**：浏览器中打开HTML报告显示空白或格式错误。

**解决方案**：

确保使用现代浏览器（Chrome、Firefox、Edge等），并且JavaScript已启用。

### 5. 服务自动停止

**问题**：使用 `python -m src.main` 启动的服务在SSH断开后停止。

**解决方案**：

使用 `nohup`、`screen` 或 `supervisor` 管理进程：

```bash
# 使用nohup
nohup python -m src.main -m http -p 8000 > logs/agent.log 2>&1 &

# 使用screen
screen -S agent
python -m src.main -m http -p 8000
# 按 Ctrl+A, D 分离会话
```

### 6. 服务器内存不足

**问题**：Agent运行时提示内存不足。

**解决方案**：

```bash
# 创建swap文件
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# 永久生效
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

---

## 部署方式对比

| 部署方式 | 适用场景 | 优点 | 缺点 |
|---------|---------|------|------|
| **本地部署** | 开发测试 | 快速、简单、成本低 | 无法公网访问 |
| **云服务器** | 生产环境 | 稳定、可控、可扩展 | 需要配置和维护 |
| **Railway** | 快速上线 | 简单、自动部署 | 费用相对较高 |
| **ngrok** | 临时测试 | 无需配置 | 不稳定、有限制 |

---

## 推荐部署流程

### 开发阶段
1. 本地开发：使用本地部署
2. 单元测试：使用 `pytest` 运行测试

### 测试阶段
1. 内部测试：使用云服务器部署
2. 外部测试：使用ngrok临时分享

### 生产阶段
1. 正式上线：使用云服务器或Railway部署
2. 持续监控：配置日志和监控
3. 定期更新：保持依赖和代码更新

---

## 总结

本文档提供了完整的部署指南，涵盖了从本地测试到生产部署的各个方面。选择合适的部署方式取决于你的具体需求：

- **快速测试**：使用本地部署 + ngrok
- **稳定生产**：使用云服务器 + Supervisor + Nginx
- **简单上线**：使用Railway平台

如有任何问题，请参考本文档的"常见问题"部分，或查看项目README。
