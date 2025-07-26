> [!NOTE] 
> A slightly more serious version of this note is here: https://github.com/ErnieAtLYD/retrospect-ai/wiki/README.md-(Beta-Tester-Edition)


## Greetings, Beta Tester!

Hi everyone, thanks again for being a beta tester!

**Retrospect AI** is an Obsidian plugin that creates AI-powered weekly journal summaries and comprehensive behavioral analysis. 

Basically, it takes all your scattered, probably cringe daily notes and feeds them to an AI that somehow manages to find patterns in your emotional chaos better than you ever could. It's like having a therapist who never judges you for eating cereal for dinner four nights in a row, except this therapist costs you API credits instead of your firstborn child.

## **🧪 We're All Guinea Pigs Here**

But of course, this is beta software, which means it's probably going to break in weird ways, and I need you to tell me how. Welcome to the experiment! 

INSTALL THE PLUGIN and see if you can get it to generate insights from your daily or weekly journal entries (if you keep those). Message me with any questions you will inevitably have. I'm looking for feedback on basically everything:
- Does this thing actually work, or am I delusional?
- Can you install it without wanting to throw your computer out the window?
- Does the AI make you feel understood or like a robot with commitment issues is psychoanalyzing you?
- How badly does it perform when you have 10,000 notes about your cat?
- When it inevitably breaks, what creative ways does it choose to fail?

Go down to the Contact Me section to learn about ways you can... wait for it... contact me.

## 💻 **What You Need**

**Minimum Requirements:** 
- Obsidian Desktop (v0.15.0+), because this is a plugin for Obsidian. Your Obsidian instance should have journal-based entries, because that's literally the point of the entire plugin. At least a week's worth is helpful.
- If you want to run AI locally, you'll need Ollama. The minimum requirements are 8GB RAM and 4GB storage.
- Otherwise, you'll want OpenAI. The minimum requirements are an internet connection and a willingness to pay a corporation to understand your feelings.

## 🚀 **Getting Started**

### 1. Installing the Plugin

**Option A: Using BRAT (Recommended for beta testers)**

1. Install the [BRAT plugin](https://github.com/TfTHacker/obsidian42-brat) from Obsidian's Community Plugins
2. Enable BRAT in your plugin settings
3. Open Command Palette (`Ctrl/Cmd + P`) and run "BRAT: Add a beta plugin for testing"
4. Enter this repository URL: `https://github.com/ErnieAtLYD/retrospect-ai`
5. Click "Add Plugin" and enable "Retrospect AI" in Community Plugins settings
6. Follow the prompts, which include installing an LLM such as OpenAI (easier to use) or Ollama.

**Option B: Manual Installation**

1. Download the latest release of the plugin from GitHub from this page: https://github.com/ErnieAtLYD/retrospect-ai 
2. Extract to your `.obsidian/plugins/retrospect-ai/` folder
3. Enable "Retrospect AI" in Community Plugins settings
4. Follow the prompts, which include installing an LLM such as OpenAI (easier to use) or Ollama

### 2. Adding an LLM

**The Easier Route (Recommended for Beta Testers Who Value Sanity)**: OpenAI

- Open plugin settings (Settings → Community Plugins → Retrospect AI)
- Set LLM Provider to "OpenAI"
- Add your OpenAI API key (get one at [platform.openai.com](https://platform.openai.com/api-keys) and prepare to pay for robot therapy)
- Choose GPT-4o Mini (best bang for your emotional buck)

**The Paranoid Route (For People Who Don't Trust Corporations With Their Feelings)**: Ollama

- Install Ollama from [ollama.com](https://ollama.com)
- Download a model:  At the command line, enter `ollama pull llama3.1:8b` (this will take forever and use all your bandwidth)
- In plugin settings, set LLM Provider to "Ollama"
- Set Model to `llama3.1:8b` 

If you don't know which option to choose, go the Easy Route unless you Have Strong Opinions about AI and safety.


## 🚨 Beta Limitations

**Not Yet Available:**
- Mobile app support (desktop only)
- Third-party integrations (calendars, task managers)
- Visual charts and graphs
- Advanced analytics dashboard

**Coming Soon:**
- Enhanced pattern visualization
- Mobile compatibility
- Additional AI model support (Anthropic)

## 🚀 **Dropping a Line**

- **Filing a bug or requesting a feature:** Go to https://github.com/ErnieAtLYD/retrospect-ai/issues and click on the "New Issue" button.
- **OPTIONAL:** join the Discord if you prefer to chat with me in real-time on there: https://discord.gg/HPCsZM5B 
  - (admittedly, I'm new to it; teach me everything you know) 
- **OPTIONAL:** You can email me directly at e@erniehsiung.com if you have any questions!

This beta round will run from now until August 15th. After that, I’ll conduct a feedback sweep and prepare for a public release. 