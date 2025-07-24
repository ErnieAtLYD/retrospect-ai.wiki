# Retrospect AI

> **Transform your daily notes into meaningful weekly reflections with AI**

A simple, focused Obsidian plugin that creates thoughtful weekly summaries from your journal entries using OpenAI or local Ollama models.

## 🧪 Beta Testing

**Welcome Beta Testers!** This is an early version of Retrospect AI. We're looking for feedback on:
- Core functionality and ease of use
- Installation and setup experience
- Analysis quality and usefulness
- Performance with different vault sizes
- Any bugs or unexpected behavior

**How to Provide Feedback:**
- [GitHub Issues](https://github.com/ErnieAtLYD/retrospect-ai/issues) for bugs and feature requests

## 💻 System Requirements

**Minimum Requirements:**
- Obsidian Desktop (v0.15.0+)
- For Ollama: 8GB RAM, 4GB storage for models
- For OpenAI: Internet connection, API account

**Recommended:**
- 16GB RAM for larger models
- SSD storage for better performance
- A folder in your Obsidian instance where you keep all daily notes, such as `/journal/daily-folder` 

## ✨ Core Features

**📖 One-Click Weekly Summaries**: Click the book icon or run a command to generate thoughtful weekly reflections from your journal entries.

**🔍 Smart Collection**: Automatically finds notes from the past 7 days (configurable) and skips notes with `#private` tag to protect sensitive content.

**🤖 AI-Powered Analysis**: Uses OpenAI or local Ollama models to create thoughtful, encouraging reflections with insights about patterns, themes, and growth.

**📁 Organized Output**: Saves summaries in `Summaries/` folder with backlinks to source notes.

## 🚀 Quick Start

### 1. Install

#### Option A: Using BRAT (Recommended for beta)
1. Install the [BRAT plugin](https://github.com/TfTHacker/obsidian42-brat) from Obsidian's Community Plugins
2. Enable BRAT in your plugin settings
3. Open Command Palette (`Ctrl/Cmd + P`) and run "BRAT: Add a beta plugin for testing"
4. Enter this repository URL: `https://github.com/ErnieAtLYD/retrospect-ai`
5. Click "Add Plugin" and enable "Retrospect AI" in Community Plugins settings

#### Option B: Manual Installation
- Download the latest release from GitHub
- Extract to your `.obsidian/plugins/retrospect-ai/` folder
- Enable "Retrospect AI" in Community Plugins settings

### 2. Choose Your AI Provider

**For Simplicity (Beta Testers Recommended)**: Use OpenAI
- Open plugin settings (Settings → Community Plugins → Retrospect AI)
- Set LLM Provider to "OpenAI" 
- Add your OpenAI API key (get one at [platform.openai.com](https://platform.openai.com/api-keys))
- Choose GPT-4o Mini (best cost/quality balance)

**For Privacy**: Use Ollama (Local AI)
- Install Ollama from [ollama.com](https://ollama.com)
- Download a model: `ollama pull llama3.1:8b`
- In plugin settings, set LLM Provider to "Ollama"
- Set Model to `llama3.1:8b`

## 🎯 Your First Weekly Summary (2 minutes)

### What You'll Do:
1. **Click the 📖 book icon** in your left sidebar (or use Cmd+P → "Create Weekly Journal Summary")
2. **Wait 10-30 seconds** while the AI analyzes your recent notes
3. **Find your summary** in the new `Summaries/` folder

### What You'll See:
A new note called something like `Weekly Reflection - 2024-01-21.md` containing:
- **Key themes** from your week's writing
- **Emotional patterns** the AI noticed  
- **Important insights** drawn from your entries
- **Links back** to your original notes

### Example: If you wrote about...
- Monday: "Stressed about the presentation"
- Wednesday: "Presentation went great!"
- Friday: "Feeling more confident at work"

**Your summary might say:** *"This week showed a journey from anxiety to confidence, with your presentation serving as a turning point. The progression from Monday's stress to Friday's self-assurance suggests you're building resilience in challenging situations..."*

### Beta Tester Mission:
After trying this, tell us:
- Was it obvious what to do?
- Did the result surprise you?
- How long did it actually take?

## 📝 Example Output

### Weekly Reflection

```markdown
# Weekly Reflection - 2024-01-21

*Generated on 2024-01-21 at 14:30*

## Key Themes This Week
This week showed a beautiful progression in your creative projects...

## Emotional Journey
I notice a shift from Monday's uncertainty to Friday's confidence...

## Important Insights
Your reflection on work-life balance reveals...

## Areas for Future Reflection
Consider exploring how your morning routine impacts...

---

## Source Notes
- [[2024-01-15 Daily Note]]
- [[2024-01-16 Daily Note]]
- [[Team Meeting Notes]]
- [[Weekend Thoughts]]

---
*This reflection was generated from 4 journal entries from the past 7 days.*
```

## 🔍 Advanced Analysis Features

Once you're comfortable with basic summaries, explore these powerful analysis tools:

### Pattern Recognition
- **📊 Behavioral Patterns**: Detect patterns in mood, activities, sleep, and productivity
- **📈 Trend Analysis**: Identify trends over time with word count, sentiment tracking
- **💡 AI-Powered Insights**: Generate semantic insights and actionable recommendations

### Advanced Commands
- **"Analyze Patterns"** - Detect behavioral patterns in your notes
- **"Analyze Trends"** - Identify trends over 14-day periods  
- **"Comprehensive Analysis"** - Full analysis with AI insights and summaries
- **"Clear Analysis Cache"** - Reset cached analysis results

### Performance Features
- **⚡ High-Performance Caching**: Multi-level caching with TTL and disk persistence
- **📊 Comprehensive Reports**: Detailed analysis with patterns, trends, and insights
- **🎯 Configurable Analysis**: Adjustable confidence thresholds and preferences
- **⏰ Automatic Scanning**: Optional scheduled analysis (daily/weekly)

## ⚙️ Settings

### Core Settings
| Setting | Description | Default |
|---------|-------------|---------|
| **LLM Provider** | Choose between OpenAI or Ollama | OpenAI |
| **OpenAI API Key** | Your API key for generating reflections (OpenAI only) | *Required for OpenAI* |
| **OpenAI Model** | Which OpenAI model to use | GPT-4o Mini |
| **Ollama Base URL** | Ollama server endpoint | http://localhost:11434 |
| **Ollama Model** | Local model name (must be installed) | llama3.1:8b |
| **Days to Include** | How far back to look for entries | 7 days |
| **Reflection Output Folder** | Where to save generated summaries | Summaries |
| **Exclude Private Notes** | Skip notes with #private tag | Enabled |

### Security Settings (OpenAI only)
| Setting | Description | Default |
|---------|-------------|---------|
| **API Key Storage** | Choose encrypted or plain text storage | Plain Text |
| **Enable Encryption** | Encrypt API key with master password | Disabled |

**🔐 Recommended**: Enable encryption for your OpenAI API key using a master password for enhanced security.

## 🔒 Privacy & Security

- **🔐 Encrypted Storage**: Optional AES-256 encryption for API keys with master password
- **🏠 Local Processing**: Choose between cloud AI (OpenAI) or fully local processing (Ollama)
- **🏷️ Privacy Tags**: Automatically excludes notes with `#private`
- **🚫 No Storage**: Your data isn't stored by OpenAI; Ollama keeps everything local
- **⚖️ Full Control**: You choose what gets analyzed and where it's processed

### Why Choose Ollama?
- **🔒 Complete Privacy**: All processing happens locally on your device
- **💰 Zero Cost**: No API fees after initial setup
- **🌐 Offline Operation**: Works without internet connection
- **🎛️ Full Control**: Customize models and parameters to your preferences

## 🦙 Ollama Setup Details

### Installation
1. Download and install Ollama from [ollama.com](https://ollama.com)
2. Start the Ollama service (usually runs automatically)
3. Download a model: `ollama pull llama3.1:8b`

### Recommended Models
- **llama3.1:8b** - Best balance of performance and quality (default)
- **llama3.1:7b** - Smaller, faster option for lower-end hardware
- **mistral:7b** - Alternative high-quality model
- **qwen2.5:7b** - Excellent multilingual support

### Troubleshooting
- **Connection Failed**: Ensure Ollama is running (`ollama serve`)
- **Model Not Found**: Verify model is installed (`ollama list`)
- **Slow Responses**: Increase timeout in settings or use smaller model

## 💡 How It Works

### Manual Analysis
1. **Scans** your vault for notes modified in the last N days
2. **Filters** out any notes containing `#private` tag
3. **Combines** the content and sends to your chosen AI provider
4. **Creates** a structured reflection focusing on themes, patterns, insights, and growth

### Automatic Scanning (Optional)
When enabled, the plugin can:
1. **Monitor** your journal entries automatically 
2. **Run** analysis at scheduled intervals (daily/weekly)
3. **Generate** reports without manual intervention

## 🎯 Perfect For

- **Daily Journaling**: Reflect on your week's entries
- **Personal Growth**: Identify patterns and insights  
- **Life Review**: Create meaningful weekly retrospectives
- **Mindfulness**: Gain perspective on your thoughts and experiences

## ⚠️ Beta Limitations

**Not Yet Available:**
- Mobile app support (desktop only)
- Third-party integrations (calendars, task managers)
- Visual charts and graphs
- Advanced analytics dashboard

**Coming Soon:**
- Enhanced pattern visualization
- Mobile compatibility  
- Additional AI model support

## 🛠️ Technical Details

### Architecture
- **Service-Based Design**: Modular architecture with dependency injection
- **TypeScript**: Full type safety with comprehensive interfaces
- **Web Crypto API**: Native browser encryption for security
- **Comprehensive Testing**: 43+ unit tests ensuring reliability
- **Analysis Engine**: Multi-layered system with pattern recognition and AI insights
- **Performance Caching**: Intelligent caching with configurable TTL

### Quality & Reliability
- **Robust Error Handling**: Graceful degradation and user-friendly messages
- **Memory Management**: Proper cleanup and disposal of sensitive data
- **Security First**: No secrets in logs, secure random generation
- **Performance Optimized**: Lazy initialization and intelligent caching

## 🤝 Contributing

This plugin embraces simplicity and security! Contributing guidelines:
1. Keep it focused on journal reflection and analysis
2. Maintain clean, readable code with comprehensive tests
3. Prioritize user experience and security over features
4. Follow the service-based architecture patterns

## 📄 License

MIT License - feel free to use, modify, and share!

## 🙏 Acknowledgments

Built for the Obsidian community with a focus on simplicity and user value.

---

**Ready to transform your journaling practice?** Install Retrospect AI today and start gaining deeper insights from your notes! 📖✨