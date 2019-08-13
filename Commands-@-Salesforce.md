The following commands & shortcuts are available for salesforce automation:

# Case Lookup
### Trigger
Mention a case number with the following pattern, to trigger an automatic lookup in salesforce:
> Case 123456

Example in sentence:
> Hey guys, in case 123456 ........

The pattern will automatically match the combination of the word "case" with a 6-7 digit number. 
### Result

This pattern will cause three potential actions:
1. If not in a thread already, a thread is started - encouraging the use of threads in case discussions.
2. The `ServiceCloud Sync` feature is offered, where anyone can choose whether to sync the slack discussion with a salesforce case thread.
3. A case snapshot is provided, with a quick overview of the case itself, as well as a link directly to the case in Salesforce.

# Case SME
A quick shortcut to assign oneself as the SME for a case. This is typically used in an ongoing discussion thread, ideally already connected to a case with the `ServiceCloud Sync` feature.

### Trigger
`@jarvis sme`

### Result
If `ServiceCloud Sync` has been set to `yes`:
- Case number is taken from connected case.
- User that caused this trigger, is assigned as SME in the case (if none was set yet).
- A post is added in the case, showing that this user was set as SME because of a slack discussion, with link.

If `ServiceCloud Sync` has *not* been set to `yes`, and no case number is known:
- Jarvis will prompt the user for a case number.
- Once provided, the same workflow as above will trigger.

