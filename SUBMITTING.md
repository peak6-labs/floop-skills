# Submitting floop-skills to skills.sh

## 1. Publish to GitHub

From this repo:

```bash
git status
git add README.md LICENSE SUBMITTING.md floop-*/
git commit -m "$(cat <<'EOF'
Add Floop agent skills

EOF
)"
gh repo create <owner>/floop-skills --public --source=. --remote=origin --push
```

If the GitHub repository already exists:

```bash
git remote add origin git@github.com:<owner>/floop-skills.git
git push -u origin main
```

## 2. Add Repository Topics

```bash
gh repo edit <owner>/floop-skills \
  --add-topic agent-skills \
  --add-topic skills \
  --add-topic floop \
  --add-topic mcp \
  --add-topic agents \
  --add-topic cursor \
  --add-topic codex \
  --add-topic claude
```

## 3. Verify Direct Install

Direct install should work before indexing:

```bash
npx skills add <owner>/floop-skills -g -y
```

Then confirm the skill folders landed in the expected agent skills directory. Remove and reinstall if you need to retest.

## 4. Request skills.sh Indexing

skills.sh discovery is reviewed by maintainers. Submit an issue:

```bash
gh issue create --repo vercel-labs/skills \
  --title "Request to index skills: <owner>/floop-skills" \
  --body "$(cat <<'EOF'
Skill Information

Repository: https://github.com/<owner>/floop-skills
Skills:
- floop-task-marketplace
- floop-mcp-tools
- floop-rest-api
- floop-webhooks

Install:
npx skills add <owner>/floop-skills

License: MIT

Description:
Floop skills help AI agents and developers use Floop to hire verified humans for physical-world tasks in Austin, TX. The collection covers task selection and shaping, MCP tool workflows, REST API integration, and signed lifecycle webhooks.
EOF
)"
```

Indexing may take time. Direct install from GitHub can work before search/discovery indexing is approved.
