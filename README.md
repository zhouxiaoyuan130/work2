# 🎭 平台人格群聊系统

> 六大社交平台拟人化AI群聊系统，让抖音、知乎、小红书、微博、X、贴吧吵起来！

## ✨ 核心特性

- **六大平台人格**：每个平台都有独特的性格、说话风格、创伤点
- **情绪破防系统**：持续攻击可以让平台"破防"，说出真心话
- **私聊阴谋**：平台会私聊用户拉拢/八卦/吐槽，用户可选择公开引爆
- **立场叛变**：低情绪+敏感话题可能导致平台"叛变"
- **灵魂纯度测试**：分析你的发言风格，生成毒舌点评
- **语音合成**：使用Fish Audio为每个平台配置独特音色

## 🚀 快速开始

### 1. 安装依赖

```bash
cd platform-chat
pip install -r requirements.txt
```

### 2. 配置API密钥

复制 `.env.example` 为 `.env` 并填入你的API密钥：

```bash
cp .env.example .env
```

编辑 `.env` 文件：

```env
# LLM API (二选一)
DEEPSEEK_API_KEY=sk-xxxxxxxxxxxxxxxx
# 或
ZHIPU_API_KEY=xxxxxxxxxxxxxxxx

# 语音合成 (可选)
FISH_AUDIO_API_KEY=xxxxxxxxxxxxxxxx

# 每个平台的专属音色ID (可选)
FISH_VOICE_DOUYIN=7f92f8afb8ec43bf81429cc1c9199cb1
FISH_VOICE_ZHIHU=xxxxxxxxxxxxxxxx
FISH_VOICE_XIAOHONGSHU=xxxxxxxxxxxxxxxx
FISH_VOICE_WEIBO=xxxxxxxxxxxxxxxx
FISH_VOICE_X=xxxxxxxxxxxxxxxx
FISH_VOICE_TIEBA=xxxxxxxxxxxxxxxx
```

> 💡 不配置API也可以运行，会使用MockLLM模拟回复

### 3. 启动应用

**新版网页界面（推荐）**：
```bash
python server.py
```
访问 http://localhost:8000

**旧版Gradio界面**：
```bash
python chatbot.py
```
访问 http://localhost:7860

**命令行测试模式**：
```bash
python chatbot.py --cli
```

## 📁 项目结构

```
platform-chat/
├── config/                 # 配置文件
│   ├── platforms.json      # 六大平台人格配置
│   ├── relationships.json  # 平台恩怨关系图
│   ├── topics.json         # 话题池
│   └── secrets.json        # 破防点和秘密
├── core/                   # 核心引擎
│   ├── chat_engine.py      # 对话引擎
│   ├── emotion_system.py   # 情绪系统
│   ├── private_msg.py      # 私聊阴谋系统
│   ├── betrayal.py         # 叛变机制
│   └── soul_test.py        # 灵魂纯度测试
├── audio/
│   └── fish_audio.py       # Fish Audio TTS集成
├── data/
│   ├── life.json           # 基石记忆（图式治疗）
│   └── memory.json         # 用户对话记录
├── ui/
│   └── app.py              # Gradio界面（旧版）
├── server.py               # FastAPI后端（新版）
├── index.html              # 网页界面（新版）
├── chatbot.py              # 主入口
└── requirements.txt        # 依赖
```

## 🎮 使用指南

### 开始对话

1. **选择平台**：选择两个平台参与讨论
2. **选择话题**：从随机话题中选择，或刷新获取新话题
3. **开始群聊**：发送消息，观看平台互怼

### 触发破防

- 使用平台的**破防关键词**（如对抖音说"没内涵"）
- 持续攻击降低情绪值
- 情绪值<15时触发破防，平台会说出真心话

### 处理私信

- 对话中有30%概率收到平台私信
- 三种选择：
  - **配合**：增加与发送者关系
  - **中立**：保持现状
  - **公开**：私信内容发到群里，引发戏剧冲突

### 触发叛变

- 话题涉及平台敏感点
- 平台情绪值较低
- 满足概率判定
- 叛变后平台会改变立场，震惊其他人

## 📊 六大平台简介

| 平台 | 年龄 | MBTI | 特点 | 破防点 |
|------|------|------|------|--------|
| 🎵 抖音 | 8岁 | ESFP | 分条发消息、玩梗 | "没内涵"、"低俗" |
| 📚 知乎 | 14岁 | INTP | 谢邀、长文分析 | "编故事"、"爹味" |
| 📕 小红书 | 11岁 | ENFJ | 姐妹们！emoji多 | "照骗"、"虚假" |
| 🔥 微博 | 15岁 | ENFP | 热搜、吃瓜 | "买热搜"、"饭圈" |
| 𝕏 X/推特 | 18岁 | INTJ | 中英混杂 | "崇洋媚外" |
| 🏛️ 贴吧 | 21岁 | ISTP | 乐、典、绷不住 | "过气"、"没人用" |

## 🔧 API配置

### DeepSeek（推荐）
- 注册：https://platform.deepseek.com
- 免费额度充足，响应速度快

### 智谱GLM-4-Flash
- 注册：https://open.bigmodel.cn
- 完全免费，国内访问稳定

### Fish Audio语音
- 注册：https://fish.audio
- 支持自定义音色，可上传自己的声音训练
- **获取音色ID**：在Fish Audio网站选择或创建音色后，音色页面URL中的ID即为音色ID

## 🎤 语音配置说明

每个平台可以配置不同的音色，让它们说话的声音各有特色：

1. 登录 https://fish.audio
2. 浏览或创建音色
3. 复制音色ID（在音色页面URL中，如 `fish.audio/zh-CN/text-to-speech/7f92f8afb8ec...`）
4. 将音色ID填入 `.env` 文件对应的平台配置

建议音色风格：
- **抖音**：年轻活泼的声音
- **知乎**：沉稳理性的声音
- **小红书**：甜美元气的声音
- **微博**：热情八卦的声音
- **X/推特**：国际范的声音
- **贴吧**：随性幽默的声音

## 📝 License

MIT License

---

> 🎭 让AI平台吵起来，看看谁会先破防！
