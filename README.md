# Suspicious Logon — NPT-WS01 Threat Hunt

A guided Microsoft Defender Advanced Hunting investigation of an overnight compromise scenario. The original walkthrough, screenshots, and reports remain in their original folder.

## Start here

- [Full investigation walkthrough](threat-hunt-portfolio1/README.md)
- [Investigation report](threat-hunt-portfolio1/docs/investigation-report.md)
- [Containment plan](threat-hunt-portfolio1/docs/containment-plan.md)
- [Evidence screenshots](threat-hunt-portfolio1/screenshots/)

## Investigation focus

The walkthrough follows authentication activity, WMI-associated process execution, a dropped executable, outbound connections, three persistence mechanisms, account creation, and possible movement to a second host. It uses KQL and Microsoft Defender endpoint telemetry to connect these stages.

## Evidence boundaries

This is a training exercise, not a production incident. The walkthrough names the initial account as `helpdesk`, while its IOC table says `helpdeska`; verify the original log before treating either spelling as authoritative. A WMI parent process supports a WMI execution hypothesis but does not by itself establish remote origin or a specific offensive tool. The response document is a plan, not proof that every containment step was executed.

[Portfolio profile](https://github.com/angcra05)
