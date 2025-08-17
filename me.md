

```
# 1. 激活conda环境
conda activate superset

# 2. 设置配置文件路径
export SUPERSET_CONFIG_PATH=/Users/muyuankai/backProject/superset/superset_config.py

# 3. 如果是首次运行，需要初始化
pip install -r requirements/development.txt
pip install -e .

# 4. 创建管理员用户（如果还没有）
superset fab create-admin \
    --username admin \
    --firstname "Admin I." \
    --lastname Strator \
    --email admin@superset.io \
    --password general

# 5. 初始化数据库
superset db upgrade
superset init

# 6. 加载示例数据（可选）
superset load-examples

# 7. 启动后端服务
flask run -p 8088 --with-threads --reload --debugger


# qiadnaun
npm run dev-server
```
