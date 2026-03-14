# 零信任隐私保护教育平台 - Wiki

欢迎来到零信任隐私保护多智能体学习平台的文档中心！

## 📚 文档目录

### 快速开始

- [[安装指南](file:///Users/mac9/.openclaw/workspace/wiki_home.md#%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97)](#安装指南)
- [[快速启动](file:///Users/mac9/.openclaw/workspace/wiki_home.md#%E5%BF%AB%E9%80%9F%E5%90%AF%E5%8A%A8)](#快速启动)
- [[常见问题](file:///Users/mac9/.openclaw/workspace/wiki_home.md#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)](#常见问题)

### 架构设计

- [[系统架构](file:///Users/mac9/.openclaw/workspace/wiki_home.md#%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84)](#系统架构)
- [[隐私保护机制](file:///Users/mac9/.openclaw/workspace/wiki_home.md#%E9%9A%90%E7%A7%81%E4%BF%9D%E6%8A%A4%E6%9C%BA%E5%88%B6)](#隐私保护机制)
- [[智能体设计](file:///Users/mac9/.openclaw/workspace/wiki_home.md#%E6%99%BA%E8%83%BD%E4%BD%93%E8%AE%BE%E8%AE%A1)](#智能体设计)

### 使用指南

- [[学生端使用](file:///Users/mac9/.openclaw/workspace/wiki_home.md#%E5%AD%A6%E7%94%9F%E7%AB%AF%E4%BD%BF%E7%94%A8)](#学生端使用)
- [[教师端使用](file:///Users/mac9/.openclaw/workspace/wiki_home.md#%E6%95%99%E5%B8%88%E7%AB%AF%E4%BD%BF%E7%94%A8)](#教师端使用)
- [[API参考](file:///Users/mac9/.openclaw/workspace/wiki_home.md#api%E5%8F%82%E8%80%83)](#api参考)

### 开发指南

- [[开发环境搭建](file:///Users/mac9/.openclaw/workspace/wiki_home.md#%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA)](#开发环境搭建)
- [[代码结构](file:///Users/mac9/.openclaw/workspace/wiki_home.md#%E4%BB%A3%E7%A0%81%E7%BB%93%E6%9E%84)](#代码结构)
- [[贡献指南](file:///Users/mac9/.openclaw/workspace/wiki_home.md#%E8%B4%A1%E7%8C%AE%E6%8C%87%E5%8D%97)](#贡献指南)

---

## 安装指南

### 环境要求

- **Python**: 3.8+
- **操作系统**: macOS, Linux, Windows
- **浏览器**: Chrome, Firefox, Safari (最新版本)

### 安装步骤

1. **克隆仓库**

```bash
git clone https://github.com/guoshaung/edu-mas-privacy.git
cd edu-mas-privacy
```

2. **安装依赖**

```bash
pip install -r requirements.txt
```

3. **验证安装**

```bash
python3 -c "import grpc; print('✅ gRPC安装成功')"
python3 -c "import fastapi; print('✅ FastAPI安装成功')"
```

---

## 快速启动

### 方式1：简化版启动（推荐）

```bash
# 启动API服务器
python3 deploy/simple_api_server.py

# 在浏览器打开测试页面
open frontend/test_student.html
```

### 方式2：完整版启动

```bash
# 启动所有服务
./deploy/start_all.sh

# 访问前端
open frontend/student_cn.html
open frontend/teacher_cn.html
```

### 验证运行状态

```bash
# 检查API健康状态
curl http://localhost:8080/health

# 测试学生消息
curl -X POST http://localhost:8080/api/student/message \
  -H "Content-Type: application/json" \
  -d '{"student_id":"test","message":"测试","learning_style":"Visual"}'
```

---

## 系统架构

### 整体架构图

```
┌─────────────────┐
│   学生端网页     │ ← 学习者域（高信域）
│  本地数据存储    │
└────────┬────────┘
         │ HTTPS
┌────────▼────────┐
│  REST API服务器  │ ← 控制平面
└────────┬────────┘
         │ gRPC
┌────────▼────────┐
│   隐私网关       │ ← 验证 + 转换
│  • RBAC管理     │
│  • LDP噪声      │
│  • SRPG重构     │
└────────┬────────┘
         │ gRPC
┌────────▼────────┐
│  教学域服务      │ ← 教学域（低信域）
│  AG2-AG5智能体  │
└─────────────────┘
```

### 三域架构

1. **学习者域（Learner Domain）**
   - 高信域，存储原始学生数据
   - 包含A1档案智能体
   - 数据永不离开本地

2. **控制平面域（Gateway Domain）**
   - 隐私网关，零信任核心
   - 验证所有跨域请求
   - 应用隐私保护技术

3. **教学域（Education Domain）**
   - 低信域，只能访问脱敏数据
   - 包含AG2-AG5智能体
   - 提供教学服务

---

## 隐私保护机制

### 1. 本地差分隐私（LDP）

**原理**: 在数据离开本地前添加噪声

**实现**:

```python
# 添加拉普拉斯噪声
noise = np.random.laplace(0, sensitivity/epsilon)
noisy_data = original_data + noise
```

**参数**:

- `epsilon`: 隐私预算（默认1.0）
- `sensitivity`: 数据敏感度

### 2. 安全重构保护生成（SRPG）

**原理**: 通过生成模型重构特征向量

**优势**:

- 保留数据有用性
- 防止反向推理
- 支持机器学习

### 3. 动态RBAC

**原理**: 基于角色的访问控制，动态授权

**权限级别**:

- **RAW**: 仅A1可访问原始数据
- **NOISY**: 添加LDP噪声后的数据
- **RECONSTRUCTED**: SRPG重构后的特征
- **AGGREGATED**: 统计聚合数据

---

## 智能体设计

### A1: 学生档案智能体

**位置**: 学习者域
**职责**: 

- 管理学生基本信息
- 维护学习历史
- 保护原始隐私数据

### AG2: 学习风格识别

**位置**: 教学域
**职责**:

- 分析学习行为
- 识别学习风格
- 生成风格报告

**支持的风格**:

- Visual（视觉型）
- Aural（听觉型）
- ReadWrite（读写型）
- Kinesthetic（动觉型）

### AG3: 自适应辅导

**位置**: 教学域
**职责**:

- 回答学生问题
- 提供启发式指导
- 维护对话上下文

**教学方法**:

- 脚手架式教学
- 渐进式提示
- 正向激励

### AG4: 内容挖掘

**位置**: 教学域
**职责**:

- 检索学习资源
- 生成学习路径
- 推荐练习题目

### AG5: 自适应评估

**位置**: 教学域
**职责**:

- 生成测试题目
- 评估学习效果
- 诊断薄弱环节

---

## 学生端使用

### 发送问题

1. 打开学生端页面
2. 在输入框输入问题
3. 选择学习风格（自动或手动）
4. 点击"发送"
5. 等待AI老师回复

### 示例对话

**学生**: 二次函数的顶点公式怎么理解？

**AI老师（Visual风格）**:

```
很好！让我们用图像来理解：

1. 抛物线开口由a决定
   - a > 0：开口向上（像笑脸😊）
   - a < 0：开口向下（像哭脸😢）

2. 顶点坐标：(-b/2a, f(-b/2a))

思考题：
• 如果a=2，b=4，顶点x坐标是多少？
```

### 学习风格测试

系统会根据你的回答自动识别学习风格，也可以手动设置。

---

## 教师端使用

### 查看学生列表

左侧面板显示所有学生，包括：

- 学生姓名
- 年级
- 学习风格
- 掌握度
- 最后活跃时间

### 学生详情管理

点击学生卡片查看详情：

**基本信息**:

- 学习风格
- 当前进度
- 薄弱知识点

**学习进度**:

- 各知识点掌握度
- 进度条可视化

**管理功能**:

- 📚 查看学习路径
- 📝 生成测试题
- 🔔 发送学习提醒
- 📊 导出学习报告

### 实时监控

**GNN拓扑图**: 显示系统架构和连接状态

**系统日志**: 实时显示系统运行日志

---

## API参考

### 健康检查

```http
GET /health
```

**响应**:

```json
{
  "status": "healthy",
  "services": {
    "rest_api": "running",
    "ai_tutor": "running"
  }
}
```

### 学生消息

```http
POST /api/student/message
Content-Type: application/json

{
  "student_id": "stu_001",
  "message": "二次函数的顶点公式怎么理解？",
  "learning_style": "Visual"
}
```

**响应**:

```json
{
  "success": true,
  "data": {
    "response": "AI老师的回复...",
    "metadata": {
      "learning_style": "Visual",
      "timestamp": 1234567890.123
    }
  }
}
```

### 获取学生列表

```http
GET /api/teacher/students
```

**响应**:

```json
{
  "success": true,
  "data": [
    {
      "id": "stu_001",
      "name": "张同学",
      "grade": 9,
      "style": "Visual",
      "progress": 85
    }
  ]
}
```

---

## 开发环境搭建

### 前置要求

- Python 3.8+
- Node.js 14+ (可选，用于前端开发)
- Git

### 克隆开发版本

```bash
git clone https://github.com/guoshaung/edu-mas-privacy.git
cd edu-mas-privacy
```

### 安装开发依赖

```bash
pip install -r requirements.txt
pip install -r requirements.dev.txt  # 开发依赖
```

### 运行测试

```bash
# 单元测试
pytest tests/

# 集成测试
python3 deploy/test_message_flow.py

# 前端测试
open frontend/test_student.html
```

### 代码风格

```bash
# 格式化代码
black .
isort .

# 检查代码风格
flake8 .
mypy .
```

---

## 代码结构

```
edu-mas-privacy/
├── agents/              # 智能体实现
│   ├── ag2_style.py    # 学习风格识别
│   ├── ag3_tutor.py    # 自适应辅导
│   ├── ag4_content.py  # 内容挖掘
│   └── ag5_assess.py   # 自适应评估
├── deploy/             # 部署脚本
│   ├── simple_api_server.py  # REST API
│   ├── gateway_server.py     # 网关服务
│   └── education_server.py   # 教学域服务
├── frontend/           # 前端页面
│   ├── student_cn.html # 学生端
│   ├── teacher_cn.html # 教师端
│   └── api.js         # API客户端
├── gateway/            # 隐私网关
│   ├── privacy_engine.py    # 隐私引擎
│   ├── rbac_manager.py      # 权限管理
│   └── gnn_guard.py         # GNN防护
├── protocols/          # 通信协议
│   └── messages.py    # 消息定义
└── data/              # 数据集
```

---

## 贡献指南

### 如何贡献

1. Fork本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启Pull Request

### 贡献类型

- 🐛 Bug修复
- ✨ 新功能
- 📝 文档改进
- 🎨 代码重构
- ⚡ 性能优化
- ✅ 测试覆盖

### 代码规范

- 遵循PEP 8规范
- 添加必要的注释
- 编写单元测试
- 更新相关文档

---

## 常见问题

### Q: 如何更改API端口？

编辑 `deploy/simple_api_server.py`:

```python
def run_server(port=8080):  # 修改这里
```

### Q: 如何添加新的学习风格？

1. 在 `agents/ag3_tutor.py` 添加风格处理逻辑
2. 在前端 `student_cn.html` 添加风格选项
3. 更新 `protocols/messages.py` 中的枚举

### Q: 数据存储在哪里？

当前版本使用内存存储。生产环境建议：

- 学生数据：PostgreSQL
- 对话历史：MongoDB
- 缓存：Redis

### Q: 如何部署到生产环境？

参考 [[部署文档](file:///Users/mac9/.openclaw/workspace/DEPLOYMENT.md)](DEPLOYMENT.md)

推荐使用Docker：

```bash
docker-compose up -d
```

### Q: 支持多语言吗？

当前支持中文。添加多语言：

1. 创建 `locales/` 目录
2. 添加语言文件
3. 在前端使用i18n库

---

## 更新日志

### v0.0.1 (2026-03-14)

- ✨ 首次发布
- ✅ 实现多智能体系统
- ✅ 添加学生端和教师端
- ✅ 集成隐私保护机制
- ✅ 支持4种学习风格

---

## 许可证

MIT License - 详见 [[LICENSE](file:///Users/mac9/.openclaw/workspace/LICENSE)](LICENSE)

---

## 联系方式

- **GitHub**: [[@guoshaung](https://github.com/guoshaung)](https://github.com/guoshaung)
- **Email**: [3515394691@qq.com](mailto:3515394691@qq.com)

---

## 致谢

感谢所有贡献者和开源项目的支持！

---

**📚 更多文档正在完善中...**