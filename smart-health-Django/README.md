## smart-health-assistants（Django后端）

# 快速开始

### 1. 切换工作目录

```bash
cd smart-health-Django
```

### 2. 创建虚拟环境并安装依赖

```bash
py -3 -m venv venv 
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 3. 修改配置文件

更换 `.env` 配置文件 DeepSeek 的 API Key

### 4. 数据库迁移

```bash
python manage.py migrate
```

### 5. 创建超级用户（可选）

```bash
python manage.py createsuperuser
```

### 6. 运行后端

```bash
run.bat
```
<br>或<br>

```bash
python manage.py runserver 0.0.0.0:8000
```
