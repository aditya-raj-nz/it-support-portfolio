
# Incident 01: Troubleshooting a Slow Windows Computer

**Category:** Windows Desktop Support  
**Difficulty:** Beginner (L1)  
**Exercise Type:** Simulated Troubleshooting Scenario  
**Operating System:** Windows 10 / Windows 11  
**Status:** Investigation Methodology Documented

---

## 1. Problem Description

An employee reports that their computer has become unusually slow.

Applications take longer than expected to open, the system occasionally freezes, and overall performance has decreased.

As an L1 IT Support Technician, my responsibility is to investigate the issue, identify possible causes, and determine an appropriate resolution.

## 2. Symptoms

- Slow application startup.
- Intermittent system freezing.
- Delayed response when opening programs.
- Reduced overall system performance.

## 3. Possible Causes

The issue could be caused by:

1. High CPU utilisation.
2. Insufficient available RAM.
3. High disk utilisation.
4. Too many startup applications.
5. Background processes consuming system resources.
6. Insufficient disk space.
7. Outdated or faulty device drivers.
8. Pending Windows updates.
9. Malware or unwanted software.

These are potential causes, not confirmed findings.

## 4. Investigation

### Step 1: Gather Information

Ask the user:

- When did the problem start?
- Does the entire computer feel slow?
- Does the issue occur when opening a particular application?
- Were any applications recently installed?
- Does restarting temporarily improve performance?

### Step 2: Check Task Manager

Open Task Manager using:

Ctrl + Shift + Esc

Investigate:

- CPU utilisation.
- Memory utilisation.
- Disk utilisation.
- Background processes.
- Startup applications.

### Step 3: Check Resource Monitor

Open Run and enter:

resmon

Investigate CPU, memory, disk and network activity to identify processes consuming excessive resources.

### Step 4: Review Windows Event Logs

Open:

eventvwr.msc

Check relevant Application and System logs for errors or warnings around the time the problem occurred.

### Step 5: Check Available Storage

Open File Explorer and check the available space on the system drive.

### Step 6: Investigate Startup Applications

Review unnecessary startup applications through Task Manager.

Do not disable unknown or business-critical applications without checking their purpose.

## 5. Root Cause

Not yet established.

This is a simulated scenario. The actual root cause would need to be confirmed through investigation and supporting evidence.

## 6. Resolution

The corrective action would depend on the confirmed cause.

Possible actions include:

- Closing unnecessary resource-intensive applications.
- Disabling unnecessary startup applications.
- Freeing up disk space.
- Updating faulty drivers.
- Installing approved Windows updates.
- Investigating suspicious processes.
- Escalating suspected hardware failures or security incidents.

Any changes should follow organisational procedures and approval requirements.

## 7. Verification

After implementing the appropriate solution:

1. Recheck CPU, memory and disk utilisation.
2. Open the previously affected applications.
3. Check whether system freezing continues.
4. Confirm performance with the user.
5. Monitor for recurring symptoms.

## 8. Prevention

- Regularly install approved Windows updates.
- Monitor available storage.
- Review startup applications.
- Maintain endpoint protection.
- Investigate recurring performance issues.
- Follow organisational maintenance procedures.

## 9. Technologies and Tools Used

| Tool | Purpose |
|---|---|
| Task Manager | Monitor system resources |
| Resource Monitor | Investigate resource usage |
| Event Viewer | Review Windows system logs |
| File Explorer | Check storage capacity |
| Windows Update | Manage system updates |

## 10. Key Learnings

This scenario demonstrates the importance of structured troubleshooting rather than immediately restarting or modifying a computer.

An effective L1 technician should gather information, investigate possible causes, identify the root cause using evidence, implement an appropriate resolution, verify the result and document the incident.

---

**Portfolio Author:** IT Support Learning Project  
**Focus:** Windows Desktop Troubleshooting  
**Exercise:** Day 1 — 19 December 2026
