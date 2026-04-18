
# Gemini Autocoder 🧠⚡

An autonomous AI team that lives in your terminal. Give it one prompt, and watch specialized Gemini agents argue, plan, and write production-ready code for you in seconds.

> **How it works:** Instead of one generic AI, Gemini Autocoder routes your prompt to a PM, a specialized Expert, and a Code Reviewer. They collaborate in the background to give you the perfect output.



## 🌟 Why Developers Love It
- **Zero Boilerplate:** Skip the setup. Get working code immediately.
- **Specialized Intelligence:** A React agent writes better React than a generic Python agent.
- **Built-in Code Review:** Catches its own bugs before you even run the code.
- **Works with Gemini CLI:** Seamlessly integrates using the native `@` syntax.

## ⚡ Setup in 30 Seconds

```bash
git clone https://github.com/sidhant947/gemini-autocoder.git && cp -r gemini-autocoder/src/agents .gemini/agents/ && rm -rf gemini-autocoder
```
*(Requires [Gemini CLI](#) installed and configured with your API key)*

## 🎮 See It In Action

Just invoke any agent using the `@` syntax in your terminal:

```bash
@python-expert Refactor this function to use asyncio
```
**What happens under the hood:**
> `[PM Agent]: User wants async refactoring. Delegating to Python Expert...`  
> `[Python Expert]: Analyzing bottlenecks... Generating async/await structure...`  
> `[Reviewer Agent]: Checking for event loop conflicts. Looks solid. Outputting code.`

## 🗂️ The AI Team (125+ Agents)

You have an entire tech company at your fingertips. 

| Department | Examples | Count |
| :--- | :--- | :---: |
| **💻 Languages** | `@python-expert`, `@rust-expert`, `@go-expert`, `@zig-expert` | 40+ |
| **⚛️ Frameworks** | `@react-expert`, `@nextjs-expert`, `@django-expert` | 25+ |
| **☁️ Cloud & DevOps** | `@aws-architect`, `@kubernetes-expert`, `@terraform-expert` | 20+ |
| **🧠 AI & Data** | `@pytorch-expert`, `@langchain-expert`, `@mlops-expert` | 20+ |
| **🔒 Security** | `@pentester`, `@appsec-expert`, `@cryptography-expert` | 20+ |
| **📱 Mobile** | `@swiftui-expert`, `@jetpack-expert`, `@flutter-expert` | 10+ |
| **🎨 Design** | `@figma-expert`, `@motion-expert`, `@ui-ux-expert` | 10+ |

*(Type `@` in your terminal to autocomplete and see the full list)*

## 🛠️ Customization

Want to add your own company's internal best practices? 

Simply create a Markdown file with YAML frontmatter inside `.gemini/agents/`. 

```markdown
---
name: internal-api-expert
description: Expert in our internal microservices architecture.
---
You are an expert in our internal API gateway...
```
It will instantly become available via `@internal-api-expert`.

## 📜 License
MIT



