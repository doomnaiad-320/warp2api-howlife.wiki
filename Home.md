# 功能展示

## 日志查看  
* tail -f logs/warp2api.log  
* tail -f logs/pool-service.log  
* tail -f logs/openai-compat.log

## 查看账号池状态  
* curl http://localhost:8019/api/accounts/status  
  
## 检查服务健康状态  
* curl http://localhost:8019/health  
* curl http://localhost:8000/healthz

## 管理命令总结
###基本操作
#### 启动所有服务  
* 激活虚拟环境  
source venv_proxy/bin/activate 
* 安装依赖
./install_all_dependencies.sh
* 安装库
pip install httpx[http2]
* 启动服务
./start_production.sh  
  
* 停止所有服务    
./stop_production.sh  
  
#### 查看服务状态  
* curl http://localhost:8019/api/accounts/status
日志监控
#### 查看实时日志  
* tail -f logs/*.log  
  
#### 查看特定服务日志  
* tail -f logs/pool-service.log
端口检查
#### 检查端口占用  
* lsof -i :8019  
* lsof -i :8000    
* lsof -i :8010

####