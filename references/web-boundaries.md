# Web and filesystem boundaries

Use only rows relevant to the change; derive exact permissions from the project.

| Surface | Required reasoning | Useful negative check |
| --- | --- | --- |
| Authentication | Reuse server-validated identity; reject absent, invalid, expired or disabled sessions before processing | Missing/expired credentials and disabled account |
| Authorization | Check the actor, action, resource and project/tenant; role names alone are insufficient | Another owner's resource, another tenant, unassigned project, role escalation |
| Request input | Validate types, lengths, allowed keys and encodings; reject ambiguous values | Malformed JSON, arrays where strings expected, oversized value, forbidden fields |
| Downloads | Authorize metadata lookup and content access; contain filesystem access within the configured storage root | Metadata with absolute/traversal key, symlink escape, missing file, sibling directory prefix |
| Uploads | Use server-generated storage keys, private storage, size limits and appropriate content validation | Path-bearing filename, oversized body, unsupported content, unauthorized overwrite |
| Database access | Parameterize values; scope reads and writes to authorized resources in the query/transaction when possible | Injection-shaped input, cross-tenant update, concurrent authorization/state changes |
| External requests | Restrict destination schemes/hosts and validate resolved addresses; consider redirects and DNS changes | Loopback/private target, redirect to blocked target, alternate IP notation |
| Browser/session | Match CSRF and cookie controls to authentication mechanism, proxy and deployment | Cross-origin state change, missing anti-CSRF value when required |
| Errors/logs | Avoid returning storage paths, secrets or private metadata | Failed request exposing tokens, stack traces or another tenant's existence |

For Node filesystem containment, a string prefix check is insufficient: `/data/files-other` starts with `/data/files`. Resolve the candidate path and use `path.relative` to reject absolute results and parent escapes. Resolve symlinks for both root and candidate. Consider race conditions between resolution and opening; static realpath checks alone do not prove safety against a local writer replacing paths. State the storage writer threat model and use stronger OS/storage isolation where required. Do not invent a symlink-race solution based solely on `O_NOFOLLOW` for the final component.

For Express, confirm middleware ordering, body-parser limits, error handling and installed version behavior. Do not assume a provided identity header is authenticated; production identity must come from an existing verified session/token flow. Test adapters may supply identity only inside an isolated fixture.

For authorization, unpredictable IDs reduce guessing but do not replace access checks. Decide 403 versus 404 using the project's disclosure policy. Check denial before resource metadata leaks. For updates, reject forbidden fields instead of spreading request bodies into records. Verify failures do not mutate state.

Ground detailed requirements in the installed framework's documentation and maintained standards:
- OWASP ASVS: https://asvs.owasp.org/
- OWASP authorization guidance: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- OWASP file uploads: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- Node filesystem API: https://nodejs.org/api/fs.html

Treat these as source pointers, not evidence that checks ran or a compliance certificate. Verify current details when relying on them.
