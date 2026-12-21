# Incident 02: Troubleshooting Windows Blue Screen of Death (BSOD)

**Category:** Windows Desktop Support  
**Difficulty:** Intermediate (L1)  
**Exercise Type:** Simulated Troubleshooting Scenario  
**Operating System:** Windows 10 / Windows 11  
**Status:** Investigation Methodology Documented

---

## 1. Problem Description

An employee reports that their Windows computer repeatedly displays a Blue Screen of Death (BSOD) and restarts unexpectedly.

The issue interrupts their work and may result in unsaved data being lost.

As an L1 IT Support Technician, my responsibility is to investigate the crashes, identify possible causes, analyse available diagnostic information and determine an appropriate resolution.

## 2. Symptoms

- Unexpected blue screen errors.
- Automatic system restarts.
- Repeated system crashes.
- Stop Codes displayed on the blue screen.
- Crashes occurring during startup or normal computer usage.
- Possible instability following recent Windows or driver updates.

## 3. Possible Causes

The issue could be caused by:

1. Faulty or incompatible device drivers.
2. Corrupted Windows system files.
3. Problematic Windows updates.
4. Faulty RAM.
5. Storage device errors.
6. Conflicting third-party applications or services.
7. Overheating or other hardware failures.

These are potential causes, not confirmed findings.

## 4. Investigation

### Step 1: Gather Information

Ask the user:

- When did the BSOD first occur?
- Does it happen during startup or normal usage?
- Is a particular Stop Code displayed?
- Were any Windows updates or drivers recently installed?
- Were any new applications installed?
- Does the issue affect other computers or users?

### Step 2: Check the BSOD Stop Code

Record the Stop Code displayed on the blue screen.

Examples include:

- `MEMORY_MANAGEMENT`
- `CRITICAL_PROCESS_DIED`
- `IRQL_NOT_LESS_OR_EQUAL`

Use the Stop Code as an initial diagnostic clue rather than assuming it identifies the exact cause.

### Step 3: Review Windows Event Logs

Open Run and enter:

`eventvwr.msc`

Navigate to:

**Windows Logs → System**

Investigate critical events and errors around the time of the crash.

### Step 4: Check Reliability Monitor

Open Start and search for:

`View reliability history`

Review the timeline for Windows failures, application crashes and recently installed updates.

### Step 5: Investigate Minidump Files

Navigate to:

`C:\Windows\Minidump`

Check whether crash dump files are available.

These files can provide useful information about the crash and potentially identify problematic drivers.

### Step 6: Start Windows in Safe Mode

Start the computer in Safe Mode to investigate whether the issue is related to third-party drivers, services or startup applications.

If Windows works normally in Safe Mode but crashes during normal startup, investigate recently installed software, drivers and background services.

### Step 7: Perform a Clean Boot

Open Run and enter:

`msconfig`

Navigate to the Services tab and select **Hide all Microsoft services** before disabling non-essential third-party services.

Temporarily disable third-party startup applications and services in a controlled manner.

Restart the computer and check whether the BSOD continues.

Re-enable services and applications in groups to isolate the problematic component. Record the original configuration and restore normal startup settings after testing.

### Step 8: Check Drivers and Hardware

Open Device Manager and investigate devices with potential driver issues.

If evidence points to a recently updated driver, consider rolling it back to a previous stable version.

If hardware problems are suspected, perform appropriate memory and storage diagnostics using approved tools.

## 5. Root Cause

Not yet established.

This is a simulated scenario. The actual root cause would need to be confirmed through diagnostic evidence, such as Stop Codes, crash dump analysis, Windows logs or hardware test results.

## 6. Resolution

The corrective action would depend on the confirmed cause.

Possible actions include:

- Rolling back a faulty or incompatible driver.
- Installing an approved compatible driver.
- Removing or correcting problematic third-party software.
- Investigating and resolving Windows update issues.
- Running DISM and SFC if system-file corruption is suspected.
- Performing hardware diagnostics if memory or storage failure is suspected.
- Escalating advanced hardware or software issues to L2 support.

Any changes should follow organisational procedures and approval requirements.

## 7. Verification

After implementing the appropriate solution:

1. Restart Windows normally.
2. Confirm that the computer starts without another BSOD.
3. Review Event Viewer for recurring critical errors.
4. Check Reliability Monitor for further system failures.
5. Confirm that the affected applications work correctly.
6. Verify system stability with the user.
7. Monitor for recurring crashes.

## 8. Prevention

- Keep Windows and device drivers updated through approved processes.
- Avoid installing unapproved applications or drivers.
- Monitor recurring system errors.
- Perform regular hardware health checks.
- Maintain appropriate endpoint protection.
- Follow organisational backup and maintenance procedures.

## 9. Technologies and Tools Used

| **Tool** | **Purpose** |
|---|---|
| Event Viewer | Review Windows system errors |
| Reliability Monitor | Investigate system stability |
| Minidump Files | Analyse crash information |
| Device Manager | Investigate device drivers |
| Safe Mode | Isolate possible software-related issues |
| System Configuration | Perform Clean Boot troubleshooting |
| Windows Memory Diagnostic | Investigate RAM problems |
| DISM and SFC | Investigate Windows system-file corruption |

## 10. Key Learnings

This scenario demonstrates the importance of systematically investigating unexpected Windows crashes instead of immediately reinstalling Windows or replacing hardware.

An effective L1 technician should gather information, identify the Stop Code, review diagnostic logs, investigate drivers and services, perform appropriate hardware checks, implement a safe resolution, verify system stability and escalate issues when necessary.

---

**Portfolio Author:** IT Support Learning Project  
**Focus:** Windows Desktop Troubleshooting
