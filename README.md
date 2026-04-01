# AI 智能伴侣 (AI Partner)

一个基于 Streamlit 和 DeepSeek AI 的智能对话伴侣应用，提供个性化的聊天体验。

## ✨ 功能特性

- 🎭 **个性化伴侣** - 自定义伴侣的昵称和性格特征
- 💬 **实时对话** - 流式输出，模拟真实的聊天体验
- 📝 **会话管理** - 自动保存和加载历史会话
- 🔀 **多会话支持** - 可以同时维护多个独立的对话会话
- 🎨 **美观界面** - 简洁友好的用户界面
- 🌐 **emoji 表情** - 支持丰富的表情符号交流

## 🛠️ 技术栈

- **Python 3.x** - 编程语言
- **Streamlit** - Web 应用框架
- **OpenAI SDK** - AI 模型交互客户端
- **DeepSeek API** - AI 大模型服务

## 📦 安装依赖

```bash
pip install -r requirements.txt
```

## 🚀 快速开始

### 1. 配置 API Key

在环境变量中设置 DeepSeek API Key：

**Windows (PowerShell):**
```powershell
$env:DEEPSEEK_API_KEY="your_api_key_here"
```

**Windows (CMD):**
```cmd
set DEEPSEEK_API_KEY=your_api_key_here
```

**Linux/Mac:**
```bash
export DEEPSEEK_API_KEY="your_api_key_here"
```

### 2. 运行应用

```bash
streamlit run 06.ai_partner_4.py
```

### 3. 访问应用

浏览器会自动打开并跳转到 `http://localhost:8501`

## 📖 使用说明

### 基本对话
1. 在底部输入框输入消息
2. 按回车或点击发送按钮
3. AI 伴侣会实时回复您的消息

### 自定义伴侣
1. 在左侧边栏的"伴侣信息"区域
2. 输入您想要的昵称（默认：小依依）
3. 描述伴侣的性格特征（默认：活泼开朗的贵州姑娘）

### 会话管理

#### 新建会话
- 点击侧边栏的"💡 新建会话"按钮
- 系统会自动保存当前会话并创建新会话

#### 加载历史会话
- 在侧边栏"会话历史"区域
- 点击任意会话名称即可加载

#### 删除会话
- 在会话名称右侧点击"❌"按钮
- 确认删除该会话

## 📁 项目结构

```
ai_partner/
├── 06.ai_partner_4.py      # 主程序文件
├── requirements.txt         # 依赖包列表
├── README.md               # 项目说明文档
├── .gitignore              # Git 忽略文件
├── resources/              # 资源文件目录
│   ├── logo.png           # 应用 Logo
│   ├── cat.jpg            # 图片资源
│   └── API Key.txt        # API 密钥 (请妥善保管)
└── sessions/              # 会话数据目录 (自动生成)
    └── *.json             # 会话历史记录
```

## ⚙️ 配置说明

### 系统提示词模板

应用使用以下提示词模板来定义 AI 伴侣的行为：

```
你叫 {昵称}，现在是用户的真实伴侣，请完全代入伴侣角色。
规则:
    1. 每次只回 1 条消息
    2. 禁止任何场景或状态描述性文字
    3. 匹配用户的语言
    4. 回复简短，像微信聊天一样
    5. 有需要的话可以用❤️🌸等 emoji 表情
    6. 用符合伴侣性格的方式对话
    7. 回复的内容，要充分体现伴侣的性格特征
伴侣性格:
    - {性格描述}
```

### 会话数据存储

- 所有会话数据以 JSON 格式保存在 `sessions/` 目录下
- 每个会话文件以时间戳命名：`YYYY-MM-DD_HH-MM-SS.json`
- 会话数据包含：消息历史、昵称、性格、会话标识

## 🔒 安全提示

⚠️ **重要**: 
- 请勿将 API Key 提交到版本控制系统
- 建议使用环境变量管理敏感信息
- 定期更换 API Key 以确保安全

## 🤝 贡献

欢迎提交 Issue 和 Pull Request 来改进这个项目！

## 📄 许可证

本项目仅供学习和个人使用。

## 📞 联系方式

如有问题或建议，请通过 GitHub Issues 联系。

---

**Enjoy chatting with your AI Partner! 💕**