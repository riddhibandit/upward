# Upward Goal Planner

Upward Goal Planner is a free investment goal calculator. Enter your target amount, timeline and current holdings to see how far short you are today. Then explore savings plans to close the gap: steady or rising monthly savings, a lump sum, more time, or higher returns. Includes a growth chart, inflation option and multiple currencies.

## Use it

It is a single static page with no build step. Open `index.html` in a browser, or host the repository with GitHub Pages (Settings, Pages, deploy from the main branch).

## Accounts and saved plans

Sign up and sign in are built into the page, and signed-in users can save and reload plans. There is no server: accounts and plans are stored in the browser's local storage on the device where they were created, and passwords are hashed there with PBKDF2 and never sent anywhere. They do not sync between devices. For real accounts across devices, connect a backend such as Firebase or Supabase.

## How the numbers work

- Each holding grows at its own expected annual return, compounded monthly.
- New savings are added at the end of each month and grow at the return you set for new money.
- Monthly savings can rise by a fixed percentage each year.
- If you turn on inflation, the goal is treated as today's money and raised each year.

Projections use the returns you enter. Real returns vary and are never guaranteed. This is a planning aid, not financial advice.
