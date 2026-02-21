# 🤖 AI Toolkit

> Bộ công cụ AI Agent tái sử dụng cho mọi dự án. Chỉ cần copy vào root project là AI Agent tự nhận diện.

## 📦 Bao gồm

### Antigravity Kit (`.agent/`)
- **20 Agents**: orchestrator, project-planner, frontend-specialist, backend-specialist, mobile-developer, debugger, security-auditor, game-developer...
- **34+ Skills**: clean-code, brainstorming, puppeteer-stealth, frontend-design, mobile-design, api-patterns, database-design, testing-patterns, vulnerability-scanner, performance-profiling...
- **11 Workflows**: /create, /plan, /debug, /deploy, /test, /orchestrate, /enhance, /preview, /status, /brainstorm, /ui-ux-pro-max
- **4 Scripts**: checklist.py, verify_all.py, security_scan.py, lint_runner.py

### HiveMind Context Governance (`.hivemind/`)
- Context management & AI memory
- Session tracking & planning
- Code mapping & documentation

### Custom Skills (đặc biệt)
- `puppeteer-stealth`: Bộ kỹ năng chống phát hiện trình duyệt tự động hóa (anti-detect, fingerprint spoofing, CDP patterns, Google Botguard evasion)

## 🚀 Cách sử dụng

### Cho dự án mới
```powershell
# Clone toolkit
git clone https://github.com/YOUR_USERNAME/ai-toolkit.git

# Copy vào project
xcopy /E /I "ai-toolkit\.agent" "YourProject\.agent"
xcopy /E /I "ai-toolkit\.hivemind" "YourProject\.hivemind"
copy "ai-toolkit\GEMINI.md" "YourProject\GEMINI.md"
```

### Yêu cầu bổ sung
- **Skill Seekers** (cào thêm tài liệu): `pip install skill-seekers`
- **Antigravity Panel** (VS Code Extension): Tìm `n2ns.antigravity-panel` trong Extensions

## 📁 Cấu trúc
```
ai-toolkit/
├── .agent/                  # Antigravity Kit
│   ├── agents/              # 20 AI Agent personas
│   ├── skills/              # 34+ Skills (bao gồm puppeteer-stealth)
│   ├── workflows/           # 11 Workflow commands
│   ├── scripts/             # Automation scripts
│   ├── rules/               # Global rules
│   └── ARCHITECTURE.md      # System map
├── .hivemind/               # HiveMind Context Governance
│   ├── memory/              # AI memory persistence
│   ├── plans/               # Project plans
│   ├── sessions/            # Session tracking
│   ├── state/               # Current state
│   └── config.json          # HiveMind config
└── GEMINI.md                # AI behavior rules (copy vào root project)
```

## ⚙️ Tương thích
- **IDE**: Cursor, VS Code, Windsurf
- **AI Models**: Claude, Gemini, GPT-4, DeepSeek
- **OS**: Windows, macOS, Linux

## 📝 License
MIT
