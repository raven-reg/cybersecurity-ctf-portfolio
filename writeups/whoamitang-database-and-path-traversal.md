# Database Bypass and Path Traversal — WhoAmITang Lab

**Focus:** Authentication controls, database query safety, file access  
**Tools:** Burp Suite, curl, SSH  
**Environment:** Authorized WEB+SSH training labs

## The challenges

These exercises covered flaws in authentication logic and application file access. They showed how unsafe database queries or overly flexible file selection can expose information that should remain restricted.

## My work

I examined the application's behavior, completed the intended Database Bypass and Path Traversal exercises, and considered the security impact of weak access boundaries. I have left out payloads, sensitive file contents, and access procedures.

## Takeaways

Authentication decisions need to be enforced consistently, and user input should not directly determine which files an application reads. Parameterized queries and least-privilege database accounts help protect data. For file access, applications should map requests to approved identifiers rather than accept arbitrary paths, and ensure files stay within permitted directories.