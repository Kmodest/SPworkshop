# Social Pullup — Self-Guided Workshop

## Welcome

This workshop walks you through **Social Pullup** — the social event planning app where you create "Pull Ups" (social events), discover local happenings, RSVP, chat, coordinate 1-on-1 meets, and more. By the end, you'll be confident creating events, managing guests, using every feature, and understanding what each subscription tier unlocks.

**Format:** Self-guided. Work through each part at your own pace on your iPhone. Each scenario tells you exactly what to tap and what to look for.

**Time:** ~60–90 minutes for the full workshop. Each part can stand alone if you're short on time.

**Download:** Install Social Pullup via TestFlight:
https://testflight.apple.com/join/buqd1CF7

> **Requirements:** iPhone running iOS 17.6 or later. Location Services enabled. Notifications enabled (for the full experience).

---

## Meet the Test Users

You'll step into the shoes of these four personas throughout the workshop. They represent different subscription tiers, lifestyles, and use cases — so every feature gets exercised.

| Name | Age | Role | Tier | Use Case |
|---|---|---|---|---|
| **Jasmine** | 20 | College student | Free | Casual hangouts, discovering local concerts, saving events to wishlist |
| **Derek** | 28 | Young professional | Social ($1.99/mo) | Weekly game nights, dinner plans, 1on1 meets with friends |
| **Mia** | 25 | Event enthusiast | Pro ($4.99/mo) | Hosts frequently, photo-heavy events, uses potluck & itinerary features |
| **Carlos** | 35 | Local business owner | Business ($9.99/mo) | Promotes venue events, verified badge, extended reach to area users |

**Jasmine** just transferred to a new school and doesn't know many people yet. She uses Social Pullup to find things to do nearby — concerts, pickup basketball, campus hangouts — and occasionally creates simple public events to meet new people. She's on the Free tier because she's testing the waters.

**Derek** has a solid friend group but hates the "what are we doing this weekend?" group text. He creates private Pull Ups for game nights and dinner, and uses 1on1 Meets to coordinate coffee runs and gym sessions. The Social tier gives him recurring events and more photo uploads.

**Mia** is the friend who plans everything. She hosts themed parties, potluck BBQs, and group outings. She needs unlimited events, full photo galleries, and the itinerary feature to keep guests organized. The Pro tier is built for her.

**Carlos** owns a local bar and grill. He uses Social Pullup to promote weekend events (live music, trivia night, happy hour specials) to people in the area. The Business tier gives him a verified badge, contact buttons on his events, and extended promotion radius.

---

## Part 1: Getting Started — Account & Profile (10 min)

### Scenario 1.1: Download and sign up

1. Open the TestFlight link on your iPhone: https://testflight.apple.com/join/buqd1CF7
2. Tap **Install** (or **Update** if you already have it)
3. Open **Social Pullup**
4. On the welcome screen, choose your sign-up method:
   - **Continue with Apple** (fastest — uses your Apple ID)
   - **Continue with Google**
   - **Sign Up with Email** (enter email + password)
   - **Sign Up with Phone** (enter phone number, verify via SMS)

**What you should see:**
- After signing up, you land on the **Home** tab — a mostly empty feed with a greeting based on the time of day ("Good morning," "Good afternoon," etc.)
- The bottom tab bar shows 5 icons: **Home**, **Discover**, **Pull Up** (center, prominent), **1on1**, **Profile**

![Welcome screen with sign-up options](screenshots/auth/signup.png)

> **Checkpoint:** You're signed in and see the 5-tab bar at the bottom. If you see a login screen instead, check your email for a verification link (email sign-up only).

### Scenario 1.2: Set up your profile

Let's make your profile look real — other testers will see this.

1. Tap the **Profile** tab (far right)
2. Tap your **avatar circle** at the top (or "Edit Profile")
3. Set your **Display Name** (use your real name or a test name)
4. Add a **Profile Photo** — tap the camera icon and choose from your photo library
5. Write a short **Bio** (e.g., "Testing Social Pullup! Love music and food.")
6. Scroll down and tap **Save**

**What you should see:**
- Your profile card now shows your name, photo, and bio
- Below it: a stats row showing **0 Hosted · 0 Attended · 0 Reviews**
- "Pulling up since [today's date]"

![Profile tab with completed profile](screenshots/profile/profile-setup.png)

### Scenario 1.3: Choose your interests

Your interests power the "For You" feed on the Home tab — the app shows events matching what you care about.

1. On the **Profile** tab, scroll to **Settings**
2. Tap **Manage Interests**
3. You'll see 14 category tiles: Social, Dinner, Party, Sports, Meetup, Outdoors, Games, Music, Networking, Food & Drink, Fitness, Arts, Nightlife, Other
4. Tap at least 3–4 that appeal to you (they'll highlight when selected)
5. Tap **Save**

**What you should see:**
- A confirmation that interests were saved
- Going back to the Home tab, the "For You" section will now prioritize events matching your selected categories

![Interest selection grid with categories](screenshots/profile/interests.png)

**Teaching moment:** The app also auto-records interests as you browse — if you keep tapping on Music events in Discover, the algorithm learns. But the manual selection here gives it a head start.

### Scenario 1.4: Explore profile settings

While you're on the Profile tab, take a quick tour of the settings:

1. **Appearance** — change the app theme/color
2. **Notifications** — toggle which push notifications you receive
3. **Calendar Sync** — connect to your device calendar (we'll use this in Part 8)
4. **Auto Hide** — set how long past events stay visible (12h / 24h / 36h / disable)
5. **Face ID** — enable biometric lock for the app (optional)

> **Note:** Don't change everything now — just know where these are. We'll revisit Calendar Sync and Notifications in later parts.

---

## Part 2: Creating Your First Pull Up (15 min)

Tap the **Pull Up** button (center of the tab bar) to open the event creation screen. This is the heart of the app.

### Scenario 2.1: Jasmine creates a simple public hangout

Jasmine wants to meet new people at a casual park hangout this weekend.

1. Tap the **Pull Up** button (center tab)
2. Enter **Title:** "Saturday Park Hangout"
3. Tap the **emoji picker** next to the title and choose 🌳
4. Enter **Description:** "Hanging out at the park — bring a frisbee, a blanket, whatever. Everyone's welcome!"
5. Set **Date & Time:** This Saturday, 2:00 PM
6. Tap **Location** and search for a local park (use your actual location or type any park name — the autocomplete will suggest places)
7. Set **Category:** Outdoors
8. Make sure **Public** is toggled ON (this is the default)
9. Leave everything else as-is
10. Tap **Create Pull Up**

**What you should see:**
- A success confirmation
- The event now appears on your **Home** tab under "Upcoming"
- On the **Discover** tab, other users in the area can find it under "Featured Events" or "Happening Soon"

![Create event screen with basic fields filled](screenshots/create/simple-event.png)

> **Checkpoint:** Go to the Home tab. You should see "Saturday Park Hangout" with the 🌳 emoji, the date, and the park location. Tap it to open the Event Detail view — you'll see tabs for Details, Itinerary, Feed, Guests, Potluck, and Photos.

### Scenario 2.2: Derek creates a private game night

Derek wants to invite only his friend group — no randoms.

1. Tap the **Pull Up** button
2. **Title:** "Friday Game Night"
3. **Emoji:** 🎲
4. **Description:** "Board games, snacks, and trash talk. BYOB."
5. **Date & Time:** This Friday, 7:00 PM
6. **Location:** Search for Derek's home address (or any address)
7. **Category:** Games
8. Toggle **Private** ON — this hides the event from Discover; only invited people can see it
9. Set **Guest Limit:** 8
10. Set **Dress Code:** "Casual — sweatpants encouraged"
11. Add a **Playlist Link:** paste any Spotify/Apple Music link
12. Tap **Create Pull Up**

**What you should see:**
- The event shows a 🔒 lock icon indicating it's private
- Guest limit shows "0/8" on the detail view
- The playlist link appears as a tappable button on the Details tab

![Private game night with guest limit and dress code](screenshots/create/private-event.png)

**Teaching moment:** Private events are invisible on Discover. The only way someone finds them is through a direct invite (link, QR code, or in-app invitation). This is perfect for house parties, intimate dinners, or anything you don't want public.

### Scenario 2.3: Mia creates a potluck BBQ with itinerary

Mia's going all out — cover photo, potluck coordination, and a full itinerary.

1. Tap the **Pull Up** button
2. **Title:** "Summer BBQ Bash"
3. **Emoji:** 🍖
4. **Description:** "Annual BBQ at Mia's! Grill is fired up, pool is open. Bring a dish to share."
5. **Date & Time:** Next Saturday, 12:00 PM
6. **Location:** Any address
7. **Category:** Food & Drink
8. Tap **Add Cover Photo** — choose a photo from your library (a food or outdoor photo works great)
9. Tap **Theme** and pick a theme style for the event card appearance
10. Toggle **Itinerary Open** ON — this lets guests suggest plans/activities
11. Toggle **Plus-Ones Allowed** ON
12. Tap **Create Pull Up**

**What you should see:**
- The event card on Home shows your cover photo
- The Event Detail view has all 6 tabs active: Details, Itinerary, Feed, Guests, Potluck, Photos

![BBQ event with cover photo and theme](screenshots/create/potluck-event.png)

13. Now tap the **Potluck** tab on the event detail
14. Tap **+ Add Item**
15. Add a few potluck items:
    - "Burgers & Hot Dogs" — category: **Food** (host is bringing this)
    - "Chips & Salsa" — category: **Food** (unclaimed — guests can claim)
    - "Ice & Cooler" — category: **Supplies**
    - "Sodas & Water" — category: **Drinks**
16. Mark "Burgers & Hot Dogs" as **claimed by you** (the host)

**What you should see:**
- Potluck items organized by category (Food, Drinks, Supplies, Other)
- Claimed items show who's bringing them
- Unclaimed items have a "Claim" button for guests

![Potluck tab with categorized items](screenshots/create/potluck-items.png)

> **Checkpoint:** Your event has a cover photo, theme, potluck items, and itinerary enabled. This is a fully loaded Pull Up — the kind Mia creates every weekend.

### Scenario 2.4: Carlos creates a promoted venue event

Carlos wants to promote Trivia Night at his bar to everyone within 10 miles.

1. Tap the **Pull Up** button
2. **Title:** "Thursday Trivia Night"
3. **Emoji:** 🧠
4. **Description:** "Free trivia every Thursday! Teams of 4. Prizes for top 3."
5. **Date & Time:** This Thursday, 7:30 PM
6. **Location:** Search for a local bar/restaurant (or any venue)
7. **Category:** Social
8. Toggle **Promote to Area** ON

**New fields appear when promotion is enabled:**

9. **Cover Image** — required for promoted events (upload a photo)
10. **Price Type:** Select **Free** (other options: $, $$, $$$, $$$$, Custom, BYOB, Donations)
11. **Highlights:** Tap to select: ✅ Free Food, ✅ Parking, ✅ Games (16 options total: DJ, Free Food, Open Bar, Parking, RSVP Required, 21+, Live Music, etc.)
12. **Vibe Tags:** Select: Chill, Networking (options include: Chill, Hype, Networking, Date Night, etc.)
13. **Promo Message:** "Win prizes and bragging rights every Thursday!"
14. **Spots Remaining:** 40
15. **Template Style:** Choose a visual template for the promo card
16. **Promotion Window:** 7 days (how long the promotion runs before the event)
17. Tap **Create Pull Up**

**What you should see:**
- The event appears in **Buzz Near You** on other users' Home tabs
- On Discover, it shows as a promoted event with the cover image, price badge, highlights, and vibe tags
- Carlos's Business badge (verified checkmark) appears on the event card

![Promoted event with highlights, vibes, and promo message](screenshots/create/promoted-event.png)

**Teaching moment:** Promoted events are the Business tier's killer feature. Regular Pull Ups only show to friends and nearby users browsing Discover. Promoted events get prominent placement in "Buzz Near You" and reach users within the promotion radius — even users who aren't following Carlos.

### Scenario 2.5: Try AI description generation

Don't know what to write? Let the AI help.

1. Tap the **Pull Up** button
2. Enter a **Title:** "Sunset Yoga"
3. Set a **Date/Time** and **Location**
4. Set **Category:** Fitness
5. Find the **AI Description** toggle and turn it ON
6. Tap **Generate** (or the magic wand icon)

**What you should see:**
- The description field auto-fills with an AI-generated paragraph based on your title, category, date, and location
- You can edit it afterward or regenerate

![AI-generated event description](screenshots/create/ai-description.png)

> **Note:** AI generation uses the Anthropic Claude API. In TestFlight, this should work but may be slow on first use. If it doesn't generate, the API key may need configuration — report this as a bug.

### Scenario 2.6: Use a quick template

For common event types, templates pre-fill most fields.

1. Tap the **Pull Up** button
2. Look for the **Templates** section (scroll down or look for template cards)
3. Tap **Game Night** (other options: Birthday, BBQ, Pickup Game, Karaoke, Coffee, Movie, Outdoor Adventure)

**What you should see:**
- Title, emoji, category, and description auto-fill with template defaults
- You just need to set date, time, and location
- Edit any pre-filled field to customize

**Teaching moment:** Templates are a quick-start, not a straitjacket. They fill in the boring parts so you can focus on the details that matter — when, where, and who's invited.

---

## Part 3: Discovering Events (10 min)

Tap the **Discover** tab (second from left). This is where you find things to do.

### Scenario 3.1: Browse the Discover tab

1. Tap **Discover** in the tab bar
2. At the top, you'll see **category filter pills**: All, Social, Dinner, Party, Sports, Meetup, Outdoors, Games, Music, Networking, Food & Drink, Fitness, Arts, Nightlife, Other
3. Below that, the page is divided into sections:
   - **Promoted Events** — events marked for promotion (like Carlos's Trivia Night)
   - **Featured Events** — upcoming public Pull Ups near you
   - **Happening Soon** — full event list with filtering
   - **Nearby Vendors & Places** — restaurants, bars, gyms, etc.
   - **Local Events** — concerts, sports, theater from Ticketmaster & SeatGeek

![Discover tab with all sections visible](screenshots/discover/discover-main.png)

4. Tap the **Music** category pill

**What you should see:**
- ALL sections filter simultaneously — only music-related events, vendors, and local events remain
- Sections with no matching results hide entirely (no empty "No events found" messages)
- Tap **All** to clear the filter

**Teaching moment:** The category pills are a global filter — they control every section on the page at once. This means if you tap "Sports," you'll see sports Pull Ups, sports venues, and sports events from Ticketmaster all in one filtered view.

### Scenario 3.2: Search for local events

1. Tap the **search bar** at the top of Discover
2. Type a keyword like "concert" or "basketball"
3. Browse the results — these come from **Ticketmaster** and **SeatGeek** APIs

**What you should see:**
- Event cards showing: name, date, venue, and a "trending" badge if popular (Hot, Selling Fast)
- Social data layered on: how many Social Pullup users are going or have wishlisted
- Tapping a local event opens its detail view with venue info and ticket links

![Local event search results with trending badges](screenshots/discover/local-events.png)

### Scenario 3.3: Save a local event and create a Pull Up from it

Jasmine finds a concert she wants to attend — but she wants to make it a group outing.

1. Find a local event in the search results
2. Tap the **bookmark/save icon** (heart or star) to add it to your wishlist
3. Now tap **Create Pull Up** on that event card (if available) — or go to the Pull Up tab and manually create an event at the same venue and date

**What you should see:**
- The saved event appears in your **Saved Events** (accessible from Home tab)
- If you created a linked Pull Up, your friends can RSVP to your event while also seeing the original Ticketmaster/SeatGeek listing

**Teaching moment:** This is Jasmine's power move — she finds a concert on Discover, saves it, then creates a Pull Up so her friends can coordinate around it. The concert has tickets; the Pull Up has the group chat, carpooling plans, and meetup logistics.

### Scenario 3.4: Explore Nearby Vendors & Places

1. Scroll to the **Nearby Vendors & Places** section on Discover
2. Tap any vendor card (a restaurant, bar, gym, etc.)

**What you should see:**
- A detail sheet slides up (`.medium` height) showing:
  - Name and category
  - Distance from you
  - Address
  - **Phone number** (tappable — opens dialer)
  - **Website** (tappable — opens Safari)
  - **"Get Directions"** button (opens Apple Maps)

![Vendor detail sheet with contact info and directions](screenshots/discover/vendor-detail.png)

3. Tap **Get Directions** to see it mapped

**Teaching moment:** Nearby vendors aren't events — they're places. If Carlos has a Business account, his bar shows up here for nearby users. This is passive discovery: "What's around me right now?"

### Scenario 3.5: Filter by category and watch sections sync

1. Go back to the main Discover view
2. Tap **Food & Drink** in the category pills
3. Observe: nearby vendors filter to restaurants/bars, local events filter to food festivals, Pull Ups filter to dinner/food events
4. Tap **Nightlife** — watch it shift to bars, clubs, late-night events
5. Tap **All** to reset

> **Checkpoint:** You've browsed Discover, searched local events, saved one to your wishlist, explored a vendor detail sheet, and used category filtering. You now know how to find things to do.

---

## Part 4: RSVPs, Guest Management & Event Day (15 min)

### Scenario 4.1: RSVP to an event

Find an event to RSVP to. If you're testing solo, use one of the events you created in Part 2 (you'll be auto-RSVP'd as host). Otherwise, find a public event on Discover.

1. Tap into any event's **Event Detail** view
2. Look for the **RSVP section** on the Details tab
3. You'll see 3 buttons: **Going** ✅ | **Maybe** 🤔 | **Can't Make It** ❌
4. Tap **Going**

**What you should see:**
- Your status updates to "Going" with a checkmark
- The guest count increments
- On the **Guests** tab, your name now appears in the attendee list with a "Going" badge

![RSVP buttons with Going selected](screenshots/events/rsvp.png)

5. Tap **Maybe** to change your status
6. Notice the guest count adjusts — "Maybe" doesn't count toward the main attendee number but appears separately

### Scenario 4.2: Host dashboard

You need to be the host of an event for this scenario. Use "Summer BBQ Bash" (Mia's event from Scenario 2.3).

1. Open your event and look for the **Host Tools** section (gear icon or "Host Dashboard")
2. Tap **Host Dashboard**

**What you should see:**
- **RSVP Overview:** Going / Maybe / Can't Make It counts
- **Check-In Progress:** X of Y guests checked in (starts at 0)
- **Potluck Status:** X of Y items claimed
- Quick action buttons: Edit Event, Invite Squad, QR Check-In

![Host Dashboard with RSVP and check-in overview](screenshots/events/host-dashboard.png)

### Scenario 4.3: Invite friends

Still on your hosted event:

1. Tap **Invite Squad** (or the invite/share button)
2. You'll see options:
   - **Invite from Contacts** — bulk-select contacts to send invites
   - **Share Link** — generates a shareable link (text, AirDrop, etc.)
   - **QR Code** — generates a QR code others can scan to find the event

3. Try **Share Link** — tap it and see the share sheet with the event link
4. Try **QR Code** — a scannable QR code appears that links to your event

![Invite options: contacts, link, QR](screenshots/events/invite-options.png)

**Teaching moment:** The QR code is a great in-person tool. At a party, someone asks "How do I find this on the app?" — you pull up the QR, they scan it, boom. No spelling out URLs or searching.

### Scenario 4.4: QR Check-In

This is an event-day feature. The host generates a QR code; guests scan it to "check in."

**As the host:**
1. Open your event
2. Tap **QR Check-In** in Host Tools
3. A QR code appears on screen — this is what guests scan when they arrive

**As a guest (simulated):**
1. Open the event you've RSVP'd to
2. Look for the **Check In** button or scan icon
3. Point your camera at the host's QR code (or tap "Check In" if self-check-in is enabled)

**What you should see:**
- The host's dashboard updates in real-time: "1 of X checked in"
- The guest's profile shows a check-in badge on the guest list

![QR Check-In code displayed for scanning](screenshots/events/qr-checkin.png)

> **Note:** For solo testing, you can't easily scan your own QR code. If testing with a partner, have one person host and the other scan. The important thing is to see the QR generate and the check-in counter on the dashboard.

### Scenario 4.5: Potluck management

Go back to Mia's "Summer BBQ Bash" event.

1. Tap the **Potluck** tab
2. You should see the items you added in Scenario 2.3 (Burgers, Chips, Ice, Sodas)
3. If you're testing with another user, have them tap **Claim** on "Chips & Salsa"

**What you should see:**
- Claimed items show the claimer's name and avatar
- Unclaimed items still show the "Claim" button
- The host dashboard's Potluck Status updates (e.g., "2 of 4 items claimed")

![Potluck items with claimed and unclaimed states](screenshots/events/potluck.png)

**Teaching moment:** Potluck prevents the classic problem of everyone bringing chips and no one bringing drinks. The host lists what's needed; guests claim items. Accountability built in.

### Scenario 4.6: Event itinerary

Still on the BBQ event (which has "Itinerary Open" enabled):

**As the host (Mia):**
1. Tap the **Itinerary** tab
2. Tap **+ Add Plan**
3. Add: "Pool opens at 1 PM"
4. Add another: "Grill starts at 12:30 PM"

**As a guest (if itinerary is open):**
1. Tap the **Itinerary** tab
2. Tap **Suggest a Plan**
3. Suggest: "Volleyball tournament at 3 PM"
4. The host sees the suggestion and can **Confirm** or **Decline** it

**What you should see:**
- Host-added plans show immediately with a confirmed badge
- Guest suggestions show as "Suggested" until the host confirms
- The itinerary builds into a timeline of the event

![Event itinerary with host plans and guest suggestions](screenshots/events/itinerary.png)

### Scenario 4.7: Event photos

1. Open any event and tap the **Photos** tab
2. Tap **+ Upload Photo**
3. Select a photo from your library

**What you should see:**
- The photo appears in the event's gallery
- Other attendees can view and (if their tier allows) download photos

**Tier limits on photos:**
| Tier | Photos per Event |
|---|---|
| Free | 0 (upload blocked) |
| Social | 5 |
| Pro | 25 |
| Business | 25 |

![Event photo gallery with upload button](screenshots/events/photos.png)

> **Note on Free tier:** If you're on the Free tier, tapping upload will show a paywall prompt. This is intentional — photos are a premium feature.

### Scenario 4.8: Rate an event

After an event's date/time has passed:

1. Open the past event
2. Look for the **Rate This Event** prompt (only visible to attendees who RSVP'd "Going")
3. Tap **1–5 stars**
4. Add an optional **comment** ("Great time! Food was amazing.")
5. Submit

**What you should see:**
- Your rating appears on the event
- The host's profile stats update: their review count and average rating change

![Event rating with stars and comment](screenshots/events/rating.png)

> **Note:** For testing purposes, you may need to create an event in the past (or wait until one of your test events passes) to see the rating prompt.

---

## Part 5: Event Chat & Social Features (10 min)

### Scenario 5.1: Post on the event Feed

Every event has a live activity **Feed** where attendees can share updates, photos, and quick statuses.

1. Open any event you're attending (host or RSVP'd)
2. Tap the **Feed** tab
3. Tap one of the quick-status chips at the top (e.g., "🚗 On my way!" or "🎉 Having a blast!")
4. Or type your own update in the **"Share an update..."** field at the bottom and tap the **send arrow**
5. To share a photo, tap the **camera** button, select a photo, add a caption, and tap **Post to Feed**

**What you should see:**

- Your post appears as a card with your avatar, name, and timestamp
- Other attendees can tap the **heart** to like or the **comment bubble** to reply
- Quick statuses appear with a colored highlight

![Event Feed with posts and quick statuses](screenshots/chat/event-chat.png)

### Scenario 5.2: Create a poll in Event Chat

Polls live in the **Event Chat**, which is separate from the Feed.

1. On the event detail screen, tap the **Event Chat** button (speech bubbles icon)
2. In the chat, tap the **poll icon** (📊 bar chart) in the message toolbar
3. Enter a question: "What time should we start the volleyball tournament?"
4. Add options: "2 PM", "3 PM", "4 PM" (you can add up to 6 options)
5. Optionally toggle settings: **Allow multiple votes**, **Anonymous voting**, or **Set deadline**
6. Tap **Post**

**What you should see:**

- The poll appears as a card in the chat with a 📊 POLL header
- Each option is a tappable row — tap to vote, tap again to remove your vote
- After voting, progress bars and vote counts appear in real-time
- If you set a deadline, a countdown timer shows in the footer
- The poll creator can close the poll early by tapping the **✕** button on the card — closed polls show final percentages and a 🏆 on the winning option

![Poll in event chat with voting options](screenshots/chat/poll.png)

### Scenario 5.3: Pin a post on the Feed

Hosts can pin important posts so they stay at the top of the Feed.

1. On the **Feed** tab, find an important post (or create one: "PARKING: Use the lot on Oak Street, not the garage")
2. Tap the **...** menu on the post
3. Tap **Pin to Top**

**What you should see:**

- The post gets a "Pinned by host" badge with a pin icon
- Pinned posts appear at the top of the Feed so newcomers see them immediately
- To unpin, tap **...** again and select **Unpin**

### Scenario 5.4: Friends Activity on Home

Go back to the **Home** tab and scroll down.

1. Look for the **Friends Activity** section

**What you should see (if you have friends on the app):**
- Grouped activity entries: "Derek created Game Night," "Jasmine RSVP'd to Summer BBQ," "Carlos promoted Trivia Night"
- Activities are grouped by type — multiple friends RSVPing to the same event show as one entry
- Tapping any activity takes you to that event

![Friends Activity feed on Home tab](screenshots/home/friends-activity.png)

> **Note:** If you're testing solo, this section may be empty. Add a friend (Profile → Friends) to see activity populate.

### Scenario 5.5: Buzz Near You

1. On the **Home** tab, scroll to **Buzz Near You**

**What you should see:**
- Promoted Pull Ups from Business users (like Carlos's Trivia Night)
- User-promoted local events
- Each buzz card shows: cover image, title, price badge, highlights, and distance

![Buzz Near You section with promoted events](screenshots/home/buzz.png)

**Teaching moment:** Buzz is the discovery engine for promoted content. It's separate from Discover — Buzz shows on the Home tab so users see promoted events without actively browsing. This is what Carlos pays for with the Business tier.

---

## Part 6: 1on1 Meets (15 min)

Tap the **1on1** tab (fourth from left). This is for private, person-to-person coordination — not group events.

### Scenario 6.1: Create an In Person meet

Derek wants to grab lunch with a friend.

1. Tap the **1on1** tab
2. Tap **+ New Meet** (or the plus button)
3. **Title:** "Lunch at Panera"
4. **Emoji:** 🥪
5. **Meeting Type:** Tap **In Person** (should be the default)
6. **Date & Time:** Tomorrow, 12:00 PM
7. **Location:** Search for a restaurant
8. **Invite:** Select a friend from your contacts or enter their username
9. Tap **Create**

**What you should see:**
- The meet appears in your 1on1 list with a **Pending** badge (waiting for the invitee to accept)
- The meet card shows the 🥪 emoji next to the title and an "In Person" icon

![New In Person meet with Pending status](screenshots/meets/create-inperson.png)

### Scenario 6.2: Create a Video meet

1. Tap **+ New Meet**
2. **Title:** "Catch Up Call"
3. **Emoji:** 💻
4. **Meeting Type:** Tap **Video**
5. **Video Link:** Paste a Zoom or Google Meet link (any URL works for testing)
6. **Date & Time:** Set a date
7. **Invite** a friend
8. Tap **Create**

**What you should see:**
- The meet card shows a **camera icon** indicating Video type
- In the meet detail, the video link appears as a tappable button that opens in your browser

![Video meet with link displayed](screenshots/meets/create-video.png)

### Scenario 6.3: Create a Phone meet

1. Tap **+ New Meet**
2. **Title:** "Quick Check-In"
3. **Emoji:** 📞
4. **Meeting Type:** Tap **Phone**
5. **Phone Number:** Enter a phone number
6. Set a date/time
7. Tap **Create**

**What you should see:**
- The meet card shows a **phone icon**
- In the meet detail, three action buttons appear: **Call** (opens dialer), **Copy** (copies number), **Text** (opens Messages)

![Phone meet with call/copy/text actions](screenshots/meets/create-phone.png)

**Teaching moment:** The three meeting types reflect how people actually connect — not everything is in person. Derek uses Video meets for friends who moved away and Phone meets for quick coordination calls. The type-specific fields (video link, phone number) only appear for that type — no clutter.

### Scenario 6.4: Chat in a meet

1. Open any meet from your 1on1 list
2. You'll land on the **chat view** — this is a private 1-on-1 conversation
3. Type a message: "See you tomorrow!"
4. Send it

**Now try reactions (iMessage-style):**
5. **Long-press** on any message
6. A reaction overlay appears with 15 emoji options: ❤️ 🩷 👍 👎 Ha Ha ‼️ ❓ 😂 👌 ❤️‍🔥 🎉 🥹 😡 😢 🤯
7. Tap **👍**
8. The reaction appears as a badge at the top-right of the message bubble

![Meet chat with emoji reaction overlay](screenshots/meets/chat-reactions.png)

**What you should also see on the overlay:**
- A dimmed background
- The message preview
- An action menu below: **Copy**, **Edit** (your own messages), **Delete**
- Haptic feedback when the overlay opens

> **Note:** "Ha Ha" in the reaction bar renders as bold blue text, not an emoji — this matches iMessage's style.

### Scenario 6.5: Shared Items panel

Meets have a shared data panel — a hub for everything you're coordinating.

1. Open a meet
2. Find the **Shared Items** panel (look for a panel/drawer icon or scroll below the chat)
3. You'll see 5 categories:

| Category | What it does |
|---|---|
| **Photos** | Upload and share images |
| **Locations** | Pin places, share live location |
| **Contacts** | Share contact cards |
| **Files** | Share documents |
| **Payments** | Send money via Venmo/PayPal links |

4. Tap **Photos** → **+ Add** → select a photo from your library
5. Tap **Locations** → **+ Pin Location** → search for a place
6. Tap **Payments** → add a Venmo or PayPal link

![Shared Items panel with 5 categories](screenshots/meets/shared-items.png)

**Teaching moment:** The shared panel keeps everything in one place. Instead of texting "what was that restaurant?" and scrolling through 200 messages to find it, you pin the location in Shared Items. It stays there, accessible anytime.

### Scenario 6.6: Suggest a plan

1. In a meet, tap the **Find a Spot** button (magnifying glass icon near the top)
2. Choose a location mode: **Near Me**, **Near Them**, **Middle** (midpoint between you), or **Custom** (enter a city or zip)
3. Browse categories — Events, Restaurants, Cafes, Bars, Parks, Movies, Bowling, Arcades, and more
4. Tap a place from the results
5. Pick a date and time (or check **Decide later**)
6. Tap **Suggest This Spot**

**What you should see:**

- A plan card appears in the meet chat showing the place name, address, category tag, and date (if set)
- If no date was set, a **Set Time** button appears on the card
- Below the card: "Waiting for [name]" with a spinner while the other person decides

**What the other person sees:**

- The same plan card with three buttons: **Confirm** (green), **Pass** (red), and **Counter** (opens Find a Spot to suggest a different place)

**After confirmation:**

- The plan status changes to "Confirmed" with a green badge
- Two new controls appear: **On Calendar** toggle and **Reschedule** button
- Tapping **On Calendar** adds the plan to the device calendar

![Plan suggestion with confirm/decline buttons](screenshots/meets/plan-suggestion.png)

### Scenario 6.7: Meet statuses

Meets flow through a lifecycle:

| Status | Meaning |
|---|---|
| **Pending** | Waiting for the invitee to accept |
| **Active** | Both people accepted — meet is on |
| **Declined** | Invitee declined |
| **Completed** | Past the scheduled date |

1. On the **1on1** tab, use the filter pills: **All**, **Active**, **Pending**
2. Notice how meets sort into the right buckets

**What you should see:**
- Pending meets have an **Accept / Decline** prompt for the invitee
- Active meets show the full chat and shared panel
- A **Nudge** button appears on pending meets (lets you remind the invitee — with a cooldown so you can't spam)

![1on1 tab with status filters](screenshots/meets/status-filters.png)

### Scenario 6.8: Invite code

Meets have shareable invite codes for a unique join flow.

1. Open any meet
2. Look for the **Invite Code** or **Share** option
3. Copy or share the code

**What the recipient does:**
- Open Social Pullup
- Enter the invite code (or tap the shared link)
- They join the meet as an unconfirmed invitee

**Teaching moment:** Invite codes are useful when you don't have someone's Social Pullup username — just text them the code and they're in.

---

## Part 7: Subscriptions & Premium Features (10 min)

### Scenario 7.1: View the paywall

1. Go to **Profile** → look for **Upgrade** or **Subscription** in settings
2. Tap it to see the paywall screen

**What you should see:**
- Three tiers side by side: **Social**, **Pro** (marked "Most Popular"), **Business**
- Monthly and yearly pricing (yearly shows ~33% savings)
- Feature bullets under each tier

![Subscription paywall with 3 tiers](screenshots/subscriptions/paywall.png)

### Subscription Tiers at a Glance

| Feature | Free | Social ($1.99/mo) | Pro ($4.99/mo) | Business ($9.99/mo) |
|---|---|---|---|---|
| **Photos per event** | 0 | 5 | 25 | 25 |
| **Photo storage** | — | 30 days | Forever | Forever |
| **Photo downloads** | — | When both friends subscribed | Any photo | Any photo |
| **Events per month** | 3 | 10 | Unlimited | Unlimited |
| **Invites per event** | 10 | 25 | Unlimited | Unlimited |
| **Friend groups** | 1 | 5 | Unlimited | Unlimited |
| **Recurring events** | — | ✅ | ✅ | ✅ |
| **Ad-free** | — | ✅ | ✅ | ✅ |
| **Priority placement** | — | — | ✅ (trending) | ✅ |
| **Custom reminders** | — | — | ✅ | ✅ |
| **Pro badge** | — | — | ✅ | ✅ |
| **Extended promotion** | — | — | — | ✅ (larger radius) |
| **Verified badge** | — | — | — | ✅ |
| **Contact buttons** | — | — | — | ✅ (call, email, website) |
| **Yearly price** | Free | $15.99/yr ($1.33/mo) | $39.99/yr ($3.33/mo) | $79.99/yr ($6.67/mo) |

### Scenario 7.2: Carlos enables Business profile

1. Subscribe to the Business tier (in TestFlight, use sandbox purchases)
2. Go to **Profile** → **Business Profile**
3. Enter business name, phone, email, website
4. Toggle **Business Account** ON

**What you should see:**
- A **verified checkmark badge** appears next to Carlos's display name
- Events he creates show the business name and contact buttons (Call, Email, Website)
- His promoted events get **extended promotion radius** — reaching more users

![Business profile with verified badge and contact info](screenshots/subscriptions/business-profile.png)

### Scenario 7.3: Mia uses Pro features

With the Pro tier, Mia unlocks the full toolkit:

1. **Unlimited events** — no monthly cap (Free has none, Social has 10)
2. **25 photos per event** — upload a full gallery from the BBQ
3. **Permanent photo storage** — photos never expire (Social deletes after 30 days)
4. **Unlimited invites** — invite the whole school to her party
5. **Priority event placement** — her Pull Ups show higher in trending on Discover
6. **Pro badge** — a badge on her profile showing she's a power user

> **Note on TestFlight testing:** Sandbox subscriptions work in TestFlight but behave differently — monthly subs renew every few minutes, and yearly subs renew every hour. Tier features should unlock immediately after sandbox purchase.

---

## Part 8: Home Tab Deep Dive & Notifications (5 min)

### Scenario 8.1: Home feed walkthrough

Go to the **Home** tab and explore all the sections:

1. **Greeting** — personalized by time of day
2. **Quick Actions Bar** — 5 shortcut buttons:
   - Create Event
   - Invitations (pending event invites)
   - Calendar (synced events)
   - Friends (friend list)
   - Invite (share referral)
3. **Upcoming** section:
   - Your upcoming Pull Ups (as host or RSVP'd)
   - Your upcoming 1on1 Meets (confirmed plans)
4. **For You** — events matching your interests (set in Scenario 1.3)
5. **Buzz Near You** — promoted events in your area
6. **Friends Activity** — what your friends are doing
7. **Recent Activity** — your own event attendance history

![Home tab with all sections visible](screenshots/home/home-full.png)

### Scenario 8.2: Notification bell

1. Look for the **bell icon** in the top corner of the Home tab
2. The badge number shows your **unread notification count** (updates in real-time)
3. Tap the bell to see the notification list

**What you should see:**
- Notifications for: RSVPs, chat messages, friend requests, event invites, meet invites, reactions, check-ins
- Each notification is tappable — it deep-links to the relevant event, meet, or profile
- **"Clear All"** button (top-left, red) deletes all notifications

![Notification list with various notification types](screenshots/home/notifications.png)

**Teaching moment:** Notifications sync across the app icon badge and the in-app bell. When you open a chat, related notifications auto-clear — no manual cleanup needed.

### Scenario 8.3: Calendar sync

1. Go to **Profile** → **Calendar Sync**
2. Enable calendar syncing
3. Now go to an event or meet and look for the **Add to Calendar** option
4. Tap it

**What you should see:**
- The event/meet appears in your iPhone's Calendar app
- If the event is edited later, the calendar entry updates automatically
- If a meet plan is confirmed, it also syncs to your calendar

![Add to Calendar prompt on event detail](screenshots/home/calendar-sync.png)

### Scenario 8.4: Saved Events

1. On the Home tab, look for **Saved Events** (or find it in Quick Actions)
2. Tap it to see your wishlist

**What you should see:**
- Any local events (Ticketmaster/SeatGeek) you bookmarked in Scenario 3.3
- Tap any saved event to view its details or create a Pull Up from it

---

## Bonus: Apple Watch Companion App

Social Pullup includes an **Apple Watch companion app** that keeps you connected from your wrist.

### What the Watch app does

- **Upcoming events** — see your next Pull Ups and 1on1 Meets at a glance
- **Notifications** — event invites, RSVPs, chat messages, and check-in alerts mirror to your Watch
- **Quick glance** — see event name, time, and location without pulling out your phone

### How it syncs

The Watch app connects to your iPhone via `WatchConnectivity`. Data syncs automatically — when you create an event or confirm a meet plan on your phone, it appears on your Watch within seconds.

### Try it

1. If you have an Apple Watch paired, open the **Social Pullup** app on your Watch
2. You should see your upcoming events and meets
3. Create an event on your iPhone — watch it appear on your wrist
4. Have someone send you an event invite or chat message — the notification appears on your Watch with the event details

![Apple Watch showing upcoming events](screenshots/watch/watch-events.png)

> **Note:** The Watch app is a companion — you can't create events or RSVP from the Watch. It's designed for quick glances and notification triage. All actions happen on the iPhone.

---

## Quick Reference Cards

### Social Pullup at a Glance

| Tab | What it does | Key actions |
|---|---|---|
| **Home** | Your personalized dashboard | View upcoming events/meets, check notifications, browse friends activity, see Buzz |
| **Discover** | Find things to do | Browse local events, filter by category, explore vendors, search Ticketmaster/SeatGeek |
| **Pull Up** (center) | Create a new event | Set title/date/location, choose category, enable promotion, add potluck/itinerary |
| **1on1** | Private meets | Create In Person/Video/Phone meets, chat, share items, suggest plans |
| **Profile** | Your account | Edit profile, manage interests, subscription, settings, event history |

### Event Detail Tabs

| Tab | What it does | Who can use it |
|---|---|---|
| **Details** | Event info, RSVP, dress code, playlist | Everyone |
| **Itinerary** | Timeline of plans/activities | Host adds; guests suggest (if enabled) |
| **Feed** | Group chat, polls, pinned messages | All attendees |
| **Guests** | Attendee list with RSVP status | Everyone (host can manage) |
| **Potluck** | Items to bring, claim/unclaim | Everyone (host adds items) |
| **Photos** | Event photo gallery | Tier-gated upload; everyone can view |

### Meet Features

| Feature | What it does |
|---|---|
| **Chat** | Private 1-on-1 messaging with emoji reactions |
| **Shared Items** | Photos, locations, contacts, files, payments — all in one panel |
| **Plans** | Suggest meeting spots, confirm/decline |
| **Meeting Types** | In Person (location), Video (link), Phone (number) |
| **Invite Code** | Shareable code to join a meet |
| **Nudge** | Remind pending invitee (with cooldown) |

---

## Common Mistakes & Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Can't find an event I created | Event is Private and you're looking on Discover | Private events only appear on your Home tab and via direct invite. Check Home → Upcoming. |
| Photos won't upload | On Free tier (0 photos allowed) | Upgrade to Social ($1.99) for 5 photos or Pro ($4.99) for 25. |
| Location not loading on Discover | Location Services disabled | Go to iPhone Settings → Social Pullup → Location → "While Using the App" |
| QR check-in code won't scan | Camera permission denied | Go to iPhone Settings → Social Pullup → Camera → enable |
| Notifications not appearing | Push notifications disabled | Go to iPhone Settings → Social Pullup → Notifications → enable. Also check in-app: Profile → Notifications. |
| Meet shows "Pending" forever | Invitee hasn't accepted yet | Tap **Nudge** to send a reminder. Or verify the invitee has the app installed. |
| AI description doesn't generate | API key not configured or network issue | Try again on Wi-Fi. If it persists, report as a TestFlight bug. |
| Promoted event not showing in Buzz | Promotion window hasn't started or no Business tier | Check that the promotion window covers today's date. Business tier required for extended promotion. |
| Friends Activity is empty | No friends added or friends haven't used the app | Add friends: Profile → Friends → invite via link or search by username. |
| Event vanished from Home | Auto-hide setting triggered | Profile → Settings → Auto Hide. Change from 12h/24h to "Disable" to keep past events visible longer. |

---

## Glossary

| Term | Meaning |
|---|---|
| **Pull Up** | A social event created in the app. Can be public (discoverable) or private (invite-only). |
| **RSVP** | Your response to an event: Going, Maybe, or Can't Make It. |
| **1on1 Meet** | A private, person-to-person coordination space with chat, shared items, and plans. |
| **Buzz** | Promoted events and venues in your area, shown on the Home tab. Powered by Business tier promotions. |
| **Potluck** | A coordination tool for events where guests bring items. Categories: Food, Drinks, Supplies, Other. |
| **Itinerary** | A timeline of plans/activities for an event. Host-added or guest-suggested (if enabled). |
| **Promotion** | Boosting an event's visibility beyond your friend circle. Requires toggling "Promote to Area" during event creation. |
| **Verified Badge** | A checkmark on Business tier profiles, confirming the account represents a real business. |
| **Invite Code** | A shareable code that lets someone join a meet without needing your username. |
| **For You** | A personalized feed on the Home tab, powered by your selected interests and browsing behavior. |
| **Discover** | The tab for finding events, venues, and local happenings. Aggregates Pull Ups, Ticketmaster, SeatGeek, and nearby vendors. |
| **Host Dashboard** | The host-only control panel showing RSVP counts, check-in progress, and potluck status. |
| **Highlights** | Badges on promoted events: DJ, Free Food, Open Bar, Parking, 21+, etc. |
| **Vibe Tags** | Mood descriptors on promoted events: Chill, Hype, Networking, Date Night, etc. |
| **Sandbox Purchase** | A TestFlight-mode in-app purchase that doesn't charge real money. Used to test subscription features. |
| **Deep Link** | A `socialpullup://` URL that opens a specific screen in the app (event, meet, profile). |

---

## Feedback

After completing this workshop, please share:
1. What worked well?
2. What was confusing or hard to find?
3. What feature would you use most in daily life?
4. What's missing that you wish the app had?

Send feedback to Kevin Scott Sr at iMiraiMage LLC or submit via the **Contact Us** option in Profile → Settings.

---

*Workshop created for the Social Pullup TestFlight pilot program.*
*Social Pullup — Pull Up. Link Up. Show Up.*
