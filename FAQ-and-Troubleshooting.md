# FAQ and Troubleshooting

## Using the app

### My data disappeared.
Data is saved per browser. It's missing if you switched browser or device, used a private window, cleared site data, or clicked **Reset** in the header. See [[Data and Privacy]].

### What does the "TalntFlow Agent is offline" banner at the top mean?
Claude isn't available: either no `ANTHROPIC_API_KEY` is set on the server, or the call failed. The agent and scorecard summaries use the local engines instead. Everything else works normally.

### The agent ignored my instructions.
Check **Engine** in the Tool calls panel. If it says *local triage rules*, Claude isn't connected, and the fixed rules run whatever you typed. See [[TalntFlow Agent]].

### I can't add a candidate.
- No job is Active. Publish or reopen one on [[Jobs]].
- That email has already applied to the same job.
- The screening score is outside 0–100.

### I can't move a candidate.
They've been rejected. Open the candidate and click **Reactivate**.

### The candidate never received the email.
Emails are logged on the candidate's **Emails** tab, not delivered. There's no email provider in v1.0.

### Why didn't the agent propose rejecting anyone?
By design. It flags concerns in a note, and a person decides.

### Do team roles restrict access?
Not yet. There's no sign-in in v1.0, so roles are descriptive. See [[Team and Integrations]].

## Development

### `npm install` fails with "Cannot read properties of null (reading 'edgesOut')".
Make sure the repo's `.npmrc` (`legacy-peer-deps=true`) is present, then run `npm ci` to install exactly from `package-lock.json`.

### `EBADENGINE` warnings or build errors on Node 20.
TanStack Start needs Node.js 22.12 or newer. Upgrade Node.

### ESLint reports thousands of `Delete ␍` errors on Windows.
Your checkout has CRLF line endings. Clones made after v1.0 get LF automatically through `.gitattributes`. For an older clone, commit your work, then run `npx prettier --write .` to normalise the files.

### `routeTree.gen.ts` changed after I added a page.
That's expected. The router plugin regenerates it on `npm run dev` or `npm run build`. Commit the regenerated file along with the new route, and never edit it by hand.

### The agent works locally but not on Vercel.
Set `ANTHROPIC_API_KEY` for the **Production** environment in Vercel and redeploy. Environment variable changes only apply to new deployments. See [[Deployment and Configuration]].

Still stuck? [Open an issue](https://github.com/JawadulHadi/talnt-flow-ai/issues/new/choose). Report security problems privately, as described in [SECURITY.md](https://github.com/JawadulHadi/talnt-flow-ai/blob/main/SECURITY.md).
