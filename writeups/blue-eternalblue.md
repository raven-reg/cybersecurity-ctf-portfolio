# Blue — TryHackMe

**Focus:** Windows security, SMB exposure, patch management  
**Tools:** Nmap, Metasploit Framework, Meterpreter, John the Ripper  
**Environment:** Authorized TryHackMe training machine

## The challenge

Blue is a Windows security lab centered on the risks of an outdated SMB service. I used the exercise to connect service exposure and patching decisions with the possible impact on a Windows system.

## My work

I assessed the services exposed by the machine, confirmed the issue intended by the room, and completed the authorized exercise. The lab also introduced post-compromise security concepts and showed why local credential material needs strong protection. I have not included exploit procedures, hashes, credentials, or flags.

## Takeaways

This room made the consequences of leaving legacy services unpatched very concrete. It also reinforced that credential data remains sensitive even inside a trusted network. Practical defenses include applying relevant security updates, disabling SMBv1 when it is not needed, limiting SMB access to trusted network segments, and monitoring for unusual access to credential stores.