# Mr. Robot CTF — TryHackMe

**Focus:** Boot2Root, web security, Linux privilege boundaries  
**Tools:** Nmap, Gobuster, Burp Suite, WPScan, Linux command-line tools  
**Environment:** Authorized TryHackMe training machine

## The challenge

This room was an end-to-end Linux exercise. I worked from initial service and web-content discovery through application and host-security checks, with the goal of understanding how weaknesses at different layers can combine.

## My work

I mapped the services and web content exposed by the lab, examined its WordPress application, and assessed the risks created by weak account protection and overly broad administrative capabilities. I also reviewed local permissions and configuration as part of the host assessment. I’m leaving out flags, sensitive output, and procedural exploitation details.

## Takeaways

The main lesson for me was to look at the application and the underlying host together. Weak credentials or unnecessary administrative features can turn an application problem into a wider system risk. On the defensive side, strong authentication, rate limiting, and MFA help protect CMS accounts; disabling in-dashboard code editing and reviewing privileged permissions reduce the impact of a compromise.