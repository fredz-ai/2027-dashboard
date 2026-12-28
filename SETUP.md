# Set up the 2027 dashboard

These steps are for the AI the person is using. The finished dashboard is `index.html`, in this same project. You don't need the `images` folder.

## For every AI
1. Use `index.html` as it is. Don't rebuild it, redesign it or leave parts out.
   - It's about 160 KB. Copy and edit it with code where you can, instead of retyping it.
2. Ask the person these questions, one at a time. They can skip any of them.
   - What's your first name?
   - What has to change in 2027? Pick the three that matter most. For example: my business, coaching, content, my job, study, health, fitness, money, home and family, or anything else.
   - What does success look like for each one? Put a number on it, and say if it's a total for the year or something to hit every month or week.
   - What will you do every day to get there? Up to three habits.
   - What's your first move? Up to three things you can finish today.
3. Put their answers in the block with the id `starter`, and set `ready` to `true`. Don't change anything else during set-up. It should look like this:

   ```json
   {"ready":true,"name":"Sam","look":"forest","dark":false,
    "goals":[{"area":"My business","title":"50 customers","target":50,"unit":"customers","step":1},
             {"area":"Money","title":"£2,000 sales every month","target":2000,"unit":"sales","step":100,"every":"month"}],
    "habits":["Contact one new lead"],
    "jobs":["Message five past customers"]}
   ```

   - `look` can be `forest`, `petrol`, `midnight`, `sky`, `steel`, `graphite`, `carbon`, `olive`, `oxblood`, `plum` or `rose`. `dark` turns on dark pages.
   - `every` is `month` or `week` for goals that start again each time. Leave it out for a total by December.
   - `step` is how much each press of the button adds.
   - For money goals, put the person's own money sign in the title, like `Save $3,000`. The dashboard picks it up from there.
   - If they skip the questions, leave the block alone. The dashboard opens on an example, and **Create my dashboard** sets it up.
4. Open it for them using the section for your app below.
5. Tell them where it saves and how to find it again. Tell them reminders go through their own calendar, under **Reminders** in the menu. Give three examples of changes they could ask for, and say they're only examples.

When they ask for a change later, follow the notes at the top of `index.html`. Never lose what they've already saved.

## Claude
- Publish `index.html` as an artifact, with the `db` capability turned on so it saves in their account, and `downloads` turned on so the calendar files and backups work. Use `goal` as its icon.
- If their plan doesn't include saved data, publish it without `db`. It then saves in the browser they're using. Say that clearly.

## Gemini
- Open it in Canvas as an app.
- Connect `Store.load` and `Store.save` to Canvas's own private storage, so it saves across visits. Change nothing outside `Store`.

## ChatGPT
- **If Sites is available:** publish it as a private Site. Connect `Store.load` and `Store.save` to the Site's own storage. Change nothing outside `Store`.
- **If Sites isn't available:** say that this plan can't run and save an app. Offer them the finished `index.html` to open in their browser on a computer, where it saves. Or suggest setting it up in Gemini, which has a free plan.

## Any other AI
Give them the finished `index.html` to open in their browser on a computer. It saves in that browser.
