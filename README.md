Vibecoded Python script to get the full Windows version, including UBR, which reveals the latest patch installed on the system by making RPC calls to the Remote Registry service over SMB.
The core functionality was taken from NetExec's enum_cve module but was widened with more convenient output and the ability to dump results into a JSON file. Especially useful during Active Directory and internal assessments.

Note that in order to access `HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion` registry - any authenticated user must be used.
