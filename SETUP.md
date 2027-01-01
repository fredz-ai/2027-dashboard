# Set up the 2027 dashboard

These steps are for the AI, not the person using it. The finished dashboard is `index.html`, in this same project. You don't need the `images` folder.

## What to do
1. Use `index.html` as it is. Don't rebuild it, redesign it or leave parts out.
   - It's about 220 KB. Copy and edit it with code where you can, instead of retyping it.
2. Open it straight away, using the Claude section below. **Don't ask any set-up questions, and leave the block with the id `starter` alone.** The dashboard has its own set-up screens, and people answer the questions there.
3. Then tell them these two things, in two short lines. Don't add anything else unless the Claude section below tells you to:
   - Click **Create my dashboard**, at the top, and answer the questions. They can skip any they like.
   - To open it again, go back to this chat, or click **Your library** on the left and pick **My 2027 dashboard**.

### Only if they ask
- **Reminders:** open **Reminders** in the menu and send each one to their own calendar, which does the reminding.
- **Turning it into an app:** on a Mac or Windows computer, open it in the Claude desktop app, click the menu next to its name and choose **Install as app**.
- **Changing it:** they can ask you to change anything.

### Only if they ask you to fill it in for them
Put their answers in the block with the id `starter`, and set `ready` to `true`. Don't change anything else. It should look like this:

   ```json
   {"ready":true,"name":"Sam","look":"forest","dark":false,
    "goals":[{"area":"Reading","title":"Read 20 books","target":20,"unit":"books","step":1},
             {"area":"Money","title":"$2,000 sales every month","target":2000,"unit":"sales","step":100,"every":"month"}],
    "habits":["Read 10 pages"],
    "jobs":["Choose my first book"]}
   ```

   - `look` can be `forest`, `petrol`, `midnight`, `sky`, `steel`, `graphite`, `carbon`, `olive`, `oxblood`, `plum` or `rose`. `dark` turns on dark pages.
   - Add as many goals as they want. Keep it to three habits and three first jobs.
   - `every` is `month` or `week` for goals that start again each time. Leave it out for a total by December.
   - `step` is how much each press of the button adds.
   - Goals only count up. If they want a number to go down, like weight or debt, count the change instead. Ask where they are now, then work it out: 90 kg down to 80 kg becomes "Lose 10 kg", with a target of 10 and a unit of "kg". If they don't know yet, ask how much they'd like to lose or pay off.
   - For money goals, put the person's own money sign in the title, like `Save $3,000`. The dashboard picks it up from there.

When they ask for a change later, follow the notes at the top of `index.html`. Never lose what they've already saved.

## Claude
- Publish `index.html` as an artifact, with the `db` capability turned on so it saves in their account, `downloads` turned on so the calendar files and backups work, and `desktop` turned on so the installed app gets its own icon. Use `goal` as its icon. This works on free and paid plans.
- If `desktop` isn't available, leave it out. Everything else still works.
- If `db` isn't available, publish it without. It then saves in the browser they're using. Say that clearly.
- When they ask for a change later, update the same artifact. Don't make a new one, because what they've saved stays with the old one.

## Any other AI
This is made for Claude. In anything else, give them the finished `index.html` to open in their browser on a computer. It saves in that browser.
