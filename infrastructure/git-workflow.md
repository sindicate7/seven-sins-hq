# 🌿 GIT WORKFLOW - Seven Sins HQ

## Repository Structure
```
sindicate7/seven-sins-hq/
├── main/ (production code - Pride manages)
├── sin-pride/ (Pride's work branch)  
├── sin-wrath/ (Wrath's work branch)
├── sin-greed/ (Greed's work branch)
├── sin-envy/ (Envy's work branch) 
├── sin-lust/ (Lust's work branch)
├── sin-gluttony/ (Gluttony's work branch)
└── sin-sloth/ (Sloth's work branch)
```

## Individual Sin Workflow

### 1. Branch Creation (Auto)
```bash
# Each sin works in their dedicated branch
git checkout -b sin-[name]/[mission-id]
# Example: sin-wrath/auth-system-001
```

### 2. Regular Commits (Every Progress Update)
```bash
git add .
git commit -m "Progress: [mission-name] - [brief description]"
git push origin sin-[name]/[mission-id]

# Commit message examples:
# "Progress: auth-system - JWT token validation complete"
# "Progress: user-dashboard - Added responsive layout"  
# "Stuck: database-optimization - Need help with query performance"
```

### 3. Mission Completion
```bash
# Final commit with completion tag
git add .
git commit -m "Complete: [mission-name] - [summary of work]"
git push origin sin-[name]/[mission-id]

# Create PR for Pride to review
gh pr create --title "Mission Complete: [mission-name]" --body "[detailed description]"
```

## Coordinator Workflow (Pride)

### 1. Review & Merge Process
```bash
# Daily review of completed missions
git checkout main
git pull origin main

# Review each sin's completed work
git checkout sin-[name]/[mission-id]
# Code review, testing, validation

# If approved - merge to main
git checkout main  
git merge sin-[name]/[mission-id] --squash
git commit -m "Merge: [mission-name] by [sin-name] - [summary]"
git push origin main

# Clean up feature branch
git branch -d sin-[name]/[mission-id]
git push origin --delete sin-[name]/[mission-id]
```

### 2. Quality Gates
**Before merging, Pride checks:**
- [ ] Code follows team standards
- [ ] Mission requirements fully met  
- [ ] No conflicts with existing code
- [ ] Tests pass (if applicable)
- [ ] Documentation updated

## Commit Standards

### Message Format
```
[Type]: [mission-name] - [description]

Types:
- Progress: Ongoing work update
- Complete: Mission finished  
- Fix: Bug resolution
- Stuck: Blocked and need help
- Review: Code review changes
- EOD: End of day checkpoint
```

### File Organization
```
/workspaces/
  /sin-[name]/           # Individual workspace
    /active-missions/    # Current work
    /completed/         # Finished missions  
    /resources/         # Reference materials
    HEARTBEAT.md        # Individual schedule
    mission-log.md      # Personal progress log
```

## Automation Rules

### Auto-Commit Triggers
- Every mission progress update
- Every heartbeat with changes
- End of day (23:00 UTC)
- Mission status change

### Branch Protection  
- `main` branch: Pride-only writes
- Individual branches: Owner + Pride access
- Auto-delete merged branches after 7 days

## Emergency Procedures

### Merge Conflicts
1. Sin notifies Pride immediately
2. Pride resolves conflicts manually
3. Sin continues work on resolved branch

### Rollback Process
```bash
# If main needs rollback
git revert [commit-hash]  
git push origin main
# Pride handles all rollbacks
```

---
*Managed by Pride (Team Coordinator)*