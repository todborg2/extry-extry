# extry-extry

extry-extry reads your newsletters and emails you one short briefing, three times a day.

## How it works

Gmail filters move your newsletters under a `newsletter` label. An Apps Script reads that label at about 6:05 a.m., 10:05 a.m., and 5:05 p.m. Central. It sends the new mail to the Gemini API, and it emails you the briefing. Each story names the senders and subject lines it came from. Google runs each trigger within about 15 minutes of its target time. The full design is in [BUILD_SPEC.md](BUILD_SPEC.md).

Each run makes at most 8 Gemini calls.

## What you need

- A Google account that receives the newsletters.
- Permission to create Gmail filters on that account.
- A Gemini API key from Google AI Studio (Step 2 below).
- About 30 minutes for the first setup.

If the account belongs to a Google Workspace organization, read [Workspace accounts](docs/workspace-setup.md) first. Your admin may need to turn on AI Studio.

## Free or paid tier

The Gemini API has two tiers. The tier depends on whether the project has billing turned on.

- **Free (no billing).** Request limits are on Google's [rate limits page](https://ai.google.dev/gemini-api/docs/rate-limits). At three runs a day with at most 8 calls per run, this script's volume fits within the free limits. Check the page for the current numbers. On the free tier, Google may use the content you send to improve its products. That content includes your newsletter text.
- **Paid (billing on).** Google says prompts and responses on a billed project are not used to improve its products ([billing guide](https://ai.google.dev/gemini-api/docs/billing)). Billing starts with a prepayment, usually $5. The API serves requests only while the balance is above $0.

Google changes these terms, and some questions about billed projects are still open. Check the [billing guide](https://ai.google.dev/gemini-api/docs/billing) before you rely on this. In the EEA, Switzerland, and the UK, the paid terms apply to all use, including free quota.

Stay on the free tier unless one of these is true:

- Privacy matters to you. Newsletters can contain personal or work content, and the paid tier keeps prompts out of product improvement.
- Briefings miss content because of limits. The footer line says "not reached" when messages did not fit in a run. A failure email that reports HTTP 429 means you hit the rate limit. If you see either one often, either reduce your newsletter subscriptions, or turn on billing. At present, extry-extry appears to cost about a penny a day at the lowest paid teir.

## Setup

Keep the API key out of this repository and out of chat. Store it only in the Apps Script Script Properties screen.

### Step 1: Create the Gmail label and filter

1. Open [Gmail filter settings](https://mail.google.com/mail/u/0/#settings/filters). Click the gear icon, choose **See all settings**, then open **Filters and Blocked Addresses**.
2. Click **Create a new filter**.
3. In **From**, type one line that lists every sender inside `from:( )`, with `OR` in capital letters between addresses. For example:

   ```
   from:(dw@email.dailywire.com OR noreply@reply.statesman.com OR email.replies@newsletter.mobilize.us)
   ```

   Replace the example addresses with your own senders. Add only senders whose mail is all newsletter content. Leave out banks, shops, and anything that sends account or login mail.
4. Click **Create filter**.
5. Check **Apply the label**, choose **New label**, and name it `newsletter`.
6. Check **Skip the Inbox (Archive it)**.
7. Check **Also apply filter to matching conversations** to include mail that already arrived.
8. Click **Create filter**.

The next newsletter should appear under the `newsletter` label and not in the Inbox.

### Step 2: Get a Gemini API key

Pick a tier first (see [Free or paid tier](#free-or-paid-tier)). Then make a key in a project that matches it.

1. For the paid tier, open the [AI Studio Projects page](https://aistudio.google.com/projects), click **Set up billing** next to the project, and follow the [billing guide](https://ai.google.dev/gemini-api/docs/billing#setup-billing). On a Workspace account, read [Workspace accounts](docs/workspace-setup.md) first. For the free tier, skip this step.
2. Open [AI Studio API keys](https://aistudio.google.com/api-keys) and click **Create API key**. Pick the project. Name the key `extry-extry` so you can tell it apart from the default key later.
3. Copy the key and store it in your password manager. Do not paste it into chat, a file, a doc, or this repository.
4. Leave the default key in place for now. Step 8 removes it.

AI Studio creates a default project and key when you first sign in ([API key docs](https://ai.google.dev/gemini-api/docs/api-key#google-cloud-projects)).

### Step 3: Create the Apps Script project

1. Open [script.google.com](https://script.google.com/) and click **New project**.
2. Click the title **Untitled project** and rename it `Newsletter Briefing`.
3. Delete the default code in `Code.gs`.
4. Open [src/Code.gs](src/Code.gs) on GitHub, copy the whole file, and paste it into `Code.gs`.
5. Leave `CONFIG.model` as it is. It is set to `gemini-3.5-flash-lite`, the lowest-cost model. If Google retires that model, copy a current Flash-Lite ID from the [Gemini model list](https://ai.google.dev/gemini-api/docs/models) into `CONFIG.model`.
6. Save with Ctrl+S.

The model is set in `CONFIG`, not in Script Properties. Only `GEMINI_KEY` goes there.

### Step 4: Store the API key as a Script Property

1. In the Apps Script editor, click the gear icon for **Project Settings**.
2. Scroll to **Script Properties** and click **Add script property**.
3. Name: `GEMINI_KEY`. Value: the key from Step 2.
4. Click **Save script properties**.

### Step 5: Set the time zone

In **Project Settings**, find **Time zone** and choose `America/Chicago`. The triggers use this setting, so the 6 a.m., 10 a.m., and 5 p.m. runs happen on Central time.

### Step 6: Test by hand

1. On the Project Settings page, click **Editor** in the left sidebar to go back to the code.
2. In the bar above the code, open the function dropdown, choose `briefing`, and click **Run**. Ignore the blue **Deploy** button. The script runs from the editor.
3. The first run asks for permissions. Review each one and approve it.

   ![Google consent screen listing four permissions: Gmail, external service, send email, and run when not present](docs/script-permissions.png)

   The script needs all four permissions:

   - **Read, compose, send, and permanently delete all your email.** This is the Gmail scope that `GmailApp` requires. It is broad, and the script only reads mail. Google offers no narrower scope for `GmailApp` ([GmailApp reference](https://developers.google.com/apps-script/reference/gmail/gmail-app)).
   - **Connect to an external service.** `UrlFetchApp` sends the newsletter text to the Gemini API ([UrlFetchApp reference](https://developers.google.com/apps-script/reference/url-fetch/url-fetch-app)).
   - **Send email as you.** `MailApp` sends the briefing and the failure notices. Full Gmail access already includes sending, so this adds no power ([MailApp reference](https://developers.google.com/apps-script/reference/mail/mail-app)).
   - **Run when you are not present.** `ScriptApp` creates the three daily triggers ([ScriptApp reference](https://developers.google.com/apps-script/reference/script/script-app)).
4. Check your inbox for a briefing. If no new mail has reached the `newsletter` label since the last run, the script sends nothing. To test on mail you have already seen, open **Project Settings > Script Properties**, set `LAST_RUN` to `0`, save, and run `briefing` again. A value of `0` makes the run look back 12 hours, as it does on the first run.
5. Open **Executions** in the left sidebar to see each run's log. Errors show there.

### Step 7: Create the schedule

1. In the function dropdown, choose `setupTriggers` and click **Run**.
2. Click the clock icon in the left sidebar, labeled **Triggers**. You should see three `briefing` triggers.
3. Click into a trigger to see its time. Google shows an hour window, such as "6am to 7am," in the America/Chicago time zone you set in Step 5.

The script asks for minute 5 of each hour. Google can run a trigger up to 15 minutes either side of that minute, so a briefing can arrive a little early or late. The timing does not change what a briefing contains, since each run covers all newsletters since the last run.

### Step 8: Delete the old key and rename the project

Do this only after a briefing arrives from the Step 6 test. Until then, the default key is your fallback.

1. Open the [AI Studio API keys](https://aistudio.google.com/api-keys) page. Delete only the older key, the default one. The key in Script Properties is the newer one. Deleting a key does not delete its project or billing account.
2. Optional: rename the project. Open the [AI Studio Projects page](https://aistudio.google.com/projects), open the three-dot menu on the row for **Default Gemini Project**, choose **Rename project**, and enter `extry-extry`. The project ID and number stay the same, so your key keeps working ([Resource Manager docs](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects)).

Do not click **Remove project**. That deletes every key in the project.

## Keep secrets out of the repository

[.gitignore](.gitignore) ignores common secret file names, including `.env` files, `*.key`, `*.pem`, `secrets/`, `credentials*.json`, `token*.json`, `.clasprc.json`, and `*.local.*` files. The one exception is `.env.example`, which may hold placeholder values only.

Check a path before you commit it with `git check-ignore -v <path>`. It prints the rule that matches and prints nothing when the file is not ignored.

`.gitignore` is a backstop. Keep the key in Script Properties, and never print it in a log or put it in a comment. If a key leaks, delete it in [AI Studio](https://aistudio.google.com/api-keys), create a new one, and update `GEMINI_KEY`.

## Troubleshooting

- **No briefing arrived.** A run sends nothing when no new mail with text has reached the `newsletter` label, so an empty window is normal. After three such runs in a row, the script emails one fixed alert that says 24 hours passed with no news. It sends once per streak. Check the Gmail filter from Step 1, then check **Executions**.
- **The briefing has a "Seen N newsletters" line above Sources.** N counts every message the run read. The line also counts repeats merged into one, messages with no text after cleaning, and messages that were not reached. Messages not reached this run arrive in a later briefing. A run reads at most 120 threads. If more matched, the line says so, and the extra threads are not read or carried over.
- **The run stopped early.** A run stops reading and calling Gemini after 4.5 minutes, so Apps Script does not cut it off at six. Messages not reached arrive in the next briefing. **Executions** logs the elapsed time after each phase (`collect`, `extract`, `cluster`, `brief`, `send`). Use those times to tune `timeBudgetMs`.
- **A failure email arrived.** Gemini returned an error, such as a bad key, a bad model ID, a billing problem, or HTTP 429 for the rate limit. The script does not advance `LAST_RUN`, so the next run covers the same window. Read the cause in **Executions**.
- **The failure email reports HTTP 404.** The `model` value does not match a current model. Copy the ID again from the [model list](https://ai.google.dev/gemini-api/docs/models).
- **A "Newsletter briefing skipped" email arrived.** Gemini found no news stories in the messages it read, or it answered with no text, usually because it blocked the content.
- **A "Newsletter briefing failed" email says Gemini gave no readable story list.** The first chunk returned malformed JSON twice. The next run retries the same window. The email gives the reason Gemini reported. Check **Executions** if it happens often.
- **The permissions prompt keeps returning.** Run the function once from the editor and approve every item on the screen.
- **AI Studio or project creation fails for a Workspace user.** Send your admin the steps in [Workspace accounts](docs/workspace-setup.md). The error messages and their fixes are in the [AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#project-creation-errors).

## Maintenance

- To add a newsletter, edit the **From** field of the Gmail filter.
- To stop briefings, open **Triggers** and delete all three triggers.
- To change the times, edit `setupTriggers` in the script and run it again. It removes the old triggers before it creates new ones.
- Check the Sources list in a briefing now and then, and confirm the filter matches only newsletters.
- When you change the script, bump `VERSION` at the top, in the format `v1.YYYYMMDD.N`. Every digest ends with that version, so you can tell whether the pasted copy is current.
- Every digest ends with a small gray link to the project page. To change it, edit `footerUrl` in `CONFIG`.
- To test the email formatting, see [Testing](#testing).

## Testing

The specs in `spec/briefing_spec.rb` check the email formatting in `src/Code.gs`. Each spec runs the script under Node.js with stubbed Google services (`Session`, `Utilities`, `Logger`, and `MailApp`). The specs send no mail and call no API.

Install the gems once:

```sh
bundle install
```

Run the specs from the project folder:

```sh
bundle exec rspec
```

Notes:

- Ruby must be 3.3.x, because the Gemfile sets `ruby '~> 3.3.0'`.
- Node.js must be on the PATH. Each spec starts `node`.
- The Gemfile pins `rspec` to `~> 3.12`. `Gemfile.lock` is committed, so every machine resolves the same gems.
- After you change the Gemfile, run `bundle update rspec` and commit the updated `Gemfile.lock`.
- Run the specs after each change to `src/Code.gs` and before you bump `VERSION`.

## Future work

- [Test plan for a higher-cost model](docs/model-upgrade-test-plan.md): compare Flash-Lite with a Flash or Hydrogen model before you change the default.
