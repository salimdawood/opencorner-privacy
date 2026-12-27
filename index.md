# Privacy Policy — OpenCorner

_Last updated: 2026-12-27_

OpenCorner is a free directory that helps people in Lebanon discover small and homemade businesses.
This policy explains what we collect and why. Contact: **info.opencorner@gmail.com**.

## If you browse
- You do **not** need an account to browse or search.
- We do not use advertising or tracking SDKs.
- Our servers keep short-lived technical logs (time, page requested, error codes) to keep the service running.
  If you report a business, we store the reason and any details you give, with a one-way hash of your IP address
  (not the address itself) to limit abuse. These are kept with the report.
- Your language choice, the area you pick on the home screen, the list of businesses you recently opened and your recent
  searches are stored only on your phone. We never receive them. The categories you tick in "Select preferences" are
  also kept on your phone; the app sends their numbers to our server only to fetch suggestions, and we do not link them
  to you or keep them as your profile. Photos waiting to upload are also kept on your phone until they are sent,
  for up to 7 days, and then deleted.
- **Device check**: to keep the service safe from abuse, the app asks Google (Play Integrity and Firebase App Check) to
  confirm that the request comes from the genuine app on a real device. Google receives device and app integrity
  signals for this; we receive only the pass or fail result.
- **Anonymous usage counts**: our server adds up, per day, how often business pages and items are opened, which categories and
  areas are searched, how often contact buttons (WhatsApp, Instagram, phone and others) are tapped, how often a business is shown in
  search results, which app versions are in use, and the words people search for. Page, search and contact counts are kept per
  business, so that a business owner can see how their own business is doing (see "If you list a business"). No account, IP
  address or device id is stored with these counts, and a signed-in owner's own visits to their own business are not counted. A search word is shown
  to us only when at least three searches used it, rarely used words are deleted after a month, and text that looks like a
  number, phone number or email address is never kept. The counts are deleted after 13 months.

## If you list a business
- **Statistics about your business**: in the app you can see, for each of your businesses, how many times its page was opened,
  how often it appeared in search results, and how often each contact button was tapped, per day. These are the anonymous
  counts described above: they never say who visited. They are deleted with the business, and after 13 months at the latest.
- **Phone number**: you sign in with your phone number through Google Firebase Authentication, which sends the
  verification SMS. We store your number to identify your account and to mark a business as "phone verified" when
  its WhatsApp or phone link matches it. We never show your sign-in number unless you add it as a business link yourself.
- **Google sign-in (optional)**: we receive your Google account id and email address.
- **Notifications (optional)**: if you allow notifications, we store a device token (an id Google Firebase Cloud
  Messaging gives your phone) with your account, so we can tell you when a business is approved or needs changes.
  Admins get a message when a business waits for review. You can turn them off in the app (Settings) or in your
  phone's settings, and the token is removed when you sign out or delete your account.
- **Notifications list (inbox)**: each notice we send you (a business approved, needing changes, hidden or visible again, a
  reminder before a deleted business is erased, a weekly summary of your page views and contact taps, a message from the
  OpenCorner team, a reminder about an unfinished business) is also kept in a list in the app, with whether you have read it,
  for 90 days, then erased. The list is made by our service from data we already hold. You can switch off the weekly summary and
  the team's messages as phone notifications in Settings; they still appear in the list.
- **Unfinished businesses**: a draft, or a business that needs changes, that you do not edit for 90 days is moved to Recently
  deleted (after reminders at 30 and 83 days) and erased with its photos 30 days later unless you restore it.
- **Display name** you enter, and everything you publish for your business (name, descriptions, photos, prices,
  links, area). Published business pages are **public** by design.
- **Photos** you upload are stored on Cloudflare R2 and served publicly once your business is approved.
- **Content rules agreement**: when you submit a business for review we record which version of the
  [content rules](https://salimdawood.github.io/opencorner-privacy/content-rules.html) you agreed to, and when.
- **Accounts removed for serious breaches**: if we remove an account for a serious breach of the content rules, we keep a
  keyed one-way hash of its phone number and of its email address (not the number or address itself), with the reason and
  the name of the business, so the same number or email cannot list again. We keep it until we unblock it, for example
  after an appeal or when a number is given to someone else. We do not use it for anything else.

## Who processes the data
Google Firebase (sign-in, device checks, notifications), Google Cloud Run (servers), Neon (database), Cloudflare (image storage).
We do not sell or share your data with anyone else.

## Deleting your data
In the app: **Settings → Delete my account**. This permanently deletes your account, all your businesses, items and
photos from our database and storage straight away (backups are kept for up to 14 days, then removed).
The only personal data we may keep is the keyed hash of a number or email blocked for a serious breach (see above).
When you delete a business, section or item inside the app, we keep it hidden for 30 days so you can undo it, then
erase it and its photos. A draft or a business that needs changes that you leave unedited for 90 days is treated the same way (see above).
To delete only part of your data without deleting your account (for example one business, or your notification token), delete
it in the app, or email **info.opencorner@gmail.com** and tell us what to remove. You can also email us to delete everything.
We reply and delete within 30 days.
The anonymous usage counts (see above) are not tied to an account, so they are not deleted with it; they are removed after
13 months.

## Children
The app is not directed at children under 13 and business owners must be at least 18.

## Changes
We will update this page and the date above when this policy changes.

---

# Terms of use (short)
- Businesses are responsible for what they list, their prices and their products. OpenCorner does not sell anything,
  take payments, or take part in any deal between customers and businesses.
- Don't list illegal, dangerous or misleading things, or content you don't own. We may hide or remove any listing.
- What you can and cannot publish, and what happens when a rule is broken, is in the [Content rules](https://salimdawood.github.io/opencorner-privacy/content-rules.html). By listing a business you agree to them.
- The service is provided as is, free of charge.
