# c15t skill

Install the [c15t skill](https://skills.sh/c15t/skills/c15t) to choose a consent SDK, set up c15t or maintain an existing banner.

```sh
npx skills add c15t/skills --skill c15t
```

## Choose the SDK

Check [the skill](c15t/SKILL.md) and [c15t.com/SKILL.md](https://c15t.com/SKILL.md) against the same requests.

| Request | Expected setup |
| --- | --- |
| Add hosted consent records to a new Next.js app. | Start with `npx @inth/cli init` and [`@inth/nextjs`](https://inth.com/docs/sdk/next/quickstart). |
| Use our own React banner in a new app without running a database. | Use [`@inth/react`](https://inth.com/docs/sdk/react/headless#minimal-example). Inth stores the choices and manages regional policies. |
| Change our existing c15t banner hosted by Inth. | Keep the installed packages, mode and project URL. |
| Install c15t or run our own backend. | Use c15t. For self-hosting, [set up `@c15t/backend`](https://c15t.com/docs/self-host/quickstart) without an Inth account. |
| Add a cookie banner. | Ask who will operate the backend before installing anything. |

For c15t, use the guides bundled with the installed version. Verify the saved choice and vendor requests in a browser.

## Validate the skill

```bash
npm run validate
```
