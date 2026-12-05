# Pantry Finder 2.0 setup

## What's new in 2.0
- **Shared needs lists:** coordinators sign in and update their pantry's needs, and the change shows for everyone right away.
- **Coordinator accounts:** each coordinator can edit only their own pantry. No more codes in the public code.
- **Website button** on every pantry card.
- **"Opens Thu at 9:30am"** when a pantry is closed, always in Pennsylvania time.
- **Privacy policy and terms of use** pages, linked in the footer.
- **AI disclosure** in Pantry Cook: names Claude/Anthropic and says what gets sent.
- **Food safety and allergy note** on every recipe.

---

## Part 1: Create the database (about 15 minutes, one time)

1. Go to **console.firebase.google.com** and click **Create a project**. Name it `pantry-finder`.
2. When it asks about **Google Analytics, turn it off.** (The privacy policy says the site has no analytics.)
3. In the left menu, open **Build → Firestore Database → Create database**. Choose a US location (like `us-east1`) and **production mode**.
4. Open the **Rules** tab. Delete what's there, paste everything from `firestore.rules`, and click **Publish**.
5. In the left menu, open **Build → Authentication → Get started**. Click **Email/Password**, turn on the first switch only, and **Save**.
6. Still in Authentication, open **Settings → Authorized domains → Add domain** and add `pa04-pantry-finder12.vercel.app`.
7. Click the **gear icon → Project settings**. Under **Your apps**, click the **web icon `</>`**, name it `Pantry Finder`, and register it. Skip Firebase Hosting.
8. Firebase shows a block with `apiKey`, `authDomain`, `projectId`, and `appId`. Those 4 values go in `CONFIG.FIREBASE` near the top of `index.html` (already filled in for project `pantry-finder-adb9d`).
   These values are meant to be public. The security rules are what protect the data.

## Part 2: Contact email

Already filled in (sairitviktalluri@gmail.com) in `index.html`, `privacy.html`, and `terms.html`.
To change it later, use **Cmd+Shift+H** in VS Code to find and replace it in all three files.

## Part 3: Upload

Upload `index.html`, `privacy.html`, `terms.html`, `firestore.rules`, and `SETUP.md` to GitHub and commit. Keep your existing `logo.png` and `api/recipe.js`. Vercel updates the site by itself.

## Part 4: Test it yourself first

1. Add **yourself** as a coordinator for p1 (steps below).
2. On the live site, click **I run a pantry: update needs**, type your email, click **Set or reset password**, and follow the email (check spam).
3. Sign in, change the list, and click **Save needs**. Then open the site on your phone and check that the new list shows there too.
4. When it works, delete your test account (Authentication → Users) and your `coordinators` record. The test needs list stays; the real coordinator will overwrite it.

---

## Adding a pantry coordinator (2 minutes each)

1. **Authentication → Users → Add user.** Enter their email and a long random password. You won't share it, since they set their own.
2. Copy the new user's **User UID**.
3. **Firestore Database → Start collection** (the first time) named `coordinators`. Add a document:
   - **Document ID:** the User UID you copied
   - **Field:** `pantryId`, type **string**, value is their pantry's id

| id | Pantry |
|----|--------|
| p1 | Pottstown Cluster |
| p2 | YWCA Tri-County |
| p3 | Daily Bread |
| p4 | Seeds of Hope |
| p5 | Jenkintown |

4. Send them the instructions (for the `[How to log in]` part of the emails):

> Go to https://pa04-pantry-finder12.vercel.app and click **"I run a pantry: update needs."** Type this email address and choose **"Set or reset password."** We'll email you a link to create your password (check your spam folder). After that, sign in anytime to update your list.

**To remove a coordinator:** delete their user in Authentication and their record in `coordinators`.

## Changing hours, addresses, or links
These live in the `PANTRIES` list in `index.html`. Edit, save, upload, and commit.
`schedule` uses day numbers (0 = Sunday … 6 = Saturday) and 24-hour decimal times (9:30am = 9.5, 4:45pm = 16.75).

## Requests from people
- **A pantry wants a change or to be removed:** edit `PANTRIES` (and delete its `needs` document in Firestore if it's being removed).
- **A coordinator asks you to delete their data:** delete their user, their `coordinators` record, and (if they ask) their pantry's `needs` document. The privacy policy promises this within 30 days.
