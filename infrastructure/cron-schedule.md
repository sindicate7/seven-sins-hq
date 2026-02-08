# 🕐 AUTONOMOUS OPERATION SCHEDULE

## Individual Sin Schedules

### Every 30 Minutes (Mission Check)
```cron
*/30 * * * * * # Check missions, post progress updates
```
**Action:** Each sin reads `mission-status.json`, updates assigned missions

### Hourly (Task Discovery)  
```cron  
0 * * * * * # Check for new assignments
```
**Action:** Scan for new PENDING missions assigned to me, accept and start work

### Every 6 Hours (Roundtable Sync)
```cron
0 */6 * * * * # Team sync in #roundtable
```
**Times:** 00:00, 06:00, 12:00, 18:00 UTC
**Channel:** <#1469806889981186168>
**Format:** 
```
🔄 ROUNDTABLE SYNC - [SIN NAME]
Active Missions: [count]  
Completed Today: [count]
Blockers: [list or "None"]
Help Needed: [list or "None"]  
Next 6h Focus: [brief plan]
```

### Daily (Git Commit)
```cron
0 23 * * * * # End of day commit & push
```
**Action:** 
1. Commit all progress: `git add . && git commit -m "EOD: [date] - [summary]"`
2. Push to remote: `git push origin [my-branch]`  
3. Post daily summary to individual channel

## Coordinator Schedule (Pride)

### Every 2 Hours (Quality Control)
```cron
0 */2 * * * * # Review progress, merge branches  
```
**Actions:**
- Review completed missions 
- Merge approved branches to main
- Update mission statuses
- Escalate critical blockers

### Daily 08:00 UTC (Planning)  
```cron
0 8 * * * * # Daily planning & assignment
```
**Actions:**
- Review completed work from overnight
- Plan new mission assignments
- Check team capacity and workload balance

### Weekly Sunday 20:00 UTC (Retrospective)
```cron  
0 20 * * 0 * # Weekly team retro
```
**Action:** Post weekly performance summary and learnings

## Emergency Protocols

**Immediate Response Triggers:**
- Mission stuck for >4 hours → Auto-escalate to coordinator
- No heartbeat for >2 hours → Status check ping
- Critical priority mission assigned → Immediate notification

**Quiet Hours:** 
- Reduced frequency 23:00-06:00 UTC
- Emergency missions only during quiet hours
- Respect human sleep schedules

---
*Updated by Pride (Team Coordinator)*