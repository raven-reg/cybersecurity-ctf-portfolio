# Parameter Tampering — WhoAmITang Lab

**Focus:** Web application access control and account registration  
**Environment:** Authorized WhoAmITang WEB+SSH training lab

## The challenge

I completed the employee-portal exercise, which demonstrated how trusting client-controlled account attributes can undermine registration and authorization controls. The lab connected this application-layer issue to broader host access, so I focused on the security boundary and its defensive implications rather than documenting an operational intrusion sequence.

## What I learned

- Browser-submitted data is controlled by the client, including values that a page does not visibly display.
- Binding arbitrary request fields directly to privileged account properties can enable mass assignment and broken access control.
- Authorization must be enforced server-side for every protected action; changing a client-side value must never grant privileges.

## Defensive remediation

- Set roles and other privileged attributes exclusively on the server using trusted policy.
- Allowlist registration fields and bind them explicitly; reject or ignore client-supplied authorization fields.
- Enforce role-based authorization using server-validated identity and role data on each request.
- Add tests confirming ordinary registration cannot create privileged accounts, including when unexpected fields are submitted.

The exercise was completed in an authorized training environment. Flags, credentials, and procedural exploitation details are omitted.