# IoT_P11roject

## 依赖安装

在运行本项目之前，请确保已安装以下依赖：

### 环境要求

- Python 3.8+
- - pip 包管理器
 
  - ### 安装步骤
 
  - 1. 克隆项目到本地：
   
    2. ```bash
       git clone https://github.com/217k217/IoT_P11roject.git
       cd IoT_P11roject
       ```

       2. 创建并激活虚拟环境（推荐）：
      
       3. ```bash
          python -m venv venv
          source venv/bin/activate  # Linux/Mac
          # 或
          venv\Scripts\activate  # Windows
          ```

          3. 安装项目依赖：
         
          4. ```bash
             pip install -r requirements.txt
             ```

             ### 主要依赖包

             | 依赖包 | 版本 | 说明 |
             |--------|------|------|
             | paho-mqtt | >=1.6.0 | MQTT 通信协议支持 |
             | requests | >=2.28.0 | HTTP 请求处理 |
             | numpy | >=1.23.0 | 数据处理 |
             | flask | >=2.2.0 | Web 服务框架 |

             ### 常见问题

             如果安装过程中遇到问题，请尝试：

             ```bash
             pip install --upgrade pip
             pip install -r requirements.txt --no-cache-dir
             ```
