# IP-Safe Checklist (tick on every PR)
- [] No ML scoring\ranking\clustering\merging
- [] No learning from user logs to reorder results. 
- [] All cross-feature actions are explicit; no hidden pipelines. 
- [] Every write has a Confirm gate. 
- [] Spell handling is deterministic and user-approved. 
- [] RLS enabled and enforced. 
- [] Coach overlay is read-only; never writes. 
- [] Analytics have no PII. 
