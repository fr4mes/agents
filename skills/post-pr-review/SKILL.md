---
name: post-pr-review
description: Post a Spanish GitHub PR review, requesting changes for remaining findings or approving a clean review, then move its Jira ticket to En desarrollo or QA Negocio.
disable-model-invocation: true
---

Post the completed review on a GitHub pull request. Remaining findings become Spanish comments **anchored** to lines in the diff; a review with no remaining findings becomes an approval.

## Process

### 1. Pin the PR

`gh pr view <arg> --json number,url,headRefOid,title,headRefName`. Without an argument this resolves the PR of the current branch; with one it takes a number, URL, or branch name. Stop and ask the user if nothing resolves.

Keep `title` and `headRefName` for step 7.

Keep `headRefOid`. Passing it as `commit_id` pins the review to the commit the anchors came from, so a push mid-review fails loudly instead of landing comments on moved lines.

### 2. Collect the findings

Reuse the completed review already in context from this session, including a review that found nothing. When no completed review is available, run `/code-review` against the PR's merge-base first, then continue here with its output.

Drop every finding about commit messages: their nomenclature, type, scope, subject, or body. This review covers the code the PR changes, so they stay out of the comments and out of the body.

Then list the open threads of any prior review of ours with the query under **Resolving what the author fixed**. Use the verdict verified against the pinned head to identify threads to resolve. Count a remaining finding as already posted if an open thread at that head covers it. Post a follow-up when it adds evidence or clarifies what still needs to change. If every remaining finding is already posted, report the existing review and continue to step 7 when applicable.

Choose the review event from the remaining findings:

- One or more findings: `REQUEST_CHANGES`. Done when each carries a file, a line, and the problem it names; continue to step 3.
- No findings: `APPROVE`. Skip steps 3 and 4, then continue to step 5. Fixed and Withdrawn prior findings and Explained findings do not count as remaining findings; Partial and Open findings do.

### 3. Build the anchor set

Run `scripts/anchors.sh <arg>`. It prints every `path`, `line`, `side` triple the API accepts, one per line. Anything outside that set comes back as a 422.

Place each finding on one of those triples. A finding pointing at a line the set omits moves to the nearest listed line in the same file, and its comment says which line it means. A finding about a file with no listed line goes to the body.

Done when every finding holds an anchor from the script's output or has moved to the body. Account for all of them.

### 4. Write the comments

Spanish prose. Identifiers, paths, commands, and code stay verbatim in whatever language the codebase uses.

Here and in the body, computer science terms stay in English, the way the developers reading the review say them out loud: `merge`, `commit`, `push`, `branch`, `build`, `deploy`, `type`, `mock`, `flag`, `hook`, `linter`, `snapshot`. Where the sentence needs a verb, conjugate the English one: `mergear`, `commitear`, `pushear`, `deployar`, `testear`. Never reach for the dictionary translation, which reads as a machine wrote it: not `mezclar` for merge, not `empujar` for push, not `rama` for branch, not `bandera` for flag, not `instantánea` for snapshot.

The dialect is Colombian, never Argentine. Address the author as `usted` and conjugate for it: `revise el orden`, `mueva el guard`, `elimine el cast`, `si prefiere`. Impersonal phrasing beats direct address wherever it fits: `conviene mover el guard arriba`, `falta cubrir el caso vacío`. Voseo is out, so no `revisá`, `mové`, `tenés`, `podés`, `fijate`, `mirá`. `Tú` is out with it, so no `puedes`, no `tienes`, no `revisa`. So is Peninsular `vosotros`, `os` and `¿vale?`.

Argentine vocabulary and intensifiers go with the voseo: not `re lento` but `muy lento`, not `capaz que falla` but `puede fallar`, not `está bárbaro` but `está bien`, not `un quilombo` but `un desorden`. Colombian slang stays out too, so no `parce`, no `chévere`, no `de una`. The register is the plain professional Spanish of a Bogotá code review.

Before drafting, trace the rule from the anchor through the affected entry points and stored states. Check the failure, retry, or concurrent path when it changes the outcome. Identify any existing behavior the fix must preserve, such as how a shared caller handles an error or how two links to the same record take precedence.

Use up to two sentences. Give the shortest reproduction and its consequence, then state what the reviewer must be able to observe after the fix. Name every affected entry point or state needed to tell a partial fix from a complete one. For a partial finding, acknowledge the case that now works and describe the case that still fails.

Leave implementation choices to the author. Use a `suggestion` fenced block when a literal replacement fixes the full finding and preserves the behavior you checked.

> En Editar y Nuevo, un fallo al reevaluar la OPS deja guardado el hallazgo como cerrado, un caso que Aprobar ya revierte. En los tres flujos, ese fallo debe revertir los cambios de estado o dejar un reintento persistido que pueda completarlos.

> La navegación ya deriva del catálogo de pasos, y los schemas aún enumeran los números y las claves por separado. Para agregar un paso, debe bastar con cambiar el catálogo y comprobar que el parámetro de URL y los datos del borrador aceptan ese paso.

Give the reason itself, never the file it came from. `AGENTS.md`, `CLAUDE.md`, and any other instruction file are tooling the author did not write and may not read, so a comment that cites one leaves the finding unexplained. Carry over the reasoning that file gives for the rule. Where it states the rule and no reasoning, name what the code at hand loses by breaking it.

So not this:

> `AGENTS.md` prohíbe el type casting.

but this:

> El cast silencia al compilador, así que el `null` que llega en runtime rompe aquí sin que nada avise antes.

Run `/unslop` over every comment and over the body. Its structural rules carry straight into Spanish: plain words, active voice, no em dashes, sentence case. Its vocabulary list is English, so apply the Spanish equivalents of the same tells (`garantizar`, `crucial`, `robusto`, `en el contexto de`, `cabe destacar que`).

Done when each comment identifies the failing case, the expected result, and any verified neighboring case the fix could break. Read the comment as if you were making the smallest edit that follows it. If that edit could leave a verified case broken, name that case.

### 5. Write the body only when it earns the space

Submit a body when it carries what no single comment can: a pattern spanning several files, what has to land before the PR is mergeable, or which findings from an earlier review the author fixed. Otherwise submit the review with its comments alone, which step 6 supports.

For an approval with no other useful body, use `Sin hallazgos pendientes.`. Apply the Spanish language rules from step 4 and `/unslop` to the body in either branch.

Two things never go in the body:

- Anything a comment already says. Naming the inline findings again, counting them, or announcing that they are commented inline tells the author nothing the comments do not.
- Formatters, linters, type checks, and tests passing. CI reports that.

That cuts a body like this one:

> Los diez hallazgos anteriores están resueltos, y `oxfmt`, `lint` y `tsc` pasan. Quedan tres bloqueantes y un hueco de cobertura. Los bloqueantes son el tipo `WorkPermitAtsStepSnapshot` sin los campos por los que ahora se empareja, la validación nueva que impide re-guardar permisos antiguos, y la aserción del gate de flags que pasa sin comprobar nada. Los tres van comentados en línea.

down to this:

> Los diez hallazgos anteriores están resueltos.

### 6. Post, then show

Make the calls below without asking. The user invoked this skill to post the review, so a confirmation step only stalls it.

Use **The two calls** for `REQUEST_CHANGES`, or **Submitting an approval** for `APPROVE`. Resolve qualifying fixed threads only after the chosen review has been submitted successfully.

Once the review is submitted, print its event and URL, every comment as `path:line side` followed by its text, then the body if there is one, then the threads that resolved as fixed, each as `path:line` with the finding it carried.

### 7. Move the Jira ticket

A submitted `REQUEST_CHANGES` review sends the PR's ticket back to `En desarrollo`; a submitted `APPROVE` review sends it to `QA Negocio`. Skip this step only when the user said not to move the ticket. When they named another status or column, that name is the target instead. Run it only after the submit in step 6 succeeded, so a failed review never moves a ticket.

1. **Find the key.** Match `[A-Za-z][A-Za-z0-9]+-[0-9]+` against the PR `title` and `headRefName`, and uppercase each match, since branch names are often lowercase. Both carry the key by convention. When they yield no key, or different keys, leave the ticket where it is and tell the user why.
2. **Find the transition.** Resolve the `cloudId` for `plibots.atlassian.net` with `getAccessibleAtlassianResources`, then call `listJiraIssueTransitions` on the key. Pick the transition whose target status name equals the target, ignoring case and accents. When the ticket already sits in the target, there is nothing to do. When no transition leads there, list the ones available and stop; never substitute a nearby status.
3. **Transition** with `transitionJiraIssue`. Pass only the transition id: no comment, no field changes. When Jira rejects it for a required field, report the field and stop; never fill it in.

Done when the ticket is in the target status, or the user knows why it is not. Print the key with its status before and after.

## The two calls

`gh api` carries the inline comments, since `gh pr review` has no line anchoring.

Create the review with `event` omitted, which leaves it `PENDING` and takes no body:

```sh
gh api --method POST repos/{owner}/{repo}/pulls/<number>/reviews --input review.json --jq .id
```

```json
{
  "commit_id": "<headRefOid>",
  "comments": [
    { "path": "src/a.ts", "line": 42, "side": "RIGHT", "body": "..." },
    { "path": "src/b.ts", "start_line": 10, "line": 14, "side": "RIGHT", "body": "..." }
  ]
}
```

A multi-line comment uses `start_line` with `line` on one `side`, and both ends need to be in the anchor set.

Then submit it, adding `-f body=...` only when step 5 called for one:

```sh
gh api --method POST repos/{owner}/{repo}/pulls/<number>/reviews/<id>/events -f event=REQUEST_CHANGES
```

Reviews with remaining findings submit as `REQUEST_CHANGES`, whatever their severity.

Two calls rather than one because `body` is required when `REQUEST_CHANGES` rides along with the create call, and optional on submit. The split is what buys a review with no body.

## Submitting an approval

When no findings remain, submit an approval directly with the pinned `commit_id` and the body from step 5:

```sh
gh api --method POST repos/{owner}/{repo}/pulls/<number>/reviews --input approval.json
```

```json
{
  "commit_id": "<headRefOid>",
  "event": "APPROVE",
  "body": "Sin hallazgos pendientes."
}
```

## Resolving what the author fixed

Review threads have no REST endpoint, so listing and resolving them both go through GraphQL. `<owner>` and `<repo>` are the base repo, from `gh repo view --json owner,name`.

```sh
gh api graphql -f query='
  query($owner: String!, $repo: String!, $number: Int!) {
    repository(owner: $owner, name: $repo) {
      pullRequest(number: $number) {
        reviewThreads(first: 100) {
          nodes {
            id
            isResolved
            isOutdated
            comments(first: 1) { nodes { path line originalLine body author { login } } }
          }
        }
      }
    }
  }' -F owner=<owner> -F repo=<repo> -F number=<number>
```

A thread qualifies when it is ours, unresolved, and the review verifies its finding as Fixed or Withdrawn at the pinned head. Ours means the login `gh api user --jq .login` prints. Read the current code even when the thread is outdated or the latest review omitted it. Partial and Open findings keep their threads open.

Resolve each qualifying thread once the review submission has succeeded, so a failed submit never leaves the PR with resolved threads and no submitted review:

```sh
gh api graphql -f query='
  mutation($id: ID!) {
    resolveReviewThread(input: { threadId: $id }) { thread { isResolved } }
  }' -F id=<threadId>
```

Resolving needs push access on the repo. A `Resource not accessible` error means the token lacks it, so leave the threads open and tell the user.

## When a call fails

A 422 reading `line must be part of the diff` means the anchor set went stale, almost always a fresh push. Rebuild it from step 3 against the new head and post again.

A create that succeeds while the submit fails leaves a `PENDING` review on the PR. GitHub allows one pending review per user per PR, so clear it before retrying:

```sh
gh api --method DELETE repos/{owner}/{repo}/pulls/<number>/reviews/<id>
```
