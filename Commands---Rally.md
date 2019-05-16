The following features are available for Rally:

## Lookups
Mention any of the following rally items by ID in any channel where Jarvis is present, and receive an automatic snapshot of the item.
- User Stories (USxxxxx)
- Defects (DExxxxx)
- Features (Fxxxxx)
- Initiatives (Ixxxxx)
- Test Cases (TCxxxxx)
- Test Sets (TSxxxxx)

Multi-lookups are supported. More than one matching rally ID will trigger multiple snapshots, each with a link to rally.

## Cross-posting
Any *public channel* mentions of a rally item will trigger a lookup, but will also cross-post a comment in the discussions section in rally, with a copy of the message and a link back to slack. 

Multiple rally mentions will trigger one cross-post per item.

## Auto-Tagging
Per request, rally tags can be automatically assigned to rally items mentioned in specific channels.

## References
- [Conversation Trigger](https://github.com/tiagosiebler/Jarvis/blob/master/skills/rally.js)
- [Lookup Processor & Response Builder](https://github.com/tiagosiebler/Jarvis/blob/master/submodules/ConversationFlows/RallyFlow.js)
