# The guided build

The procedure for a coding agent that builds a Connector together with a person. The steps are the ones of [tutorial.md](tutorial.md), which a person can also follow alone; here the agent does the typing, and the person decides. Read this page before you start on a new Connector in a repo `init` wrote, and keep to it until the Artifact is built.

## How to work

- **Explain, then do.** Before each step, say in a sentence or two what you are about to do and why. After it, say what happened.
- **Propose, then ask.** Where the person's knowledge decides (which system, how it signs in, which calls to wrap, which Actions write), put your proposal on the table and ask. One question at a time. Don't guess an answer and carry on.
- **Check after every step.** Run the step's check (below) and show the person the result. If it fails, read the rule and the page it names, fix it, and run it again before going on. Don't stack steps on a failing one.
- **Say what you don't know.** If the system's API docs don't answer something, ask the person. Don't invent an endpoint, a field or a status code.
- **The person may know no AI tooling.** Say "Action", "manifest" and "test", not "prompt" or "tool call". An AI assistant reads Action descriptions: that is the reason to write them well, and the only AI idea the person needs.

## What is never yours

- **Signing.** Never run `atrium-connector sign`. Never read, make, move or ask for a key file, and never run `keygen`. Signing decides what runs on the company's Instances, so it is a person's act. When the Artifact is built, stop, say it is ready, and give the person the command to run themselves.
- **Adding it in the Studio** and anything on an atrium Instance or in the Console. Those are the person's and an admin's.
- **Credentials.** Nothing about the system comes from anywhere but `ctx` and the Integration. If the person offers a token, don't put it in a file, a test or a command; it belongs to the admin's Integration.

## The steps

Each step has what you do, what to ask, and the check that ends it.

### 1. Understand the goal

Read `AGENTS.md` and `concepts.md` in the SDK's docs. They are in `node_modules/@3hillsit/atrium-connector-sdk/docs/` once step 2 has run `bun install`; before that, read them from the package (`npm pack @3hillsit/atrium-connector-sdk` and unpack it) or from `docs/` in the SDK's [GitHub repo](https://github.com/3HillsIT/atrium-connector-sdk). Don't run `atrium-connector docs`: it opens a browser. Ask the person:

- Which system is this for, and where are its API docs?
- What should an AI assistant be able to do with it? List it as plain sentences ("find a task by title", "create a task").
- How does the system's API take a credential: one token or API key in one header, a secret in one header plus other settings in headers, or Microsoft Entra ID? If none of these, stop: atrium can't sign in to it yet, and the person should know.
- Does the system have credentials of different reach, such as a read key and a write key? If the Connector has write Actions, it needs the one that may write. Note which; step 8 hands it to the person.

Tell the person early what happens after the build, so atrium isn't a black box to them (step 8 has the detail): they sign the Connector with their own key; an owner of their company's atrium account puts that key's public half on the account; an admin of their atrium Instance Adds the signed file and enters the system's credential on an Integration. The person may have no access to atrium at all; then those are other people's steps, and the person only needs to know whom to send what.

Check: you can restate the goal in a few lines and the person agrees.

### 2. Start from a green repo

If the repo isn't there yet, `init` writes it: `bunx -p @3hillsit/atrium-connector-sdk atrium-connector init <dir> --id <id> --display-name <name> --sign-in <kind>`. You aren't at a terminal, so pass all three flags; without them `init` refuses. Take the id and display name from the person: the id starts every Tool's name and never changes, so propose one and have it confirmed. Then `bun install`, `bun test` and `bunx atrium-connector check`.

`init` doesn't make a git repository. If `<dir>` isn't inside one, run `git init` there and commit what `init` wrote; step 7 commits the build record.

A Connector may also live in a subfolder of an existing repository, next to the system it wraps, so the two change in one pull request. Ask the person which they want. In a subfolder:

- the repository's `.gitignore` must ignore `*.atrium-key.json` (the one `init` writes covers only its own folder);
- CI runs `bun test`, `bun run typecheck` and `bunx atrium-connector check` from that folder;
- the `.claude/skills/build-connector` skill `init` writes is found only by a session started in that folder.

Check: all three pass, before you change a line.

### 3. The manifest's connection

Replace the example values in `manifest.json`'s `connection` block with the system's (`apiBasePath`, a `healthCheckPath` that fails with a wrong credential, the header it reads, the settings an admin enters), and delete the `_comment`. Show the person the block and what an admin will be asked to enter. Details: `manifest.md`.

If the system has credentials of different reach (step 1), the health check usually can't tell them apart: an Integration with the read key tests green, and every write is then refused by the system. Say in the credential field's `description` which credential the Integration needs.

Check: `bunx atrium-connector check` passes.

### 4. Decide the Actions, and which write

Propose the list of Actions from step 1, each with its `id` (snake_case), a description written for the AI assistant that reads it, its inputs, and the HTTP method it sends. Ask which of them change anything in the system. **Decide the write list with the person, by name.** An Action that creates, changes, deletes, sends or triggers anything is a write and gets `"write": true`; a read sent as POST says `"write": false`; when unsure, it is a write. Only that flag puts a Tool behind approval.

Check: the person agrees to the list and to which Actions write. Start with the reads.

### 5. One Action at a time

For each Action, in this order, and check after each:

1. Write `src/actions/<name>.ts` (`actions.md`): all HTTP through `ctx.request`, the status checked, an `Error` that says what failed.
2. Export it from `src/index.ts`.
3. Add its entry to `manifest.json`: the same `name`, description and input properties as the code, `httpMethods` (the parity test wants exactly the code's list), and the write flag. Add a write Action's name to `WRITE_ACTIONS` in `test/parity.test.ts`. To write the manifest's `inputSchema`, generate it from the zod schema once rather than by hand: `z.toJSONSchema(schema, { io: 'input' })`. Then read it through: `.positive()` comes out as `exclusiveMinimum: 0` plus a `maximum` of `Number.MAX_SAFE_INTEGER`, which the person won't want to read; `.int()` gives `"type": "integer"`. `check` and the parity test compare property names, the required list and types, not bounds or `additionalProperties` (`testing.md`), so keep those equal yourself.
4. Write its test (`testing.md`): the request sent, the shape returned, a non-2xx answer as an error.

Check: `bun test` and `bunx atrium-connector check` pass. Replace the two example Actions as you go, with their tests, their manifest entries and their names in `WRITE_ACTIONS`; the finished Connector holds none of them. When they are gone, delete the last line of `AGENTS.md`, which still calls them examples to replace.

### 6. Typecheck and read it through

Run `bun run typecheck`. Then go through `rules.md` with the person's Actions in front of you, and say which of its rules each Action keeps: nothing at module top level that needs the network or the environment, no `fetch`, no credentials, no files.

Check: `bun test`, `bun run typecheck` and `bunx atrium-connector check` pass.

### 7. Build a try version

Run `bunx atrium-connector build --try`. It writes the unsigned Artifact to `dist/` and records it in `atrium-builds.json`; commit the record. Explain that a try version is for testing on an Instance meant for it, and that the release is the plain `build`.

Check: the command prints `✓ Built <id> <version>-try.N, unsigned: dist/…`.

### 8. Hand over

Stop here and say what is done and what is the person's. Give each step to the person in plain words, with whoever does it; the person may have no access to atrium, and should know what each of the others will see.

- **The Artifact is built and unsigned:** `dist/<id>-<version>-try.N.atrium.tar.gz`.
- **A key, once.** Signing needs a Customer Key on the company's atrium account. If the person has none, there are two ways:
  - they run `bunx atrium-connector keygen --name "<their name>" --out <file>`, so the private half never leaves their machine, and send an **owner** of the account the public key **and its key id** that `keygen` printed. The owner pastes them under **Register**, not Create (Create makes a different key), and checks that the Console shows the same key id. The name is what "Signed by" shows: name the key for who signs with it;
  - or an owner creates the key in the Console and hands the person the key file it downloads once.
  Either way, the Console then signs a new Customer Key List, which reaches every Managed-Hosted Cell of the account by itself (on atrium 5.0.0 or later); an On-Premise operator downloads it and installs it with `atrium key-list install <file>` or on the Studio's License page. The Studio's License page shows the key by name once the list is there.
- **Signing is theirs.** They run `bunx atrium-connector sign --key <key file> dist/<file>` themselves. Give them the exact command with the real file name, and don't run it. `build-and-sign.md` has the detail.
- **Try it on a test Instance first.** An admin of an Instance meant for testing, licensed to the same account, uploads the signed try version in the Studio's Connector Store and Adds it, sets up the Integration with the system's credential (the one step 1 named, not the person's atrium sign-in), and runs one read and one write. A fix is a new `build --try`, never the same version again.
- **Then the release.** A plain `bunx atrium-connector build` makes the release version from the same code; the person signs it, and the admin of the real Instance Adds only that one. On a Managed-Hosted Cell that is always the customer's own admin.
- **Who approves the writes.** Each call of a write Action's Tool waits for approval in atrium. The admin decides who may approve them: someone who can vouch that a change in the system is wanted.

## When a command refuses

Every refusal names its rule and a page of the docs. Read that page before you change anything, and fix what the message says. `troubleshooting.md` lists them all. If the same refusal comes back after a fix, say so to the person and ask rather than trying something else.
