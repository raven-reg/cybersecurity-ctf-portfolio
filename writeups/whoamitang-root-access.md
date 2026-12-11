# Root Access — WhoAmITang Lab

**Focus:** Linux permissions, SUID binaries, privilege boundaries  
**Tools:** Linux command-line tools  
**Environment:** Authorized WEB+SSH training labs

## The challenge

The Root Access exercise covered an incorrectly configured SUID executable. The SUID permission causes a program to run with the effective user ID of its owner, so assigning it to a privileged owner can create a serious security boundary failure.

## My work

I completed the intended lab exercise and examined why granting elevated privileges to a general-purpose utility is unsafe. I have left out exploitation commands, shell procedures, and sensitive lab output.

## Takeaways

SUID should be limited to executables that genuinely require it and have been reviewed for safe behavior. Administrators should inventory SUID files, verify each one's owner and purpose, remove unnecessary SUID permissions, and use narrowly scoped `sudo` rules where elevated access is required. A privileged executable should not expose features that can be repurposed to run arbitrary commands or access protected files.
