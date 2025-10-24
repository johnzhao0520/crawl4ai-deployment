# 🔒 Crawl4AI 安全部署指南

## ✅ 最佳安全实践

### 🎯 **部署策略**

采用 **"代码 + 环境变量分离"** 的安全部署模式：

1. **GitHub 上传**: 只包含配置模板，不包含敏感信息
2. **Render.com 配置**: 手动配置实际的 API 密钥
3. **完全隔离**: 敏感信息永远不会出现在代码仓库中

### 📁 **文件结构**

```
crawl4ai/
├── .env.template          # ✅ 环境变量模板（无敏感信息）
├── .gitignore            # ✅ 保护敏感文件
├── render.yaml            # ✅ Render 服务配置
├── DEPLOY_TO_RENDER.md    # ✅ 部署指南
└── ...
```

### 🔑 **API 密钥安全配置**

#### 在 Render.com 中配置（推荐）

1. **访问**: https://dashboard.render.com
2. **选择服务**: Crawl4AI service
3. **Environment Variables**: 添加以下变量

```
变量名                    值                                   说明
────────────────────────────────────────────────────────────
PORT                     10000                             Render 端口
CRAWL4AI_API_TOKEN     自动生成                             认证令牌
OPENAI_API_KEY          sk-proj-your-openai-key-here         OpenAI 密钥
DEEPSEEK_API_KEY        sk-your-deepseek-key-here              DeepSeek 密钥
ANTHROPIC_API_KEY       sk-ant-your-claude-key-here             Claude 密钥
GEMINI_API_KEY          your-gemini-key-here                   Gemini 密钥
GROQ_API_KEY           gsk_your-groq-key-here               Groq 密钥
INSTALL_TYPE            all                                  安装类型
ENABLE_GPU             false                                 GPU 支持
LOG_LEVEL              INFO                                  日志级别
MAX_CONCURRENT_REQUESTS 5                                     并发数
```

#### 或者使用 GitHub Secrets（高级）

在 GitHub 仓库中：
1. **Settings** → **Secrets and variables** → **Actions**
2. **添加 Repository secrets**:
   ```
   RENDER_API_KEY: 你的Render API密钥
   OPENAI_API_KEY: 你的OpenAI密钥
   DEEPSEEK_API_KEY: 你的DeepSeek密钥
   ```
3. **在 GitHub Actions 中使用**: 通过 ${{ secrets.VAR_NAME }} 访问

### 🛡️ **安全检查清单**

#### 部署前检查
- [ ] GitHub 仓库不包含任何 API 密钥
- [ ] .gitignore 包含敏感文件模式
- [ ] 环境变量使用占位符或从 secrets 获取
- [ ] 不在代码中硬编码任何认证信息

#### 部署后验证
- [ ] Render.com 中的环境变量已配置
- [ ] 健康检查正常: `/health`
- [ ] API 调用成功
- [ ] 日志中不显示敏感信息

### 🔄 **自动更新流程**

#### Git 推送触发
```bash
# 开发
vim config_file.py
git add .
git commit -m "update configuration"
git push origin main  # 🔄 自动触发 Render 部署
```

#### 手动触发（在 Render Dashboard）
1. 访问服务页面
2. 点击 "Manual Deploy"
3. 选择 "Deploy latest commit"

### 📊 **监控和日志**

#### Render 监控
- **实时日志**: Dashboard → Services → Logs
- **部署历史**: Dashboard → Services → Events
- **性能指标**: Dashboard → Services → Metrics
- **错误追踪**: Dashboard → Services → Errors

#### 安全监控
- **API 调用统计**: 记录调用量和频率
- **异常检测**: 监控密钥泄露或异常使用
- **访问控制**: 定期轮换 API 密钥

### 🚀 **部署验证**

#### 测试 API
```bash
# 健康检查
curl -f https://your-service.onrender.com/health

# 功能测试
curl -X POST "https://your-service.onrender.com/crawl" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://example.com"]}'
```

#### Python 集成测试
```python
import requests

response = requests.post(
    "https://your-service.onrender.com/crawl",
    json={"urls": ["https://example.com"]}
)
if response.status_code == 200:
    print("✅ 部署成功！")
else:
    print(f"❌ 错误: {response.text}")
```

### 📋 **故障排除**

#### 常见安全问题

**密钥泄露检测**
- 定期检查 GitHub Actions 日志
- 使用 GitHub Advanced Security 扫描
- 监控 API 调用异常

**环境变量问题**
- 验证变量名拼写正确
- 检查值格式（无额外空格或引号）
- 确认必需变量已配置

**部署失败**
- 检查 Render 构建日志
- 验证 Dockerfile 配置
- 确认内存和资源限制

### 🎯 **最佳实践总结**

#### ✅ **推荐做法**
1. **分离关注点**: 代码管功能，环境变量管配置
2. **最小权限原则**: 只给必要的权限
3. **定期轮换**: API 密钥定期更新
4. **监控审计**: 定期检查日志和调用记录
5. **备份策略**: 配置和代码分离备份

#### ❌ **避免做法**
1. **硬编码密钥**: 绝不在代码中包含密钥
2. **提交敏感信息**: 确保 .gitignore 正确配置
3. **忽略更新**: 及时更新依赖和安全补丁
4. **过度共享**: 不在不安全的地方分享配置

---

**🔐 采用这个安全部署方案，你的 Crawl4AI 服务将既专业又安全！**