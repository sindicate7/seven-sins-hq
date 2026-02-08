# 🎯 MISSION COMMAND SYSTEM

## Mission Assignment Format

### Create New Mission
```
@pride mission create:
Title: [clear, actionable mission name]  
Assign: @[sin-name] or [sin-role]
Priority: [CRITICAL|HIGH|MEDIUM|LOW]
Deadline: [YYYY-MM-DD HH:MM] or [relative: "2 days", "1 week"]
Description: [detailed requirements]
Tags: [comma, separated, keywords]
```

**Example:**
```
@pride mission create:
Title: Build user authentication system
Assign: @wrath  
Priority: HIGH
Deadline: 2026-02-15 18:00
Description: Implement JWT-based auth with login/logout/register. Include password hashing, session management, and role-based access control.
Tags: backend, security, auth, api
```

## Mission Status Updates

### Progress Updates (By Assigned Sin)
```
@pride mission update [mission-id]:
Status: [ACTIVE|STUCK|BLOCKED|REVIEW|COMPLETED]
Progress: [what was accomplished]
Hours: [time spent]  
Next: [next steps]
Blockers: [issues preventing progress]
ETA: [updated completion estimate]
```

### Quick Status Commands
```
@pride mission progress: [mission-id] - [brief update]
@pride mission stuck: [mission-id] - [what's blocking me]  
@pride mission complete: [mission-id] - [summary]
@pride mission help: [mission-id] - [what kind of help needed]
```

## Mission Management (Pride Only)

### Mission Controls
```
@pride mission list [sin-name|status|priority]
@pride mission reassign [mission-id] @[new-sin]
@pride mission priority [mission-id] [new-priority]  
@pride mission deadline [mission-id] [new-deadline]
@pride mission cancel [mission-id] [reason]
@pride mission review [mission-id] [approved|changes-needed]
```

### Bulk Operations
```
@pride mission batch:
- create: [title] @[sin] [priority] [deadline]
- create: [title] @[sin] [priority] [deadline]  
- update: [id] status=[new-status]
```

## Automated Responses

### Mission Created ✅
```
🎯 Mission Created: [title]
ID: [mission-id]
Assigned: @[sin-name] 
Priority: [priority]
Deadline: [deadline]
Status: PENDING → ACTIVE

@[sin-name] Your mission awaits! Check your individual channel for details.
```

### Progress Update Acknowledged ✅  
```
📊 Progress Update Logged: [mission-title]
Status: [status] | Hours: [hours] | ETA: [eta]
[progress-summary]

Good work, @[sin-name]! 🔥
```

### Mission Completed 🎉
```
🎉 MISSION ACCOMPLISHED: [title]  
Completed by: @[sin-name]
Time: [actual-hours] hours
Quality: [Pride's review score]

Branch sin-[name]/[mission-id] ready for merge review.
Celebration unlocked! 🍾
```

### Help Requested 🚨
```
🚨 MISSION SUPPORT REQUEST: [title]
Sin: @[sin-name] needs help with: [blocker-description]

Team: Who can assist? React with 💪 to volunteer.
Priority: [mission-priority] | Deadline: [deadline]
```

## Status Tracking

### Mission States
- **PENDING** → Assigned but not started
- **ACTIVE** → Currently being worked on  
- **STUCK** → Blocked, needs help/resources
- **BLOCKED** → External dependency preventing progress
- **REVIEW** → Complete, awaiting Pride's quality check
- **COMPLETED** → Finished and merged to main
- **CANCELLED** → Mission terminated

### Priority Levels
- **CRITICAL** → Drop everything, work now
- **HIGH** → Work on this today  
- **MEDIUM** → Complete within deadline
- **LOW** → Fill-in work, no rush

## Reporting Commands

### Individual Status
```
@pride my missions          # Show all my assigned missions
@pride my progress         # Detailed progress report  
@pride my stats           # Personal performance metrics
```

### Team Overview  
```
@pride team status        # All active missions by sin
@pride team capacity      # Workload distribution
@pride team backlog       # Pending mission queue
@pride team performance   # Completion rates & quality
```

## Integration Hooks

### GitHub Integration
- Mission completion auto-creates PR
- Commit messages link to mission ID  
- Branch naming follows sin-[name]/[mission-id]

### Discord Integration  
- Progress updates post to individual channels
- Major milestones announce in <#1469806889981186168>
- Urgent blockers mention @pride immediately

### Heartbeat Integration
- Mission checks every 30min via HEARTBEAT.md
- Auto-escalation for stalled missions
- Progress reminders for approaching deadlines

---
*Command System by Pride (Team Coordinator)*