# JAMAL / JMS Development Workflow

**Purpose:** This is the permanent development procedure for anyone (including an AI assistant) making changes to the JAMAL / JMS system. Follow it for every new demand, bug fix, feature, refactor, and maintenance task.

## 1. Understand the demand before changing code

1. Read the user's complete request carefully. Identify the expected behaviour, affected users, relevant screens/modules, and any stated restrictions.
2. If the user provides a demand document, especially one named **`system new demand`**, read it before implementation.
3. Search the repository for the demand/workflow document if its location is not stated. Do not immediately ask the user to locate a file before checking the repository.
4. If the referenced instructions cannot be found in the repository, state that clearly. Do not pretend to have read them. Ask for the document only if it is essential and cannot be recovered from the available project files.
5. For discussion-only requests, discuss the issue and do not write code until the user asks for implementation.
6. Do not expand the task into unrelated improvements. Confirm the intended scope when the request is genuinely ambiguous.

## 2. Inspect the existing project first

Before editing:

1. Confirm the repository, current branch, and latest commit.
2. Inspect the repository structure and identify the actual files responsible for the requested behaviour.
3. Read the relevant HTML, CSS, JavaScript, configuration, rules, and related module files. Follow imports, scripts, shared components, and dependencies to understand the full execution path.
4. Search for existing implementations of the same feature. Reuse and improve the correct implementation instead of creating a duplicate.
5. Check how the affected module communicates with shared navigation, settings, authentication, storage, database services, and other modules.
6. Review related recent changes where useful. Do not assume old code or an earlier inspection is still current.

**Never edit a file based only on its filename or a short search excerpt. Read enough surrounding code to understand its role.**

## 3. Plan the change

Before implementation, establish:

- The problem or requirement being addressed.
- The root cause, where the task is a bug fix.
- The files that need to change and why.
- The expected behaviour after the change.
- Dependencies, compatibility concerns, and possible side effects.
- How the change will be verified.

Prefer the smallest complete change that solves the demand. Avoid unnecessary rewrites and unrelated formatting changes.

## 4. Preserve existing work

1. Preserve unfinished, working, and unrelated code.
2. Do not delete files, features, functions, data, or configuration unless the demand requires it and the impact is understood.
3. Do not overwrite newer work with an older copy.
4. Do not create parallel versions of an existing feature, duplicate event listeners, repeated initializers, conflicting styles, or competing loading systems.
5. Follow the existing project structure and naming conventions unless there is a clear reason to improve them.
6. Keep changes focused and compatible with existing modules.
7. Never expose credentials, API keys, private user data, or secrets in source code, logs, commits, or documentation.

## 5. Implement consistently

1. Make the change in the correct existing location.
2. Keep shared behaviour in the appropriate shared component or service rather than copying it into every module.
3. Respect module loading order and dependencies. A failure in an optional component should not unnecessarily prevent unrelated or essential parts of the application from loading.
4. Handle loading, empty, success, and error states where applicable.
5. Give users accurate error messages. Do not label an application, module, permission, or configuration error as an internet problem unless the connection is actually the cause.
6. Keep the interface responsive and usable on supported screen sizes.
7. Keep code readable and maintainable. Remove obsolete duplicate logic only after confirming it is no longer used.

## 6. Verify the change

After implementation:

1. Review the complete diff and ensure every changed line is relevant to the demand.
2. Check JavaScript syntax and other applicable static checks.
3. Run the project's available tests, build, lint, or validation commands when possible.
4. Test the affected user flow, including navigation between modules, refresh/reload, and relevant empty or error states.
5. Check that related existing features still work.
6. Check browser console and network errors when browser testing is available.
7. For database, security-rule, authentication, or deletion changes, verify permissions and safeguards carefully. Never perform destructive production actions as a test.
8. Do not claim a test, build, browser check, or deployment succeeded unless it was actually performed.

If live testing is not available, report exactly what was checked and what still needs a real browser or environment test.

## 7. Git and GitHub procedure

1. Confirm the target repository and branch before writing.
2. Fetch the latest relevant file contents and preserve their current versions.
3. Review the diff before committing.
4. Use a clear commit message that describes the change.
5. Commit only files related to the approved demand.
6. Push or commit directly to GitHub when the user has requested that delivery method. Otherwise, do not assume permission to publish changes.
7. Do not force-push, rewrite shared history, or overwrite other people's commits as a shortcut.
8. After committing, verify that the commit exists on the intended repository and branch.
9. Report the commit ID, changed files, and any checks that were or were not completed.

## 8. Deployment procedure

1. A GitHub commit is not proof that the live application has been deployed.
2. Deploy only when the user requests deployment or the agreed project workflow explicitly authorizes it.
3. Check the deployment configuration and target environment before deployment.
4. Never deploy unverified or unrelated changes.
5. After deployment, verify the deployed version and test the affected flow where possible.
6. Clearly distinguish between **committed**, **pushed**, and **deployed**.

## 9. Completion report

For each completed demand, provide a concise report containing:

- **Demand:** What was requested.
- **Cause / approach:** What was found and how it was addressed.
- **Files changed:** Exact paths.
- **Verification:** Checks actually performed and their results.
- **GitHub:** Branch and commit ID, if committed.
- **Deployment:** Whether it was deployed, if applicable.
- **Remaining work:** Any limitations or tests still required.

Do not say a task is fully verified if only the code was inspected.

## 10. Permanent rules

- Read the demand and relevant project instructions before implementation.
- Inspect the current repository before editing.
- Discuss first when the user is still discussing; implement only after authorization.
- Preserve unfinished and unrelated work.
- Fix the root cause rather than hiding symptoms.
- Reuse existing code and avoid duplicate implementations.
- Make the smallest safe, complete change.
- Verify honestly and report limitations.
- Never invent files, test results, commits, or deployment status.
- Keep this workflow as the standard procedure for future JAMAL / JMS development.

---

**This document governs the development process.** It does not replace the user's latest request, project-specific technical documentation, security requirements, or any higher-priority instructions. If instructions conflict, stop and clarify rather than silently applying a risky interpretation.
