# LinkedIn Daily Automation System

🚀 **Standalone Python automation for publishing daily LinkedIn articles without Make.com**

## Features

✅ **Dual Daily Publishing**
- 7 AM CST: AWS & GitHub technical articles  
- 9 PM CST: MCP & AI-focused articles

✅ **AI-Powered Content**
- GPT-4 for morning articles (AWS/GitHub)
- Claude 3.5 Sonnet for evening articles (MCP/AI)
- Automatic, unique content every day

✅ **Zero Make.com Dependency**
- Pure Python with APScheduler
- Run locally, on AWS, or Docker
- Full control over scheduling and automation

✅ **Duplicate Prevention**
- Google Sheets integration for topic tracking
- 30-day deduplication check
- Weekly topic rotation

## Quick Start (5 minutes)

### 1. Clone Repository
```bash
git clone https://github.com/Smandanapu/linkedin-daily-automation.git
cd linkedin-daily-automation
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Set Environment Variables
```bash
export OPENAI_API_KEY="your-openai-key"
export ANTHROPIC_API_KEY="your-claude-key"
export LINKEDIN_EMAIL="your-linkedin-email"
export LINKEDIN_PASSWORD="your-linkedin-password"
export GOOGLE_SHEETS_CREDS="/path/to/google-creds.json"
```

### 4. Run the Automation
```bash
python linkedin_automation.py
```

## File Structure

```
.
├── linkedin_automation.py       # Main automation script
├── requirements.txt              # Python dependencies
├── config.yaml                   # Topic configuration
├── google_creds.json            # Google Sheets authentication
├── topics/
│   ├── morning_topics.json      # AWS/GitHub topics
│   └── evening_topics.json      # MCP/AI topics
└── logs/
    └── linkedin_automation.log  # Activity logs
```

## Configuration

### API Keys Required

**OpenAI API:**
1. Go to https://platform.openai.com/api-keys
2. Create new API key
3. Set `OPENAI_API_KEY` environment variable

**Anthropic Claude:**
1. Go to https://console.anthropic.com/
2. Create new API key  
3. Set `ANTHROPIC_API_KEY` environment variable

**LinkedIn API:**
- Use email & password (linkedin-api library)
- Set `LINKEDIN_EMAIL` and `LINKEDIN_PASSWORD`

**Google Sheets:**
1. Create service account at Google Cloud Console
2. Download JSON credentials
3. Set `GOOGLE_SHEETS_CREDS` path
4. Create sheet named `LinkedIn_Automation`

### Topic Rotation

Edit `topics/morning_topics.json` and `topics/evening_topics.json`:

**Morning Topics (AWS/GitHub):**
```json
[
  "AWS EC2 Optimization: Cost vs Performance",
  "GitHub Copilot Agent Mode Deep Dive",
  "AWS RDS Performance Tuning",
  "GitHub Actions: Advanced CI/CD Patterns",
  "AWS Lambda Scaling & Concurrency",
  "GitHub Enterprise Security",
  "AWS EKS Kubernetes Best Practices"
]
```

**Evening Topics (MCP/AI):**
```json
[
  "Model Context Protocol: Security & Auth",
  "Claude 3.5 vs GPT-4: Technical Comparison",
  "OpenAI o1: Reasoning Model Deep Dive",
  "Kimi AI: Multilingual Features",
  "LLM Inference Optimization",
  "MCP Server Implementation",
  "Future of LLMs: 2026 Predictions"
]
```

## Deployment Options

### Option 1: Local Machine (Development)
```bash
python linkedin_automation.py
```

### Option 2: AWS EC2 (Production)
```bash
# Launch EC2 instance (Ubuntu 22.04)
# SSH into instance
sudo apt update
sudo apt install python3-pip python3-venv
git clone https://github.com/Smandanapu/linkedin-daily-automation.git
cd linkedin-daily-automation
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Set environment variables in ~/.bashrc
export OPENAI_API_KEY="..."
export ANTHROPIC_API_KEY="..."
export LINKEDIN_EMAIL="..."
export LINKEDIN_PASSWORD="..."
export GOOGLE_SHEETS_CREDS="..."

# Run with nohup for persistent execution
nohup python3 linkedin_automation.py > automation.log 2>&1 &
```

### Option 3: Docker Container
```bash
# Build image
docker build -t linkedin-automation .

# Run container with environment variables
docker run -d \
  -e OPENAI_API_KEY="your-key" \
  -e ANTHROPIC_API_KEY="your-key" \
  -e LINKEDIN_EMAIL="your-email" \
  -e LINKEDIN_PASSWORD="your-password" \
  -v /path/to/google_creds.json:/app/google_creds.json \
  linkedin-automation
```

## Monitoring & Logs

Check automation logs:
```bash
tail -f logs/linkedin_automation.log
```

Log output shows:
- Task execution timestamps (7 AM & 9 PM CST)
- Article generation progress
- LinkedIn posting confirmation
- Google Sheets update status
- Any errors or warnings

## Troubleshooting

### Articles Not Publishing?
1. **Check LinkedIn credentials:**
   - Verify email/password are correct
   - Disable 2FA if blocking script access
   
2. **Check AI API quotas:**
   - OpenAI: Visit https://platform.openai.com/account/usage/overview
   - Anthropic: Check console.anthropic.com
   - Ensure sufficient balance/tokens

3. **Check timezone:**
   - Verify system timezone is CST
   - Script uses `America/Chicago` timezone

### Google Sheets Not Updating?
1. Verify service account has edit access
2. Check sheet name is exactly `LinkedIn_Automation`
3. Verify column headers match expected format

### Duplicate Content?
1. Ensure topics list has 7+ unique topics
2. Script rotates through list cyclically
3. Deduplication checks last 30 days

## Performance Metrics

**Expected Results After 1 Week:**
- 14 articles published (2 daily × 7 days)
- ~2-3 minutes per article generation
- Total API calls: ~200-300 (depending on retry)
- Estimated cost: $3-5 for the week

## API Costs Estimate

| API | Model | Cost/1K tokens | Monthly Cost |
|-----|-------|-----------------|---------------|
| OpenAI | GPT-4 | $0.03 input / $0.06 output | ~$20-25 |
| Anthropic | Claude 3.5 | $0.003 input / $0.015 output | ~$5-8 |
| LinkedIn | Free API | Free | Free |
| Google Sheets | Free | Free | Free |
| **Total** | | | **$25-33/month** |

## Advanced Configuration

### Custom Scheduling

Edit the cron triggers in `linkedin_automation.py`:
```python
# Different time
self.scheduler.add_job(
    self.task_morning_article,
    CronTrigger(hour=8, minute=30, timezone=CST)  # 8:30 AM instead of 7 AM
)

# Multiple times per day
self.scheduler.add_job(
    self.task_morning_article,
    CronTrigger(hour=7, minute=0, timezone=CST)
)
self.scheduler.add_job(
    self.task_morning_article,
    CronTrigger(hour=12, minute=0, timezone=CST)
)
```

### Custom AI Prompts

Edit prompts in `ContentGenerator` class to customize article tone, length, or style.

## Contributing

Want to improve this automation?
1. Fork the repository
2. Create feature branch
3. Submit pull request

## License

MIT License - See LICENSE file

## Support

Issues? Questions? 
- GitHub Issues: https://github.com/Smandanapu/linkedin-daily-automation/issues
- Documentation: Check the wiki for advanced guides

---

**Built with ❤️ for LinkedIn automation without Make.com**
