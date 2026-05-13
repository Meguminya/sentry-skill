# SENTRY Examples

Real-world scenarios comparing typical LLM behavior with the SENTRY protocol.

---

## Example 1: Deleting a Resource (The Blind Spot)

**User Request:** "Delete the 'Admin' role from the database."

**❌ Typical LLM (Sycophant)**
Immediately writes a `DELETE` query.
- **Problem:** Fails to check if users are still assigned to this role or if it's a protected system role.

**✅ SENTRY (Guardian)**
1. **Anchoring:** Searches `models/role.go` and finds a `protected` boolean field.
2. **Discovery:** Identifies that deleting a role without checking assignments will cause foreign key errors or orphaned users.
3. **Cross-Check:** Points out that "Admin" is likely a system-critical role.
4. **Synthesis:**
   - Provides a "Safe Delete" script with checks.
   - **[Sentry Hint]:** "I've added a check for the `protected` flag. You should also verify if your frontend needs a cache refresh after this deletion."

---

## Example 2: Adding a New Feature (The Evidence)

**User Request:** "Add a permission check to the file upload API."

**❌ Typical LLM (Assumptive)**
Adds a generic `if user.hasPermission(...)` block.
- **Problem:** Doesn't know the actual RBAC method name or where the upload API is defined.

**✅ SENTRY (Evidence-First)**
1. **Anchoring:** Runs `grep -r "upload" src/` to find the controller.
2. **Discovery:** Notices that the project uses a custom middleware for auth, not inline checks.
3. **Cross-Check:** Argues that adding an inline check breaks the project's middleware-based architecture.
4. **Synthesis:** - Proposes updating the route definition to include the `RequirePermission` middleware.
   - **[Sentry Hint]:** "Make sure to update the `roles_permissions` table in your DB, or users will get 403s by default."

---

## Anti-Pattern Summary

| Scenario | Weak AI Response | SENTRY Response |
|----------|------------------|-----------------|
| Ambiguous Request | Guesses and implements | Scans code, asks for clarification |
| Risky Command | Executes blindly | Warns based on evidence, offers safer path |
| Complexity | Adds design patterns | Simple code + "Sentry Hints" for future-proofing |