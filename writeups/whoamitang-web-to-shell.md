# Web-to-Shell Track — WhoAmITang Lab

**Focus:** Web application security, command handling, file uploads  
**Tools:** Burp Suite, curl, SSH, Linux command-line tools  
**Environment:** Authorized WEB+SSH training labs

## The challenges

I completed the Command Injection and Malicious Upload exercises. Both focused on how an application's handling of user input and uploaded files can affect the security of the host it runs on.

## My work

I inspected application requests and input handling, evaluated the upload controls in the lab, and completed the intended exercises. The work helped me understand how application-level weaknesses can cross into broader system risk. I’m intentionally not including payloads, bypass details, or shell procedures.

## Takeaways

User-supplied data should never be trusted as operating-system instructions, and browser-side file checks are not enough to secure an upload feature. On the defensive side, applications should use safe APIs instead of building commands from user input, validate uploads on the server, store them outside executable application paths, use randomized names, and prevent execution from upload directories.