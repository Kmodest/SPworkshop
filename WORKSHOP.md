# LTAD Coach Tools — Self-Guided Workshop

## Welcome

This workshop walks you through the three LTAD coaching apps — **SplitPro**, **StridePro**, and **HurdlePro** — using realistic athlete scenarios. By the end, you'll be confident setting up athletes, planning practices, interpreting outputs, and using the results trackside.

**Format:** Self-guided. Work through each part at your own pace on your phone or laptop. Each scenario tells you exactly what to tap and what to look for.

**Time:** ~60–90 minutes for the full workshop. Each part can stand alone if you're short on time.

**Apps:**
- SplitPro: https://splitpro-prototype.pages.dev/
- StridePro: https://stridepro-prototype.pages.dev/
- HurdlePro: https://hurdlepro-prototype.pages.dev/

---

## Meet the Athletes

You'll use these six athletes throughout the workshop. They span ages 11–21, both genders, different events and skill levels. **Add all six to each app's roster now** — the workshop will reference them by name.

| Name | Age | Sex | School / Team | Grad Year | DOB | Height | Trochanter | 100m PR | 30m Fly | Lead Leg | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Maya** | 10 | F | Roadrunners TC | 2034 | 2015-11-01 | 4'8" | 70 cm | — | — | Right | First year in track. Loves sprints. |
| **Jordan** | 13 | M | Lincoln MS | 2031 | 2013-06-20 | 5'4" | 80 cm | 13.20 | 4.10 | Left | Tall for his age. Fast but raw. |
| **Sofia** | 15 | F | Mt Pleasant HS | 2029 | 2011-08-05 | 5'5" | 84 cm | 12.80 | 3.85 | Right | 100mH PR: 15.40. First year hurdling. |
| **Marcus** | 16 | M | Valley HS | 2028 | 2010-01-15 | 5'10" | 90 cm | 11.60 | 3.65 | Right | 110mH PR: 15.80. 300mH: 42.50. Strong trail leg. |
| **Aaliyah** | 18 | F | State University | 2026 | 2007-10-01 | 5'7" | 87 cm | 12.10 | 3.60 | Left | 100mH PR: 13.60. NCAA D2 freshman. |
| **Tyler** | 21 | M | State University | 2025 | 2005-09-10 | 6'1" | 95 cm | 10.80 | 3.40 | Right | 110mH PR: 14.10. 400mH: 53.50. Senior, team captain. |

### How to add each athlete

1. Open the app → **Roster** tab (or "Athletes" in SplitPro)
2. Tap **+ Add Athlete**
3. Enter: Name, DOB, Sex
4. Fill in **Affiliation**: School / Team, Graduation Year
5. Fill in **Measurements**: Height (feet + inches), Trochanter Length (cm)
6. Fill in **PRs**: 100m PR, 30m Fly, and any event-specific PRs
7. Add **Notes** (from the table above)
8. Tap **Create Athlete**

Repeat for all six athletes. This takes ~10 minutes but pays off for every scenario that follows.

> **Checkpoint:** After adding all six, your roster should show six cards. Maya and Jordan should show a school/team name below their age line. Sofia and Marcus should show their hurdle PRs on the summary line.

![HurdlePro roster with all six workshop athletes](screenshots/hurdlepro/roster.png)

---

## Part 1: Understanding Your Athletes (10 min)

### Scenario 1.1: What stage is Maya at?

Maya is 11 years old. Before you plan ANY training for her, you need to know what's developmentally appropriate.

1. Tap **Maya** in the roster
2. Look at the **Developmental Snapshot** card at the top

**What you should see:**
- **CS4L Stage: Learn to Train** — Maya is in the "golden age" for motor skill acquisition
- **PHV Status: Pre-PHV** — she hasn't hit her growth spurt yet
- **Active Windows:** Skill, Leg Power, Arm Power — the capacities that respond best to training right now
- **Opening Soon:** Speed 2, Stamina, Strength — all three open in the next 1–2 years as she approaches PHV
- **Closed:** Speed 1 — this window (ages 6–8) has already passed

![Maya's profile showing Learn to Train stage and Pre-PHV](screenshots/hurdlepro/maya-profile.png)

**What this means for coaching Maya:**
- Motor skill acquisition is the priority — this is the "golden age" for learning technique
- Leg and arm power are trainable right now (10–12 and 10–13 windows)
- Short sprints are fine, but the Speed 1 window (short <5s speed) is already closed — Speed 2 (longer 5–20s sprints) will be the next major speed opportunity
- Hurdle introduction with banana hurdles / 18–24" heights is OK
- Full race-spec hurdles (33") are NOT appropriate — the app will show a yellow or red warning if you try

> **Note on ages:** if you run this workshop later and Maya's DOB makes her older than ~11, she'll have advanced to "Train to Train" and her active windows will shift to Speed 2, Stamina, and Power. The app computes stage and windows from the DOB in real time, so your output may differ from this scenario depending on when you run it.

### Scenario 1.2: Compare Maya vs. Aaliyah — how development shapes training

These two athletes are at completely different developmental stages. Let's see the contrast.

1. Go back to the roster (← Back)
2. Tap the **checkbox** next to Maya
3. Tap the **checkbox** next to Aaliyah
4. Tap **Compare 2 Athletes**

**What you should see:**
- **LTAD Stage:** Maya = "Learn to Train" vs. Aaliyah = "Train to Win"
- **PHV Phase:** Maya = "Pre-PHV" vs. Aaliyah = "Mature (post-development)"
- **100m PR:** Maya = "—" (no data yet) vs. Aaliyah = "12.10s"
- **Hurdle PR:** Maya = "—" vs. Aaliyah = "13.60s (100mH)"
- **Performance Level:** Aaliyah shows "Intermediate (+1.50s)" — her 100mH is 1.50s slower than her 100m flat, which puts her in the intermediate range (the app classifies delta ≤1.6 as intermediate)

![2-athlete comparison view (Maya vs Aaliyah)](screenshots/hurdlepro/compare-2.png)

**Teaching moment:** The same hurdle drill at the same height and spacing would be appropriate for Aaliyah but potentially harmful for Maya. The app's LTAD gates prevent this mistake — try it in Part 4.

### Scenario 1.3: Compare all four high-school and college athletes

1. Go back to the roster
2. Select Sofia, Marcus, Aaliyah, and Tyler (4 checkboxes)
3. Tap **Compare 4 Athletes**

**What you should see:**
A dense grid showing how performance scales with development:
- Sofia (developing, +2.60) → Marcus (developing, +4.20 for 110mH) → Aaliyah (intermediate, +1.50) → Tyler (developing, +3.30 for 110mH)

![4-athlete comparison showing the performance spectrum](screenshots/hurdlepro/compare-4.png)

**Coaching takeaway:** The performance level classification tells you whether an athlete's hurdle time is limited by flat speed or by technique. Sofia at +2.60 is developing — she'll improve most from getting faster in the flat AND learning hurdle rhythm. Aaliyah at +1.50 is intermediate — her technique is cleaner, so her gains now come mostly from sprint speed.

**A caveat about the classification for 110mH:** The app uses a single delta threshold (≤1.1 elite, ≤1.6 intermediate, else developing) calibrated for women's 100mH. Men's 110mH has inherently larger deltas because of the taller hurdles (39"/42" vs 33"). Tyler's +3.30 classifies as "developing" in the app, but his 14.10 is objectively an elite time for men's 110mH — the world record is 12.80. Read Tyler's classification as "developing relative to the 100mH-calibrated threshold" rather than "developing as a hurdler." This is a known limitation of the model that may get event-aware thresholds in a future version.

---

## Part 2: SplitPro — Race Planning (15 min)

Open **SplitPro**: https://splitpro-prototype.pages.dev/

### Scenario 2.1: Plan Marcus's 400m race

Marcus runs a 400m alongside his hurdle events. His coach wants to know what splits to target for a 52.0 goal.

1. Go to the **400m** tab
2. Enter **52.0** as the goal time
3. Set strategy to **Even Split**

**What you should see:**
- 8 segments (50m each) with times, elapsed, and velocity
- **The first 50 (0–50m) is the SLOWEST** — not the fastest. Marcus starts from blocks and spends that segment accelerating from zero
- **50–100m is the FASTEST** — that's where he reaches max velocity
- The 200m split should be approximately 26.0s
- Segments 5–8 show gradual deceleration as fatigue sets in

![Marcus's 52.0 even-split 400m plan](screenshots/splitpro/400m-plan.png)

4. Now switch to **Positive Split**

**What changes:**
- First 200m gets slightly faster (l1 ratio shifts)
- The 200m differential changes (first half faster than second)
- But notice: **the first 50 is STILL not the fastest!** Even in a positive split, the block-start acceleration phase makes 0–50 the slowest segment. This is physics, not strategy.

**Key insight:** *"The first 50 should never be the fastest 50 because you need to factor in a block start. The back stretch will always be the fastest."*

### Scenario 2.2: Project Sofia's sprint times from her 30m fly

Sofia's 30m fly time is 3.85s. What can she project at 100m from that measured max-velocity proxy?

1. Go to the **100m** tab
2. From the **Athlete (Optional)** dropdown, select **Sofia**. Her saved 30m fly and 100m PR will auto-prefill
3. Set **Input Mode** to **30m Fly** (the toggle under the athlete dropdown — the other option is Goal Time). If Sofia didn't auto-prefill, enter **3.85** in the 30m Fly field
4. Leave **Race Strategy** on **Balanced** (default)
5. Tap **Calculate**

**What you should see (LSI Projections from 30m Fly card):**
- 30 Block: ~4.95s (fly30 + 1.10s block-start penalty)
- 60 Block: ~8.80s (30 Block + 30 Fly)
- 80 Block: ~11.37s
- 60 Dash: ~6.70s
- Max velocity: ~7.79 m/s

> **Note:** 100m fly-mode projects block/dash times from the measured fly, not a 200m estimate. For a 200m plan, use the **200m** tab with a goal time.

![Sofia's 100m projections from her 3.85 fly30](screenshots/splitpro/100m-fly-projection.png)

### Scenario 2.3: Time a 30m fly with the built-in timer

Let's use the Sprint Timer to capture a 30m fly time (simulated — you'll tap at random for practice).

1. Tap **Jordan** on the roster
2. Find the **Sprint Timer** card
3. Set mode to **30m Fly**
4. Tap **TAP TO START** (simulating gun)
5. Wait ~4 seconds, then tap **TAP TO STOP**
6. You'll see the elapsed time. Tap **Save to Jordan** to store it

![Sprint Timer with Jordan's 30m Fly capture](screenshots/splitpro/sprint-timer.png)

**What happens:** Jordan's profile now shows the fly30 value you just saved. Other screens that use fly30 (like sprint projections) will auto-fill from this.

---

## Part 3: StridePro — Sprint Mechanics (15 min)

Open **StridePro**: https://stridepro-prototype.pages.dev/

### Scenario 3.1: Set blocks for Tyler

Tyler is a 6'1" senior with a 95cm trochanter. Let's set his block positions.

1. Go to the **Blocks** tab
2. Select **Tyler** from the athlete dropdown (or enter trochanter = 95 manually)

**What you should see:**
- **Front Block: 53.2 cm** from the line (0.56 × 95 = 53.2)
- **Back Block: 93.1 cm** from the line (0.98 × 95 = 93.1)
- **Spacing: 39.9 cm** between blocks (0.42 × 95)

![Tyler's block geometry from 95cm trochanter](screenshots/stridepro/block-geometry.png)

3. Now select **Jordan** (80cm trochanter)

**Notice the difference:**
- Jordan's front block: 44.8 cm
- Tyler's front block: 53.2 cm
- That's ~8cm difference — significant when you're coaching side by side

**Teaching moment:** Every athlete gets different block positions because every athlete has different levers. The trochanter measurement takes the guesswork out of "where do I put the blocks?"

### Scenario 3.2: Set up a wicket drill for Sofia

Sofia runs 12.80 in the 100m. Let's generate a max-velocity wicket layout for practice.

1. Go to the **Wickets** tab
2. Select **Sofia** or enter 100m time = **12.80**
3. Tap **CALCULATE LAYOUT**

**What you should see:**
- Preset matched: **12.80-A · Intermediate**
- The "STEP DOWN, NOT OVER" banner at the top — the core philosophy
- Run-in tape marks (7 marks from start to W1)
- Wicket positions W1–W22 with absolute positions from start

![Sofia's wicket layout with preset info and step-down banner](screenshots/stridepro/wicket-layout.png)

4. Toggle to **Metric** to see positions in meters

**Key point:** Read the Coach Science card on "The run-in — why precision matters." Without precisely taped strides, the athlete arrives at W1 wrong. The run-in is NOT optional.

### Scenario 3.3: Check LTAD appropriateness for Maya

Can Maya do wicket drills?

1. Select **Maya** from the athlete dropdown on the Wickets tab
2. Enter her approximate 100m time (estimate ~16.0 for an 11-year-old)

**What you should see:**
- A **yellow LTAD Stage Check banner**: *"Wicket drills can be introduced at Learn to Train with reduced wicket counts (8–10) and easier presets. Prioritize rhythm over speed."*

![Maya's LTAD warning on the wickets screen](screenshots/stridepro/maya-ltad-warning.png)

**Teaching moment:** The app doesn't block you — it warns you. Maya CAN do wickets, but keep them short (8–10 wickets, not 22), use the slowest preset, and focus on rhythm, not speed. The yellow banner gives exactly this guidance.

---

### Scenario 3.4: Explore the Speed Science section

Both SplitPro and StridePro now have a **Speed Science** section on the Science tab — the principles behind every calculator in the app.

1. Go to the **Science** tab in **StridePro** (or SplitPro — same content)
2. The default section is now **Speed Science** (not LTAD Stages)
3. Tap through the expandable cards:

**Cards to read (in order):**
- **Speed is the coup de grâce** — speed as the determining value
- **Speed first, endurance second** — why max velocity must come before endurance training
- **The 2% improvement** — 12.0 → 11.76 = 7.9 inches per second, winning the race vs 15th place
- **Elite 100m splits** — Bolt's 9.58 WR broken into 10m segments (peak at 60-70m)
- **Triple extension** — ankle/knee/hip chain, 45-degree ideal acceleration angle
- **Block exit — Bottom to Top** — set position checkpoints, Pressure-Position-Power
- **Hips are the engine** — Tony Veney's analogy, low heel recovery

![Speed Science section with expanded cards](screenshots/stridepro/speed-science.png)

**Teaching moment:** The Bolt split data shows that the first 10m (1.89s) takes more than TWICE as long as the fastest 10m (0.81s at 60-70m). This is the same physics behind the 400m model fix — the first 50 of any block race is NEVER the fastest because you start from zero. Open the 400m tab in SplitPro after reading this card and you'll see the acceleration shape matches.

### Scenario 3.5: Check the block coaching cues

All three apps now have enhanced block coaching cues with specific position checkpoints.

1. Go to the **Blocks** tab in any app (StridePro, SplitPro, or HurdlePro)
2. Enter a trochanter length and scroll to the **Coaching Cues** section
3. Look for the new cues:
   - **Marks** — "On your marks" position checkpoints (shoulders, shins, head, hips, back thigh)
   - **Set** — "Set" position checkpoints with the triangle stability concept
   - **Exit** — Block exit "Bottom to Top" with low heel recovery
   
![Block coaching cues: Marks, Set, and Exit](screenshots/stridepro/block-coaching-cues.png)

**Teaching moment:** The triangle formed by the hands and feet in the set position is the most stable geometric shape. If an athlete feels wobbly in the set position, their triangle is broken — hands too far forward, feet too narrow, or weight not centered. Fix the triangle before trying to fix the exit.

---

## Part 4: HurdlePro — Hurdle Training (25 min)

Open **HurdlePro**: https://hurdlepro-prototype.pages.dev/

> **How HurdlePro remembers the athlete:** unlike SplitPro and StridePro (which have per-screen athlete dropdowns), HurdlePro sets an **active athlete** at the app level. You pick them on the **Roster** tab by tapping their card — this opens their profile and makes them active. Then when you switch to Blocks, Layout, or TD, that athlete's data (trochanter, PRs) auto-fills. If you skip the roster step, the screens still work — they just won't prefill. Each scenario below includes the roster-tap step so you don't miss it.

### Scenario 4.1: Select the right event for each athlete

Different athletes race different hurdle events. Let's set each one up.

1. Go to the **Event** tab
2. For Maya (11F): select **Girls 80mH (Midget 10–11)** — 8 hurdles, 30", H1 at 12m
3. For Jordan (13M): select **Boys 100mH (Youth 13–14, 33")** — 10 hurdles, H1 at 13m
4. For Sofia (15F): select **Women's 100mH (HS)** — 10 hurdles, 33", H1 at 13m
5. For Marcus (16M): select **Boys 110mH (HS)** — 10 hurdles, 39", H1 at 13.72m
6. For Aaliyah (18F): select **Women's 100mH (NCAA)** — same specs as HS, just the governing body
7. For Tyler (21M): select **Men's 110mH (NCAA)** — 10 hurdles, 42", H1 at 13.72m

![Event selection showing the current event callout card](screenshots/hurdlepro/event-selection.png)

**Notice:** Women's 100mH for HS and NCAA have identical race specs (33", 13m, 8.5m). The difference is the competition level, not the physical layout.

### Scenario 4.2: Set blocks and tape the approach for Sofia

1. Go to the **Roster** tab and tap **Sofia** to make her the active athlete
2. Go to the **Event** tab and select **Women's 100mH HS**
3. Go to the **Blocks** tab

**What you should see:**
- Block settings from Sofia's 84cm trochanter: front ~47cm, back ~82cm
- **8-step (women)** auto-selected — tape marks: 0.60, 1.65, 2.95, 4.40, 5.95, 7.60, 9.35, 11.05
- Takeoff at 11.05m, H1 at 13.00m, gap = 1.95m (Curtis Taylor rule: ~2.0m)

![Sofia's block geometry and 8-step approach tape marks](screenshots/hurdlepro/sofia-blocks.png)

4. Now go back to the **Roster**, tap **Marcus**, then go to the **Event** tab and select **Boys 110mH HS**. Return to the **Blocks** tab

**What changes:**
- The approach auto-switches to **8-step (men)** — marks shift to: 0.60, 1.70, 3.05, 4.55, 6.20, 8.00, 9.90, 11.70
- Takeoff at 11.70m, H1 at 13.72m — different from Sofia's because men's H1 is 72cm further

**Key point:** Never confuse the women's and men's approach patterns. They target different H1 positions. The app auto-selects the right one based on the event.

### Scenario 4.3: Set blocks for Maya (youth 80mH)

1. Go to the **Roster** tab and tap **Maya** to make her the active athlete
2. Go to the **Event** tab and select **Girls 80mH Midget**
3. Go to the **Blocks** tab

**What you should see:**
- Block geometry from Maya's 72cm trochanter: front ~40cm, back ~71cm
- **8-step (youth)** auto-selected — a scaled pattern targeting H1 at 12m
- An **orange "Derived Pattern" warning**: *"This approach is scaled from the women's 8-step pattern... Tape these marks as a starting point, then adjust."*

![Maya's youth approach with the derived-pattern warning](screenshots/hurdlepro/maya-blocks.png)

**Teaching moment:** There's no published 8-step pattern for youth 80mH. The app derives one by scaling the women's pattern down to 12m with a 1.80m takeoff gap (smaller than adult's 1.95m because young hurdlers have shorter strides). The warning tells you to verify trackside — tape the marks, film a rep, adjust ±10cm per stride.

### Scenario 4.4: Plan a discounted practice for Sofia

Sofia is still learning hurdle rhythm. Full race spec (8.5m between hurdles at 33") is too aggressive for training.

1. Go to the **Roster** tab and tap **Sofia** to make her the active athlete
2. Go to the **Event** tab and select **Women's 100mH HS**
3. Go to the **Layout** tab
4. Set mode to **Preset**
5. Select **W1 — Foundation**

**What you should see:**
- H1 shortened to 12.40m (race spec is 13m)
- Between-hurdle spacings: 7.85–8.10m (race spec is 8.50m)
- A complete table of tape marks from Start to Finish
- The spacing is 5–8% shorter than race — easier to 3-step through

![Sofia's W1 preset layout with reduced spacing](screenshots/hurdlepro/sofia-preset-layout.png)

6. Now select **W2 — Development**, then **W3 — Race Modeling**

**Watch the spacings increase** as you progress through the presets. This is the training progression from your HURDLES deck:
- **W1:** early season, rhythm building
- **W2:** near race pace
- **W3:** full race rhythm with one tight section
- **W4 variants:** speed hurdling (tighter than race to force cadence)

7. Now try **Custom** mode — enter 7.40 for spacing (Curtis Taylor's 13% reduction)

![Custom layout at 7.40m between-hurdle spacing](screenshots/hurdlepro/custom-layout.png)

### Scenario 4.5: Plan TD times for Aaliyah's 100mH

Aaliyah's PR is 13.60. Her coach wants per-hurdle touchdown times to use during practice reps.

1. Go to the **Roster** tab and tap **Aaliyah** to make her the active athlete
2. Go to the **Event** tab and select **Women's 100mH NCAA**
3. Go to the **TD** tab
4. Aaliyah's 100mH PR (13.60) should auto-fill as the target time

**What you should see:**
- Touchdown times for H1 through H10 + finish
- H1 at ~2.78s
- Inter-hurdle splits around 1.04–1.13s — getting slightly slower as the race progresses
- Velocity column showing m/s per segment

![Aaliyah's 13.60 TD time table with splits and velocities](screenshots/hurdlepro/td-times-13.60.png)

5. Now look at the **Performance prediction** card above (from her 100m PR of 12.10)

**What you should see:**
- **Developing:** 14.10s
- **Intermediate:** 13.60s
- **Elite:** 13.10s
- Tap **Elite** to set 13.10 as the target — this is what Aaliyah could run if her technique reaches elite level

**Observe how the TD times change.** Every hurdle split gets tighter. Over 10 hurdles, that's the 0.50s improvement she'd need.

![Aaliyah's TD times at 13.10 elite target showing tighter splits](screenshots/hurdlepro/td-times-13.10.png)

**Key insight:** Read the Coach Science card on "Flight time vs ground time." Aaliyah's flight time over each hurdle is ~0.30–0.32s regardless of whether she runs 13.60 or 13.10. **The improvement comes from faster ground time between hurdles** — not from getting faster over the hurdle itself.

### Scenario 4.6: Long hurdles — Marcus's 300mH

Marcus races the 300mH. Let's see how the app handles this event.

1. Go to the **Roster** tab and tap **Marcus** to make him the active athlete
2. Go to the **Event** tab and select **Boys 300mH (HS)** — 8 hurdles, 36", H1 at 45m
3. Go to the **Blocks** tab

**What you should see:**
- Block geometry (same trochanter math — event-independent)
- **No 8-step approach pattern.** Instead, a "Long Hurdles Approach" card explaining that 300mH uses a flat-out sprint to H1, not a tape-marked pattern
- Estimated ~21 strides to H1 (from his 90cm trochanter)
- A Coach Science card explaining that the real coaching layer for long hurdles is the stride count BETWEEN hurdles (17–21 strides per 35m gap), which is a v0.2 feature

![Marcus's 300mH blocks screen showing the long-hurdle approach](screenshots/hurdlepro/marcus-300mh-blocks.png)

4. Now go to the **TD** tab and enter Marcus's 300mH time of 42.50

**What you should see:**
- 8 hurdle touchdown times (not 10 — 300mH has 8 hurdles)
- H1 at ~6.75s (it takes longer to reach H1 because it's at 45m)
- Inter-hurdle splits of 4.5–5.2s (much longer than 100mH because each gap is 35m)
- Run-in (H8 → finish): ~2.06s

![Marcus's 42.50 300mH TD time table](screenshots/hurdlepro/marcus-300mh-td.png)

---

## Part 5: Putting It Together (15 min)

### Scenario 5.1: Design a Tuesday hurdle practice for Sofia

**Situation:** It's early season. Sofia is a first-year hurdler running 15.40. She needs rhythm work, not race-speed work.

**Using HurdlePro:**
1. **Roster tab:** Tap **Sofia** to make her active
2. **Event tab:** Women's 100mH HS ✓
3. **Blocks tab:** Set blocks at 47/82cm, tape the 8-step approach from Start to H1
4. **Layout tab:** Select **W1 — Foundation** preset. Tape marks for 8 hurdles at reduced spacing (7.85–8.10m). Use **24" hurdles** (tap 24" on the height ladder) — not the full 33" race height
5. **TD tab:** Enter 15.40 as target → see per-hurdle splits. In practice, time Sofia through H1 → H5 and compare to the target splits. If she's consistently 0.1s slow per hurdle, the spacing is too tight.

**Practice plan:**
- Warm-up with walking walkovers + lead leg drills
- 4 × 8-step approach drills (no hurdles, just tape marks, building acceleration pattern)
- 3 × 5-hurdle runs at W1 spacing, 24" height
- Time H1 touchdown with the Sprint Timer
- Cool down with 3-stride cadence drills

### Scenario 5.2: Design a Thursday practice for Tyler (competitive phase)

**Situation:** Late season. Tyler is running 14.10 in the 110mH and has a conference meet Saturday.

**Using HurdlePro:**
1. **Roster tab:** Tap **Tyler** to make him active
2. **Event tab:** Men's 110mH NCAA ✓ (42" hurdles)
3. **Blocks tab:** Set blocks at 53/93cm, men's 8-step approach marks already taped
4. **Layout tab:** Select **Race Spec** — full 9.14m spacing at 42". This is race modeling.
5. **TD tab:** Enter 13.80 as goal time (his target for conference). The splits show every hurdle ~0.01s faster than his current 14.10 shape.

**Practice plan (from the HURDLES deck, "Competitive 3.5 units"):**
- 4 × acceleration runs to H1 (blocks, full effort)
- 4 × 6h isolation runs (lead leg and trail leg alternating)
- 3 × 6h speed hurdling at W4 spacing (8.0/30" — 3" below race height, slightly reduced spacing)
- 6 × speed bounds
- Race modeling: 1 × full 10h at race spec, timed at every hurdle

### Scenario 5.3: Compare four athletes — who needs what?

1. Go to the roster and select Sofia, Marcus, Aaliyah, Tyler
2. Open the comparison view

**Read the performance levels:**
- Sofia: developing (+2.60) — needs flat speed AND technique
- Marcus: developing (+4.20 for 110mH) — the large delta shows significant technique opportunity (110mH delta is inherently larger than 100mH due to taller hurdles)
- Aaliyah: intermediate (+1.50) — technique is cleaner, gains now come from speed
- Tyler: elite (+3.30 for 110mH) — polish and race-specific refinement only

**Coaching decisions based on this data:**
- Sofia's practices should be 50% sprint development, 50% hurdle technique
- Marcus needs aggressive technique work (trail leg, rhythm) — his speed is ahead of his hurdling
- Aaliyah should focus on sprint speed — her technique is decent but her flat speed caps her
- Tyler is maintaining — small technique refinements, race modeling, taper for peak meets

![4-athlete comparison with performance levels](screenshots/hurdlepro/compare-4.png)

---

## Quick Reference Cards

### SplitPro at a Glance

| Tab | What it does | Key input |
|---|---|---|
| Athletes | Manage athlete roster + Sprint Timer | Name, DOB, sex, PRs |
| 100m | Sprint projection from 30m fly | 30m fly time |
| 200m | 200m race plan (curve/straight) | Goal 200m time |
| 400m | 400m race plan (8 × 50m segments) | Goal 400m time + strategy |
| 800m | 800m race plan (split calculator) | Goal 800m time |
| 1500m / Mile | Middle distance splits | Goal time |
| Blocks | Block geometry from trochanter | Trochanter (cm) |
| Science | LTAD stages + windows reference | — |

### StridePro at a Glance

| Tab | What it does | Key input |
|---|---|---|
| Roster | Athlete profiles + Sprint Timer | Name, DOB, sex, trochanter, PRs |
| Blocks | Block geometry + stride pattern (100m) | Trochanter (cm) |
| Wickets | Max velocity wicket drill layout | 100m time |
| Science | LTAD stages + windows + evidence | — |

### HurdlePro at a Glance

| Tab | What it does | Key input |
|---|---|---|
| Roster | Athlete profiles + Sprint Timer + Compare | Name, DOB, sex, hurdle PRs |
| Event | Select the race (drives all other tabs) | — |
| Blocks | Block geometry + approach pattern to H1 | Trochanter (cm) |
| Layout | Hurdle positions (race/preset/custom) | Event + mode |
| TD | Touchdown time planner per hurdle | Target race time |
| Science | Philosophy, Mechanics, LTAD | — |

---

## Common Mistakes & Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Wicket spacing doesn't look right | 100m PR is wrong or athlete was matched to wrong preset | Double-check the 100m time. If between presets, always start with the slower/easier one. |
| Block positions seem too close / too far | Trochanter measured wrong | Re-measure: greater trochanter (bony bump) straight down to floor, standing barefoot, rigid stick not tape |
| TD times look like 100mH when I selected 300mH | Old target time still in the input from a previous event | Switch events → the target time should reset automatically. If not, clear it and type the correct 300mH time. |
| LTAD gate shows red/yellow unexpectedly | Athlete's DOB is wrong or sex is wrong | Check the athlete profile — a 1-year DOB error can shift the LTAD stage |
| Stride rate at max velocity isn't showing | No 30m fly time on the profile | Time a 30m fly with the Sprint Timer and save it to the athlete |
| Approach pattern says "Derived" with orange warning | Event has no published pattern (e.g., youth 80mH) | Expected behavior — the app scales the nearest known pattern. Tape as starting point and adjust from video |
| First 50 of 400m plan looks unrealistically fast | Using an old version of the app before the fix | Hard-refresh the browser (Cmd+Shift+R or Ctrl+Shift+R) to load the latest deployment |

---

## Glossary

| Term | Meaning |
|---|---|
| **Trochanter** | The bony bump at the top of the femur, on the outside of the hip. Measured from there straight down to the floor while standing barefoot. Drives block geometry. |
| **PHV** | Peak Height Velocity — the growth spurt. Pre-PHV = before the spurt. Circa-PHV = during. Post-PHV = after. Mature = well past (5+ years). |
| **LTAD** | Long-Term Athlete Development. The CS4L framework with 6 stages from Active Start (age 0–6) to Train to Win (18+). |
| **Trainability Window** | An age range where a specific physical capacity (speed, strength, stamina) responds most strongly to training. Missing a window doesn't prevent development — it just takes more effort for less return. |
| **Fly30 / 30m Fly** | A timed 30m sprint at full speed with a running start (not from blocks). Measures max velocity. |
| **Touchdown Time (TD)** | The moment the lead foot hits the ground after clearing a hurdle. Measured cumulatively from the gun. |
| **Run Unit (RU)** | The inter-hurdle time — from lead-leg touchdown past one hurdle to trail-leg toe-off before the next. Elite: 0.98–1.07s. Developing: 1.10–1.20s. |
| **Flight Time** | Airborne time over a hurdle. Nearly constant regardless of skill: ~0.30–0.34s. Not where races are won. |
| **Performance Level** | Hurdle time minus 100m PR. Developing = +2.0s. Intermediate = +1.5s. Elite = +1.0s. Tells you whether the athlete is limited by flat speed or technique. |
| **Discounting** | Reducing hurdle height and/or spacing for training. The 13% rule (Curtis Taylor): start at 7.40m women / 8.00m men. |
| **W1/W2/W3/W4** | Named training-phase spacing presets from the HURDLES deck. W1 = foundation (early season), W4 = speed hurdling (pre-competition). |
| **Contrast Training** | Running two parallel lanes at different specs (e.g., 18" vs 21", 7.75m vs 8.00m spacing) to teach the athlete to distinguish rhythm at different intensities. |

---

## Feedback

After completing this workshop, please share:
1. What worked well?
2. What was confusing?
3. What feature would you use most in daily practice?
4. What's missing that you wish the apps had?

Send feedback to Alexander Hill or open an issue on the project GitHub repos.

---

*Workshop created for the LTAD Coach Tools pilot program.*
*SplitPro · StridePro · HurdlePro — Learning Speed Intelligently*
