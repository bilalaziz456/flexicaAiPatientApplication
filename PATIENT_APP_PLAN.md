# Flexica AI — Patient Mobile Application Plan

> Status: Draft v0.1 — 2026-12-06
> Goal: A patient-facing mobile app (Android + iOS) that connects to the existing Flexica clinic application, so patients can find clinics and doctors, book appointments, and see their medical records.

### Key links
| What | Where |
|---|---|
| **UI & UX design** (18 screens + tab bar, clickable prototype) | [FlexicaAI Patient App — UI & UX](https://claude.ai/artifact/RHVdMXHEcC1dKqQQJn6CBT) |
| **Design rules** the screens follow | [FlexicaAI Screen Rules](https://claude.ai/artifact/X2YCXgoJynz9CojnVatrNr) · source file `D:\flexicaai\docs\responsive-ui-rules.md` |
| Clinic application (backend + web) | `D:\flexicaai` |
| This plan | `D:\flexicaAiPatientApplication\PATIENT_APP_PLAN.md` |

---

## 1. Is it possible?

**Yes.** Everything requested is standard and doable. One condition matters more than the rest:

> The existing clinic application must expose (or be extended with) a **secure Patient API** that the mobile app calls. The mobile app should never connect to the clinic database directly.

```
┌──────────────────┐      HTTPS / JWT      ┌────────────────────────┐      ┌──────────────────┐
│ Patient Mobile App│ ───────────────────▶ │  Patient API (new layer)│ ───▶ │ Existing Clinic DB│
│ (Android / iOS)   │ ◀─────────────────── │  in clinic backend      │ ◀─── │ / Clinic App      │
└──────────────────┘                        └────────────────────────┘      └──────────────────┘
                                                     │
                                  Push (FCM/APNs) · Maps · Payments
```

---

## 2. Core Features (requested)

### 2.1 Login — Reverse WhatsApp verification (free)

The patient **sends** the code to us. Inbound WhatsApp messages are free, while sending an OTP costs about PKR 4.2 per message.

**Flow**
1. Patient enters their mobile number → `POST /auth/challenge` creates a challenge: code `LOGIN 4821-K9`, phone, device id, expires in 5 min.
2. The app shows **"Verify with WhatsApp"**, which opens `https://wa.me/<FLEXICA_NUMBER>?text=LOGIN%204821-K9`.
3. Patient taps **Send** in WhatsApp.
4. The Cloud API webhook receives the message. The server checks that:
   - the code exists, is unused and hasn't expired;
   - the sender's number (`from`, E.164) **equals** the phone entered in step 1;
   - the challenge belongs to the same device.
5. The challenge is marked verified. The app is polling `GET /auth/challenge/{id}` (or listening on SSE), sees it, and receives its tokens.
6. **No WhatsApp reply is sent** (it would be charged). The app shows the success screen itself.

**Which number:** **one central FlexicaAI WhatsApp number** for all logins. The patient doesn't need to know or pick a clinic to log in. *Optional:* also accept `LOGIN` codes sent to any clinic's own number (`clinics.whatsapp_display_number`). The existing inbound webhook already routes by display number, and these messages are free too.

**No fallback — WhatsApp only (decided 2026-12-06).** There is no SMS code and no reception QR (§2.7). A patient whose number at the clinic has no WhatsApp cannot sign in to the app; they still get care at the clinic as today. The fix is at the desk: reception changes the patient's phone to the number that has WhatsApp, and that number can then sign in. The sign-in screen says this.

**Entering the number (decided 2026-12-06)**
- The box has a fixed **+92** in front of it, so the patient types the rest. All of these are accepted and mean the same number: `3451234567`, `03451234567`, `0345 123 4567`, `0345-1234567`, a pasted `+923451234567`, `923451234567` or `00923451234567`.
- Everything is converted to **E.164** (`+923451234567`) before it is sent, with the clinic app's **own** rule — `toE164` / `isValidMobile` in `src/core/lib/phone.ts`, moved into a shared pure file both apps import, never copied. The clinic stores every number in E.164 and WhatsApp reports the sender as `923451234567`; if the two apps converted numbers differently, a patient would see "no profiles found" or fail sign-in.
- A Pakistani number must be a **mobile**: +92 3 and exactly 9 more digits. Too short, too long or a landline is refused in plain words, before anything is sent.
- **Shown back before the code is created:** "We'll verify **+92 345 1234567**" with *Change*, so a wrong digit is caught before WhatsApp opens.
- The server converts and checks again; the app's check is a convenience, not the guarantee.
- **GCC later:** the fixed +92 becomes a country picker (+971, +966 …). The same rule already handles other country codes.
- Note: the clinic app's own phone boxes (`PHONE_PATTERN`) do not accept the bare `3451234567` form; staff type the full number there. The patient app is deliberately more forgiving because it shows the +92 itself.

**After the first login**
- Patient sets a 4-digit PIN and/or turns on biometrics (fingerprint / Face ID). Later logins and new phones use the PIN, and verification is needed again only if they forget it.
- Long-lived refresh token (90 days, renewed while the app is used). Expected: about **one verification per patient per phone**.

**Abuse limits:** at most 3 challenges per phone per hour and 10 per device per day. Codes are single-use. Inbound messages that don't match any challenge are ignored.

### 2.2 Patients across multiple clinics

**How the clinic app stores patients today:** `patients` has a required `clinic_id`, so there is **one patient row per clinic**. The same person at two clinics exists twice, with a different MRN at each (e.g. `FA-100023` and `GS-000045`). `patients.phone` is E.164.

**Rule: the login belongs to the mobile number, not to a clinic.**
- `patient_accounts` is platform-wide, with one row per verified phone.
- After login, the server finds **all `patients` rows with that phone** (not deleted), **at clinics that have the patient app enabled**.

**"Who is this for?" screen, grouped by clinic:**
```
┌─ Smile Dental, Gulberg ───────────────┐
│  Ahmed Khan   · FA-100023              │
│  Sara Khan    · FA-100024              │
└────────────────────────────────────────┘
┌─ City Dental, DHA ────────────────────┐
│  Ahmed Khan   · GS-000045              │
└────────────────────────────────────────┘
[ + Add family member ]
```
- **Records stay with each clinic.** History shown for Smile Dental comes only from that clinic's row. Clinics never see each other's data.
- **Optional merged view ("These are both me"):** the patient can group rows into one *family member* in the app (`account_members` → `account_member_patients`). The app then shows one combined timeline with each entry labelled by clinic. **Nothing is merged in the clinics' databases.** This is purely app-side, and the patient is viewing their own data.
- Switch the active family member at any time from the header. Everything (history, prescriptions, bookings) is filtered by the selected member.

**Booking and patient rows**
| Situation | What happens |
|---|---|
| Member already has a row at the chosen clinic | That row is used. |
| Member has **no** row at the chosen clinic | The server creates a new `patients` row at that clinic (name, **age** worked out from the member's date of birth — §2.8, gender, phone), with source `mobile_app`. It first checks for an existing row at that clinic with **same phone + same name (normalized)** to avoid duplicates. Reception confirms the details at the first visit. |
| New family member added in the app | Kept as an app-side `account_member` until their first booking, when the clinic row is created. |

**Edge cases**
| Case | Handling |
|---|---|
| Clinic saved the number in another format | All phones normalized to E.164 (existing phone helpers/tests). |
| Clinic has not enabled the patient app | Its rows, doctors and records do not appear in the app. |
| **Reassigned number** (old SIM now owned by a stranger) | Before verification of a profile, show only the name and a masked MRN. Opening **medical records** for a profile the first time needs that patient's **MRN** (not the date of birth — §2.8). Reception can unlink a number from a patient. |
| Patient changes number | Reception updates `patients.phone`. The new number gains access and the old one loses it at its next token refresh. |
| Family shares one number | All rows with that phone appear. This is the expected case. |
| Patient's own records at a clinic they left | Visible while that clinic has the app enabled. The clinic decides. |

### 2.3 Find a clinic / doctor
Three ways to search:
1. **Nearby clinics** — uses GPS and shows a list and map, sorted by distance. Each clinic shows its distance, open/closed status, specialties and rating.
2. **Search doctor by name**.
3. **Search by specialization** — e.g. Dentist, Physiotherapist, Dermatologist, General Physician.

Filters: distance, specialization, gender of doctor, fee range, available today/tomorrow, language, rating.

**Search by specialty, and ratings in search (decided 2026-12-06)**
- **Where search looks: the patient's CITY, not a fixed radius** (owner, 2026-12-06). The city comes from where the phone is now and shows on every search screen ("Lahore ▾"), where the patient can change it. A patient in Karachi sees Karachi; Lahore clinics do not appear.
  | What the patient searches | What it shows |
  |---|---|
  | A specialty or a problem ("cardi", "chest pain"), or the Specialties tiles | That city only; nearest areas first under Recommended. Tile counts say "18 in Lahore". |
  | A doctor's or clinic's **name** | That city first, then **"In other cities"** with the city and distance ("Karachi · 1,030 km"), so a patient can find their own doctor while travelling. |
  | The family's own clinics (Home, Records) | Always, wherever the phone is. |
  | Changes the city to Lahore | Lahore, e.g. to book before travelling. |
  - Nothing in the city for a specialty → *"No cardiologists in Karachi on FlexicaAI yet"* with **See other cities**; other cities are never passed off as nearby.
  - **How the patient's city is found:** the city of the nearest FlexicaAI clinic, measured from the clinics' own map pins (no maps API, nothing sent outside). No clinic within about 50 km, or location permission off → ask "Which city?" once and remember it.
  - Distance is shown on every card; **Within 5 / 10 / 25 km** is an optional filter, off by default (specialists are few, and patients cross the city for a good one).
  - Every clinic has a **city** for this: required in the clinic app since 2026-12-06 (tracker PA-CL-8), beside the required map pin (`0159`). The pin gives distance, Nearest and the map; the city gives the name on screen ("in Lahore") and lets a patient pick another city.
- **Two ways in, one result list.** *Find → Specialties* shows every specialty as a tile with how many doctors are near (the family's own specialties first; one with none nearby says "None near you yet"). Or the patient types: after 2 letters, suggestions come grouped as **Specialties · Problems · Doctors · Clinics**. "cardi", "heart", "dil", "دل" and "chest pain" all lead to **Cardiologist**. Either way, choosing it opens the **Cardiologists** list.
- **The list:** a plain-language line under the title ("Heart and blood pressure doctors"), sort **Recommended** (default: distance, next free time and rating together) · **Top rated** · Nearest · Earliest · Fee, the usual filters (including "4 ★ and up"), and doctor cards.
- **Every doctor card shows the rating:** stars, the average, the number of reviews (opens the doctor's reviews, §2.10) and the chip patients tick most ("Explains clearly"). Clinic cards show the clinic's own rating.
- **Top rated is fair:** only doctors with 5 or more reviews are ranked by stars; a "New · 2 reviews" doctor is listed after them, so one review neither lifts nor sinks a new doctor. A clinic with reviews switched off shows no stars for its doctors.
- **Specialty names need a fixed list** with a plain-language name, synonyms and Urdu, mapped from the doctors' free-text specialty labels (clinic tracker PA-CL-5). Search for a problem ("chest pain") maps to a specialty from that list, not from AI; the AI symptom checker stays in Ask Flexica.

Clinic detail: address, map directions, timings, doctors, services, photos, contact/call button.
Doctor detail: photo, qualifications, experience, specialization, fee, clinics they sit in, next available slot.

### 2.4 Book appointment
1. Choose clinic → doctor (or doctor → clinic if they work at several).
2. Choose a date, then an available **time slot** taken live from the clinic schedule.
3. Choose the visit type: First visit / Follow-up / Procedure / Online consult (future).
4. Add the reason for the visit and optionally upload reports or images.
5. Confirm → the booking appears in the clinic app instantly.
- Slot locking stops two patients from booking the same slot (a 5-minute hold while the patient confirms).
- Booking statuses: *Requested → Confirmed → Checked-in → Completed / Cancelled / No-show*.
- **Reschedule / cancel** from the app, following the clinic's rules — see §2.9.

### 2.5 Medical records (for the selected patient)
- **Visit history** — date, clinic, doctor, diagnosis, notes the doctor marks as shareable.
- **Prescriptions** — medicines, dosage, duration; downloadable or shareable as a PDF.
- **Treatment plans** — e.g. a dental or physio plan with multiple sessions: completed and pending steps, cost per step, progress bar.
- **Lab reports / X-rays / documents** — view and download.
- **Invoices & payments** — paid and pending amounts and receipts.

> Important: the doctor or clinic controls what is visible. Some internal notes should never be shown to patients. Add a "visible to patient" flag in the clinic app.

### 2.6 Clinical history & treatment done (per patient, same number)

Every record belongs to **one patient row** (`patient_id`), never to the phone number. Two family members on one number therefore never mix: Ahmed's root canal and crown are on Ahmed; Sara's consultation is on Sara.

**Where the data comes from (existing clinic app tables)**
| Patient app shows | Source in `D:\flexicaai` | Core or module |
|---|---|---|
| **Health summary**: allergies, conditions, current medicines, smoking/alcohol | `patient_medical_history` (per clinic + patient) | Core |
| **Visits**: date, doctor, clinic, reason, patient-visible summary | `visits` (+ `module`, approved `note` only) | Core; `module` says which specialty |
| **Treatment done** | `appointment_procedures` of completed visits (name snapshot, doctor, date) + `treatment_plan_items` with status done | Core |
| Treatment detail (tooth 16, left cheek, 2,500 grafts) | `treatment_plan_items.tooth` today; module tables (`dental_charts`, `dental_records`…; later derma/hair tables) | **Module** |
| Prescriptions, attachments (X-ray, photos), bills | `prescriptions`, `clinical_attachments` (`is_photo` + `photo_consent`), `invoices`, `patient_payments` | Core |

**Handling "patient A has root canal + crown, patient B only core"**
- The **core Records tabs are the same for everyone**: *History · Prescriptions · Plans · Reports · Bills*.
- A **module tab appears only when it has something to show**: the patient has data from that module **and** the clinic has the module enabled. Ahmed sees *Teeth*; Sara (core-only consultation) does not. The tab appears by itself after her first visit with dental details.
- Each "treatment done" line is core (name, date, doctor). The module **adds** a detail chip (e.g. *Tooth 16*). Without a module, or for a core procedure, it's just the name.
- The API returns, per patient: `tabs: ["history","teeth","prescriptions",…]`, decided on the server.

**Clinical history rules**
- Show only **approved** notes (the clinic app has note approval), and only **patient-visible fields**: reason, diagnosis in plain words, treatment done, advice. Doctor's internal notes, AI drafts and transcripts are **never** sent to the app.
- **Allergies always on top**, in red.
- The patient can **suggest** changes ("Something changed? Tell the clinic" / "Fill in before the next visit"). These go to the clinic as **pending**; staff approve them before they reach `patient_medical_history`. The patient never edits the medical record directly.
- History from **several clinics** is grouped by clinic and labelled; each clinic's data stays its own (see 2.2).
- Opening records the first time needs the MRN check (2.2).

**API additions**
```
GET  /patients/{id}/summary            health summary + which tabs to show
GET  /patients/{id}/history            visits with treatment done (core + module detail chips)
POST /patients/{id}/history-updates    patient-suggested changes → pending for clinic review
GET  /patients/{id}/modules/{module}   module tab data (dental: chart + per-tooth history; derma: areas, photos, routine; hair: grafts, timeline, aftercare)
```

---

### 2.7 Decision: no QR codes in the first version (2026-12-06)

Two QR codes were designed and then dropped at the owner's decision:
- **Sign-in QR from reception** — WhatsApp verification covers nearly everyone, and a code that opens a patient's records is the riskiest sign-in method (whoever holds the paper gets in). Reception can help an elderly patient sign in with WhatsApp on their own phone instead.
- **Check-in QR at reception** — reception already marks a patient *arrived* in one click, and patients go to the desk on arrival anyway. The **live queue does not depend on it**: the app shows the patient's place in line ("You're 2nd in line") from the arrived status, whoever sets it.

**How the line is shown (owner, 2026-12-08):** the line is only patients reception has marked **arrived**. The app shows "Now serving #15", who is next, and the patient's own place ("You're 2nd in line"). Absent tokens are skipped, not waited for: with #11 done and #12, #13 not yet here, #15 can be with the doctor. A patient not checked in sees "You haven't checked in — please go to reception" and no place. Only token numbers are shown, never names. When a token arrives late, each clinic chooses: **late patients go next** (the default, token order) or **go to the back** (arrival order); the app follows the same order as the doctor's list.

**Later, if a busy clinic asks:** an **"I'm here" button** in the app that works only near the clinic (its map location) and around the appointment time. No poster, no scanner.

### 2.8 Age at the clinic vs date of birth in the app (decided 2026-12-06)

The clinic app keeps only an **estimated age**: reception types "30", and it is stored as a birth date of today minus 30 years (`core/lib/age.ts`), so the day and month are made up. The patient app asks for a real **date of birth**. The two will often disagree (clinic "about 30", app 35), and **that is not an error**. **No change to the clinic app.**

1. **Each value belongs to one side.** The clinic's age is the clinic's record; only reception changes it, as today. The patient's date of birth lives only in the app, on the family member (`AccountMember.dob`), and is **never written into the clinic's record**. Nothing syncs either way.
2. **Where each is shown.** The app's profile and family screens show the patient's own date of birth and age. Clinic documents (prescriptions, visit notes, invoices) show what the clinic has, as the clinic printed it. The app shows the clinic's age nowhere else, so the patient never sees "35" and "30" side by side.
3. **Clinical use takes the clinic's age.** The prescription explainer and anything about doses (it matters for children) use the clinic's age, because the doctor prescribed against it. Ask Flexica's general questions may use the patient's date of birth.
4. **Identity is checked by MRN only.** An estimated age can never match a real date of birth, so the first-time record check (§2.2) asks for the **MRN** — printed on receipts and prescriptions, or read out by reception.
5. **Booking at a new clinic sends an age.** When the app creates the patient's row at a clinic where they have none (§2.2), it works out the age from the date of birth (e.g. 35) and stores it the way reception would (`dobFromAge`). To the clinic it looks like a desk entry.
6. **A wrong clinic age is fixed at the desk.** The patient tells reception at the next visit and reception edits it, as today. Nothing is blocked meanwhile.
7. **Linking profiles (optional help).** When a patient links clinic profiles to a family member, the app shows each profile's clinic age beside the name — useful when a father and son share a name and a number. A large gap (10+ years, or a child against an adult) asks "Is this you?" before linking. Nothing is blocked.

### 2.9 Push notifications, and rescheduling or cancelling from the app (decided 2026-12-06)

**One database, so nothing to sync.** The patient API runs on the same server and the same `appointments` rows as the clinic app. A change made in the app is the same row change reception would make, so the clinic sees it at once in Appointments, the schedule and the day's list.

**Push notifications**
1. On first launch (after the patient allows it) the app gets a device token from Google / Apple through `expo-notifications` and registers it (`POST /devices` → `DeviceToken`, per login and phone). Logging out or uninstalling removes it.
2. Our server sends through Expo's push service (free). Every send is also stored as a `Notification` row, so the app has an in-app list even if a push is missed.
3. What sends one:

| Event | Sent by | Example |
|---|---|---|
| 24 h before | the reminders cron (extends today's `/api/cron/reminders`) | "Tomorrow 10:30 AM · Smile Dental · for Ahmed" |
| 1 h before | the same cron, run every 15 minutes | "In 1 hour: Smile Dental, token #5" |
| Clinic confirms, moves or cancels | the clinic app's status change (`applyAppointmentStatus`) and reschedule | "Smile Dental moved Ahmed's visit to Thu 4:00 PM" |
| Reception checks the patient in | the same status change (`arrived`) | "Checked in · you're 3rd in line" |
| Turn is close | the queue | "You're next at Smile Dental" |

4. Rules: **no medical detail in the text** (clinic, time and family member only — never the treatment); the family member is named, since one phone holds several; tapping opens that appointment; a clinic that cannot be used (trial ended, suspended) sends nothing, the same check WhatsApp uses.
5. **Appointment reminders are push only — no SMS.** Patients without the app keep the clinic's existing WhatsApp day-before reminder. A patient with the app and push allowed gets the push **instead of** the WhatsApp reminder, so nobody is reminded twice (open question 14).

**Cancel from the app**
- `PATCH /appointments/{id}/cancel` calls the clinic app's existing **`applyAppointmentStatus`** — the one path every status change takes — so the activity log, the sales ledger and the cancellation notice all happen as they do at the desk. The slot is free again at once.
- The same logic as today's WhatsApp self-cancel (`core/appointments/cancel.ts`) — **shared, not copied**, so WhatsApp and the app can never follow different rules.

**Reschedule from the app**
- The patient picks a new free slot **with the same doctor** from the booking screen's slot list; the server re-checks it with **`checkDoctorSlot`** (hours, leave, daily cap), as reception's reschedule and today's WhatsApp reschedule (`core/appointments/reschedule.ts`) do.
- Changing doctor is a cancel plus a new booking.
- The visit gets the next free appointment number on its new day, as when reception moves it.
- If the slot is taken while the patient is choosing, the server refuses and the app shows fresh times.

**The clinic's rules (per clinic, set by the clinic admin)**
- Online **cancel** and online **reschedule** each switched on or off.
- A **cutoff** (default: not within 2 hours of the visit); after it the app shows *Call the clinic* with its number.
- Only a visit still **scheduled or confirmed** — once checked in, nothing changes.
- At most **2 reschedules** per appointment, so nobody holds slots.
- **A deposit is not refunded by the app.** Cancelling warns the patient; reception settles it (refund or keep as credit) as today.

**What the clinic sees**
- The change in every list at once (no sync step).
- The activity log says **"Changed by the patient in the app"**.
- A notice for reception: *"Ahmed Khan cancelled tomorrow 10:30 (from the app)"* / *"…moved to Thu 4:00 PM"*.

### 2.10 Ratings & reviews (decided 2026-12-06)

**Who is reviewed: the doctor AND the clinic, rated separately** (owner's call). The doctor is not marked down for a slow front desk, and the clinic is not marked down for one doctor. Patients see a doctor's reviews on the doctor's profile in the app, and a clinic's on the clinic's page.

**Who can switch reviews off: only the super admin or the clinic's account manager** (owner's call) — a clinic feature, `reviews`, on by default, set the same way as the voice scribe. The clinic admin cannot turn it off, so a clinic cannot hide its own bad reviews. Switched off: no review requests are sent for that clinic, and its clinic and doctor reviews are hidden in the app (kept, not deleted; shown again if it is switched back on). The clinic admin decides only whether **doctors may reply** (§ "Replies" below).

**The flow**
1. **Trigger:** the clinic marks the visit **completed**. Cancelled and no-show visits never ask, so every review comes from a real visit.
2. **The request:** a push **2–3 hours later** — "How was your visit with Dr Hamza Rauf?" — not straight away, because the patient may still be paying at the desk. The same request shows as a card on Home and on that visit. No medical detail in the push (§2.9 rule).
   - **The Home card** (designed 2026-12-06, screen 4) sits under the medicine reminder, never above the next-visit card or a medicine due now. It names the doctor, the family member, the date and the clinic ("Ahmed · Thu 4 Dec · Smile Dental") and has five empty stars; tapping one opens the review sheet with that rating already chosen. × is *Not now*. When several requests wait, the newest shows with "+2 more waiting" under it (next point). The card goes once the review is posted, declined or 14 days old.
3. **The review sheet** (a bottom sheet):
   - **Doctor:** 1–5 stars.
   - **Suggestion chips that change with the stars.** 4–5 stars: *Explains clearly · Gentle / painless · On time · Friendly · Good value*. 1–3 stars: *Long wait · Felt rushed · Painful · Cost not explained · Unhelpful staff*. Several may be ticked. Chips are quicker than typing and can be counted.
   - **Clinic:** its own 1–5 stars, plus quick ratings for **waiting time, cleanliness, staff**.
   - **Comment** (optional), with the note *"Don't include health details."*
   - **How your name shows:** "Ahmed K." or "Verified patient".
   - Low rating (1–2 stars on either): a tick, **"Ask the clinic to contact me"** (see below).
   - **When more than one review is waiting** (decided 2026-12-06):
     - **One card on Home**, the newest; "+2 more waiting" opens the **Reviews waiting** sheet: who went, which doctor, the date and clinic, days left, *Review* or *Skip* for each.
     - **After posting a review**, if more are waiting, that sheet opens with "Thanks, your review is posted". It's the patient's choice from there; nothing else opens by itself.
     - **At most one review push a day**, however many are waiting.
     - **Same doctor again:** one request per doctor at a time (a newer visit replaces the older request), and no new request for that doctor for **30 days** after a review.
     - **Treatment plan sessions** (root canal, braces): asked after the **last session**, or once a month during a long plan, never after every session. The sheet says so.
     - **Several doctors in one visit** (a procedure line with another doctor): still one request; the review sheet shows a star row per doctor (up to 3), and the card says "and 1 other doctor".
     - **The clinic part** is asked at most once per clinic every 30 days; in between, the sheet asks only about the doctor.
     - Each family member's visit is its own review.
4. **Limits:** one review per completed visit, by the family member who visited (the switcher names them). It can be **edited for 7 days**. The request lasts **14 days**; *Not now* asks once more, *Don't ask* stops it for that visit.
5. **Before it is published**, an automatic check (Haiku, cheap): abusive words, phone numbers or links, and **health details** (a diagnosis, a medicine). A review that fails is sent back to the patient to change, with the reason; the stars alone are never held. The comment is never written to logs or error reports.

**Where chips come from (core + module):** core holds the general chips (on time, explains clearly, long wait…); the specialty module adds its own (dental: *Painless injection*, *Careful with children*; derma later: *Clear results*). The app shows core chips plus the chips of the doctor's specialty. Counting and storing chips is core; it never names a specialty.

**How reviews are shown in the app**
- **On the doctor's profile:** average stars and the number of reviews; the most-ticked chips with counts ("Explains clearly · 34"); recent reviews, newest first, filterable by stars; the doctor's reply under a review.
- **On the clinic's page:** the clinic's stars, waiting time / cleanliness / staff, and its reviews; its doctors' averages on their cards.
- **"Verified visit"** on every review — all of them come from completed appointments.
- **No average until about 5 reviews.** Before that it shows "New · 3 reviews", so one bad review cannot define a new doctor.
- **Search** can sort and filter by rating (the filter in §2.3).
- **A doctor at two clinics:** each clinic's staff record is its own profile and rating today. Joining them into one overall rating (broken down by clinic) needs the two records linked as one person — open question 15.

**Replies, reports and the private channel**
- **Replies:** the doctor (if the clinic admin allows doctor replies) or the clinic admin may reply **publicly, once per review**; the reply can be edited. A calm reply to a bad review builds more trust than the review costs. The reply gets the same automatic check.
- **Report, never delete:** the clinic can **report** a review (abusive, not our patient, health details, other); the **super admin decides** to keep it or hide it. Nobody at the clinic can delete or hide one.
- **Low rating goes privately to the clinic too:** 1–2 stars sends a notice to the clinic admin; with "Ask the clinic to contact me" ticked, it shows the patient's name and number so the clinic can call. The patient feels heard and the clinic gets a chance to fix it.
- **No rewards for reviews** — no discount, no points. Paid reviews are fake reviews, and the app stores penalise it.

**In the clinic app:** a **Reviews** page (clinic admin; each doctor sees their own): average per doctor and for the clinic, chip counts, a trend over time, the reviews with Reply and Report, and the low-rating notices. The super admin gets a list of reported reviews to decide, and the `reviews` switch on the clinic page.

### 2.11 The doctor's profile (decided 2026-12-08)

The clinic app enters it; the patient app shows it. Today the clinic stores only a doctor's specialties, fee and hours.

**Where it is entered (clinic app):** a **"Profile for patients"** section on **Add team member** (when the role is Doctor) and on the staff record's **Edit**, under the existing Specialties. The clinic admin fills it on the staff record; a doctor edits their own on their **Account page** (profile fields and picture only, never fee, hours or permissions); managers cannot. The required fields are required on Edit too, so a doctor added before this change must have them filled in before their record can be saved (owner, 2026-12-08).

| Field | Example | Rule |
|---|---|---|
| Specialties (exists) | Endodontist, General dentist | Required, as today |
| **Qualifications** | BDS · de'Montmorency College of Dentistry, Lahore · 2014; FCPS · Operative Dentistry · CPSP · 2019 | **At least one degree required.** Each: degree, subject (optional), institution, year (optional); up to 8. Degree suggestions = core's general list (MBBS, BDS, FCPS, MCPS, MD, MS, MRCP, FRCS, Diploma…) + the specialty module's (dental: MDS, MSc Endodontics, MFDS…); any text accepted |
| **Practising since** | 2016 (month optional) | **Required.** STORED as a year, never as "years of experience": the app shows this year minus that year, so "10 years" becomes "11 years" by itself. The form also accepts "10 years" and turns it into the year |
| **Registration** | PMDC · 12345-D (GCC: DHA, DoH, MOH) | Optional. Shown to patients exactly as the clinic typed it; **no "Registration checked" badge and no FlexicaAI check** (owner, 2026-12-08). Without one, the clinic app shows **"Registration number not added"** on the staff list, the staff record and the doctor's Account page, so it is added when the doctor gets it |
| **National identity number** | Pakistan · 35202-1234567-1 | **Required** (owner, 2026-12-08). Country + number: CNIC (13 digits), Emirates ID (15), Saudi National ID / Iqama (10), QID (11), Kuwait Civil ID (12), Oman Civil ID, Bahrain CPR (9). Never shown to patients; shown to the clinic only masked (35202-*****67-1); stored only as a keyed hash. It links one doctor across clinics — see below |
| **Treatments offered** | Root canal, Crowns & bridges, Fillings | Optional. Chips from the **specialty module's** list (dental: Root canal, Crowns & bridges, Implants, Braces, Aligners, Fillings, Scaling & cleaning, Extractions, Wisdom teeth, Whitening, Veneers, Dentures, Kids dentistry, Gum treatment; derma and hair bring their own), each with synonyms ("RCT", "nerve treatment") so search finds it. A treatment the clinic types itself shows on the profile but is not searchable until matched to the list |
| Photo | | The doctor's own **account picture** — no separate photo (owner, 2026-12-08). Required to be shown in the app |
| About, Languages | | Optional. About: up to 300 characters, no promises of results |

**Shown in the patient app only when complete:** **Show in the patient app** turns on only once the doctor has a specialty, a degree, practising since, a national identity number and a **photo**; until then the clinic's staff list says **"Profile incomplete"** (doctors added before this change too).

**One doctor, several clinics (owner, 2026-12-08):** a doctor has one account in each clinic they work at, each with that clinic's own fee and hours. Accounts with the same national identity number are the same doctor, and the app shows them once, listing each clinic with its own fee. Where both accounts have a registration number it must agree, and the names must match; otherwise they are not linked and FlexicaAI's team sorts them out. A clinic never sees another clinic's doctors through this.

**When a doctor moves to another clinic (owner, 2026-12-08):** his old clinic suspends or deletes his account there, and first decides what happens to his upcoming appointments — move them to another doctor, cancel them (the patient sees "Cancelled – doctor no longer available"), or leave them. Patients are told of a move or a cancel by **push notification only, no WhatsApp message**; patients without the app are listed for reception as **"Call these patients"**. Built together with the patient app. He disappears from that clinic in search at once. The new clinic adds him with his national identity number and is offered **Copy profile** (only what patients could already see; editable). His **doctor rating follows him**; the clinic's rating stays with the clinic. A patient who saved him as a **favourite** sees "Dr. … has left <clinic>", then "Available at <clinic>" for each clinic he is at now, or "Not available at any clinic right now".

**In the patient app:**
- **Doctor profile** (screen 26): photo, name, specialties, registration number as the clinic typed it, the clinics they work at (each with its fee), three figures (experience, rating with reviews, fee), treatments as chips, qualifications (degree, subject, institution · year), About, languages, next free time and *Book*.
- **Search cards and the slots screen:** "Endodontist · BDS, FCPS · 10 yrs" beside the rating.
- **Search:** "RCT" or "root canal" finds the doctors who offer it in the patient's city; a **Treatment** filter.
- **Later, not now:** linking a treatment to the clinic's procedures price list to show "Root canal from Rs 15,000".

## 3. Additional Features (recommended)

### High value — consider for Phase 1/2
| Feature | Why it matters |
|---|---|
| **Appointment reminders** (push notification, 24h & 1h before; no SMS) | Cuts no-shows significantly |
| **Medicine reminders** generated from the prescription | Better adherence; patients open the app daily |
| **Live queue / token status** ("You are #3, est. 15 min") | Less waiting room crowding; strong differentiator |
| **Live queue** from reception's check-in (no QR; an "I'm here" button later — §2.7) | Patient waits less at the desk |
| **Online payment** (advance booking fee / pay bill) | Reduces no-shows and speeds up collection |
| **Follow-up booking prompt** ("Doctor advised follow-up in 2 weeks — book now") | Repeat visits and continuity of care |
| **Treatment plan session booking** — book the next session directly from the plan | Fits dental/physio clinics |
| **Ratings & reviews** after a completed visit — doctor and clinic rated separately (designed in §2.10) | Builds trust in doctors and clinics |
| **Favorite doctors / clinics** | One-tap rebooking |
| **Notifications inbox** | Booking updates, report ready, payment due |

### Medium value — Phase 3
| Feature | Notes |
|---|---|
| **Teleconsultation** (video call) | Agora / Twilio / Jitsi; needs doctor-side support in the clinic app |
| **Chat with clinic** (non-emergency) | Questions, report sharing |
| **Upload own documents** (old reports, previous prescriptions) | Doctor sees them before the visit |
| **Health vitals tracking** (BP, sugar, weight) | Shared with the doctor |
| **Pre-visit forms** (medical history, allergies, consent) | Filled at home, saves clinic time |
| **Pharmacy / medicine order** from a prescription | If a partner pharmacy exists |
| **Lab test booking / home sample collection** | Revenue opportunity |
| **Packages & offers** (health checkups, physio packages) | Marketing |
| **Insurance / panel details** | If clinics work with insurance/corporate panels |
| **Waitlist** — notify when an earlier slot opens | Fills cancelled slots |

### AI features (fits the "Flexica AI" brand) — Phase 3
Short list; the full design is in **section 3a** below.
- Prescription explainer · Clinic assistant (FAQ + start a booking) · Symptom → specialist · Lab report summary.
- Smart slot suggestions use **plain code** (patterns in past bookings), not AI.

### Accessibility & usability
- **Multi-language** (English / Urdu, RTL support).
- Dark mode and large-font support.
- Emergency button: call the clinic or the nearest emergency number.

---

## 3a. AI Design

### Model decision
**Claude Haiku 5.5 (`claude-haiku-5-5`) for both the clinic app and the patient app.**
- Price: $0.10 input / $0.50 output per 1M tokens (prompts under 100K tokens; these features use a few thousand). About 10× cheaper than Haiku 4.5.
- ≈ **PKR 0.1** per prescription explanation (~1,500 tokens in, ~400 out).
- Move a single feature up to Sonnet 5.5 only if testing shows Haiku is not good enough for it (most likely candidate: lab report summaries).

### Architecture
```
Patient app ──► /api/patient/v1/ai/* ──► core/ai/prompt-runner (existing) ──► Claude Haiku 5.5
                     │                                │
       auth + owns patient + consent +          logs tokens/cost in ai_usage (existing)
       clinic has feature on + daily limit
```
- The app **never** calls Claude directly. The API key stays on the server.
- Answers are **grounded in our own DB rows** (the prescription, clinic info), not the model's general knowledge.
- Reuse `core/ai/prompt-runner`, `chat-engine` (intents) and the WhatsApp assistant logic.
- Use **structured outputs** (JSON schema) wherever the app needs data back (specialty, urgency, slot request).

### Features
| # | Feature | Input | Output | Safety rules |
|---|---|---|---|---|
| 1 | **Prescription explainer** | Prescription rows (medicine, dose, frequency, duration, doctor's instructions) | Plain Urdu / Roman Urdu / English: purpose, how and when to take it, common side effects, warnings | Never changes a dose. Anything unclear → "Ask your doctor". **Generated once per prescription and stored**, so it is not regenerated on every view. |
| 2 | **Clinic assistant** | Patient question + the clinic's timings, fees, location, doctors, services, procedure prep notes | Answer, or a structured slot request → app shows slots | AI **never books**; the patient taps to confirm. Answers only from clinic data. |
| 3 | **Symptom → specialist** | Free text (any of the three languages) | `{ specialties[], urgency: routine\|soon\|emergency, followUpQuestion? }` → mapped to specializations, nearby doctors shown | **Hard-coded red-flag keywords** (bleeding, can't breathe, facial swelling with fever, etc.) checked in code **before and after** the model. Emergency → "Call clinic / go to ER", no slot list. No diagnosis. Disclaimer always shown. |
| 4 | **Lab report summary** | A report the clinic has marked **visible to the patient** (PDF/image) | Short summary, out-of-range values highlighted | Always ends with "Discuss with your doctor". Clinic opt-in. Test hardest; may need Sonnet 5.5. |

### Voice input (patient speaks instead of typing)
Claude Haiku 5.5 reads text only, so speech is converted to text first. After that, everything works exactly as with typing.

```
🎤 Patient speaks → speech-to-text → transcript (patient can edit) → same AI flow as typed text
```

**Decision: test option A first; move to option B only if A isn't accurate enough.**

| Step | Option | Cost | Where audio goes |
|---|---|---|---|
| **1 (start here)** | **A. On-device speech recognition**: Android / iOS built-in, via `expo-speech-recognition`, locale `ur-PK` + `en-PK` | **Free** | Stays on the phone, never sent to our server |
| 2 (fallback) | **B. Self-hosted Whisper (Speaches)**, the same service already running on the test server | Free per use (our server's CPU/GPU) | Sent to **our** server, transcribed in memory, **deleted immediately** |
| — (not planned) | C. OpenAI Whisper API | ~$0.006/min ≈ PKR 1.7/min | Third party |

**How to decide A vs B:** test about 30 real voice samples per language (Urdu, Roman Urdu-style mixed speech, English) on several Android phones and iPhones. Compare the transcripts and count how many need corrections. Move to B if A is clearly worse, especially for Urdu or on iOS. If needed, B can be used only for Urdu or only on platforms where A is weak.

**Rules**
- **Show the transcript before sending**; the patient can fix it.
- Max recording length **60–90 seconds**.
- Emergency keyword check runs on the transcript, as for typed text.
- Voice messages count toward the same **daily AI limit**.
- **No audio is ever stored.** Only the final text is kept. No extra server storage is needed.
- If B is used, check that the server can handle the expected number of simultaneous recordings, and set a timeout and queue.

### Privacy & control
- Send the **minimum data** each feature needs. Leave out the name and phone where possible.
- Patient consents to AI processing once (`patients.data_consent` exists), with a setting to turn AI off.
- **Per-clinic switch** for each AI feature.
- **Daily limit per account** (e.g. 20 assistant messages/day) to cap cost and abuse — plus a per-device limit, strikes and a cooldown; see *Ask Flexica — who it's for, and limits* below.
- Usage and cost logged per clinic in `ai_usage`.

### Ask Flexica — who it's for, and limits

Ask Flexica is the one AI screen a patient can type anything into, so it needs two things decided up front: **whose question it is**, and **what stops it being misused**.

#### Who the question is for
One mobile number can hold a whole family (§2.2), so a question with no person attached is a question nobody can answer safely ("what is this medicine for?" — whose medicine?).

1. **Every conversation belongs to one family member.** The screen's header says **"Asking for: Sara Khan ▾"**. Changing the person **starts a new conversation**; nothing from the old one carries over. If the account has several members and none is selected, the first thing the screen asks is **"Who is this for?"**.
2. **The server decides, not the app.** Each request carries the account (from the token) and the selected `memberId`. The server checks that the member belongs to this account **before** anything else, then picks the patient row(s) for that member at the clinic in question.
3. **The AI never fetches data itself.** The server chooses what goes into the prompt: only that one member's rows, only from that clinic, only patient-visible fields. Typing "show me Sara's prescriptions" while Ahmed is selected gets nothing of Sara's, because nothing of Sara's was ever sent.
4. **Profile check first.** A profile that has not passed the MRN check (§2.2, reassigned numbers) gets **no medical data** in its AI answers — only general and clinic information — until it is unlocked.
5. **Every message records who it was for**: account, member, patient row (if any), clinic (if any), feature, tokens and cost (into `ai_usage`). That answers "who asked what, for whom, at which clinic, and who pays". A symptom question asked before any clinic is chosen has no clinic, and its cost is the **platform's**, not a clinic's.

#### Stopping misuse
Misuse here means three things: using it as a **free general chatbot**, **running up the AI bill**, and **treating it as a doctor**.

| Layer | Rule |
|---|---|
| **Only its jobs** | It answers only the four features above (prescription, clinic questions, which specialist, lab summary). Every answer comes back as structured output with an `inScope` flag. Out of scope (homework, coding, chit-chat, other people's health) → one **fixed polite reply** written in code, no long answer, and it counts as a strike. |
| **Hard limits** | **20 messages/day per account** (the existing limit) **plus 20/day per device**, so a new login on the same phone does not reset it. **~500 characters** per message. A short `max_tokens` on every answer. **~10 turns per conversation**, then it starts fresh. Voice: 60–90 s, counted in the same daily limit. |
| **Strikes & cooldown** | Off-topic or abusive messages are counted. **3 in a day → Ask Flexica pauses for 24 hours** (the rest of the app keeps working). An account that keeps hitting the cooldown is **flagged in the super-admin panel**, where staff can turn AI off for that account. |
| **Medical safety** | Red-flag keyword check before **and** after the model (above). It never diagnoses and never changes a dose; anything unclear → "Ask your doctor". A disclaimer is always shown. Prescription explanations are generated once and stored, so re-reading costs nothing. |
| **Consent & switches** | `data_consent` is checked **per profile**, not once per account. The clinic's per-feature switch. A platform **kill switch per account** and a global one. |
| **Watching it** | Super-admin list of the accounts with the most AI use and the clinics with the highest patient-AI cost, reusing the clinic app's existing usage/cost anomaly flags (Owner Overview). |
| **Keeping conversations** | Stored for a fixed period (**90 days**) for misuse review and complaints, then deleted. Never written to logs or error reports — the same rule the clinic app applies to scribe transcripts. |

The **scope check is the one that matters most.** The daily limits cap the cost, but without the scope check a patient can still spend their 20 messages a day using it as a free general chatbot.

### Quality testing before launch
1. Collect 20–30 real examples per feature: prescriptions, symptom messages in Urdu / Roman Urdu / English, clinic FAQs, a few lab reports.
2. Run them through Haiku 5.5 and have a **doctor review** the outputs (accuracy, safety, language).
3. Keep this set and re-run it after any prompt or model change.

### Rollout order
1. Prescription explainer → 2. Clinic assistant → 3. Symptom → specialist → 4. Lab report summary (after clinics agree).

### Clinic app (`D:\flexicaai`) — moving to Haiku 5.5
In `src/core/ai/prompt-runner/index.ts`:
| Constant | Today | Plan |
|---|---|---|
| `CHAT_MODEL` | `claude-haiku-4-5-20251001` | → `claude-haiku-5-5`. Straightforward. |
| `SCRIBE_MODEL` | `claude-sonnet-4-6` (clinical notes from the doctor's voice transcript) | → `claude-haiku-5-5` **only after testing** on real transcripts with doctors. Notes go into the medical record, so quality matters most here. Keep Sonnet if Haiku misses details. |

Migration notes for Haiku 5.5: thinking is on by default (adaptive, default effort `medium`). `budget_tokens` is rejected, as are non-default `temperature` / `top_p` / `top_k` values. No assistant-message prefill; use structured outputs instead. Check the existing AI calls for these settings before switching.

---

## 3b. Multi-specialty: core + modules (dental now, derma and hair later)

The clinic app is built as **70–80 % shared core + 20–30 % specialty modules** (`D:\flexicaai\CLAUDE.md` §1):
- `src/config/modules.ts` is the registry. Only **dental** is built; **derma** and **hair_transplant** are in `SPECIALTY_CATALOG` as `coming_soon`.
- `clinics.modules_enabled` (e.g. `{dental}`) says what each clinic offers.
- `users.specialties` holds the doctor's specialties as free-text labels ("Orthodontist"). Nothing branches on them.
- `patients` are shared across specialties.

**The patient app follows the same rule: the app never asks "is this dental?".**

### What is core (identical for every specialty)
Login, family profiles, clinic and doctor search, slot booking, visits and live queue, prescriptions + AI explainer, treatment plans (as generic steps), bills and payments, reminders, notifications, AI assistant shell, settings. **About 85 % of the app.**

### What is specialty-specific (a module in the app)
| Area | Dental (now) | Derma (later) | Hair transplant (later) |
|---|---|---|---|
| Find: specialty chips and filters | General dentist, Orthodontist, Root canal, Kids dentist | Skin, Acne, Laser, Cosmetic | Hair transplant (FUE/FUT), PRP, Hair loss consult |
| Records: extra tab | **Teeth chart** (read-only odontogram) | **Photo timeline** (before/after; needs `photo_consent`) | **Graft & growth timeline** (grafts, donor area, month 1–12 photos) |
| Treatment plan step label | Tooth number "16" | Body area "Left cheek" | Zone "Frontal hairline · 2,500 grafts" |
| Aftercare and reminders | Mouthwash, no eating 30 min | Sunscreen, routine AM/PM, avoid sun after laser | Wash schedule day 1–14, sleep position, no gym 2 weeks |
| AI symptom → specialist | Tooth pain → General dentist | Rash, acne → Dermatologist | Thinning, bald patches → Hair specialist consult |
| Visit types | Check-up, Cleaning, Root canal | Consultation, Laser session, Peel | Consultation, Procedure day, Follow-up |

### How it works in code
- **Server sends specialty data as data, not screens.** Each clinic returns `modules: ["dental", …]`; each record, plan step and visit type carries `module` + a `details` object; specialty chips, visit types and aftercare text come from the API (the clinic app's module config: `procedure-templates`, `treatment-templates`, `vocabulary`).
- **App module registry** (`src/modules/{dental,derma,hair}/`), mirroring the clinic app. Each module can add:
  - a Records tab (e.g. `TeethChartTab`),
    The dental Teeth tab draws teeth with the **same shapes as the clinic app's Odontogram** (`src/modules/dental/components/tooth-glyph.tsx`: `toothKind`, `isUpperTooth` and the SVG paths). The primary/permanent/mixed choice reuses the clinic's `autoDentition`, `PRIMARY_*` / `PERMANENT_*` tooth lists and `DentitionView` (`src/modules/dental/tooth-status.ts`) the same way. Move those shapes and lists into a pure file both apps import (the shared types package), and draw them with `react-native-svg`, so a tooth looks the same to the dentist and the patient. Copying the paths would let the two drift.
  - a renderer for plan-step `details`,
  - aftercare card templates,
  - icons.
- **Unknown or new module → generic fallback.** If the server sends `module: "derma"` before the app has a derma module, the app still shows the item as plain text (title, notes, dates). Enabling a new specialty on the server **never breaks old app versions**; a later app update adds the richer view.
- **AI prompts live on the server per module** (`core/ai` + `modules/<id>/prompts`), so adding derma triage needs no app release.
- **Search and booking** use `clinics.modules_enabled` + `users.specialties`; a clinic with both dental and derma simply shows both.
- **One patient, several specialties:** records and plans are grouped by clinic, then labelled by specialty.

### Rules for building the app
1. Nothing in `src/core` of the app imports from `src/modules`; only the registry does (same rule as the clinic app).
2. No hard-coded dental words in core screens ("tooth", "dentist"). They come from the API or the module.
3. Every module view has a generic fallback.
4. Photo features (derma/hair) are gated by `patients.photo_consent`, are shown only when the clinic marks them visible, and use signed, expiring URLs.

### Design impact
The current screens are core screens with **dental sample data** (specialty chips, "upper right molar (16)"). For derma/hair, the same screens show different chips, labels and one extra Records tab. The module Records tabs (Teeth, Skin, Hair) are designed in section 4a, screens 16–18.

---

## 4. App Screens (Information Architecture)

```
Splash
 └─ Login (mobile) → WhatsApp verification → Select Patient / Add Family Member
     └─ Home (Bottom tabs)
         ├─ Home        : upcoming appointment card, queue status, quick actions,
         │                nearby clinics, specialties grid, reminders
         ├─ Search      : Nearby clinics (list/map) | Doctors | Specializations
         │                 └─ Clinic detail → Doctor detail → Slot picker → Confirm → Success
         ├─ Appointments: Upcoming | Past | Cancelled → detail (reschedule/cancel/directions)
         ├─ Records     : Visits | Prescriptions | Treatment Plans | Reports | Invoices
         └─ Profile     : Family members, personal info, allergies, notifications,
                          language, payment methods, privacy, logout
```

---

## 4a. UI & UX Design

**Screens:** [FlexicaAI Patient App — UI & UX](https://claude.ai/artifact/RHVdMXHEcC1dKqQQJn6CBT), 27 phone screens plus the shared tab bar, and five clinic-app screens, clickable as a prototype (press Play on *Sign in*).

**Rules followed:** the clinic app's [FlexicaAI Screen Rules](https://claude.ai/artifact/X2YCXgoJynz9CojnVatrNr) (`D:\flexicaai\docs\responsive-ui-rules.md`). The patient app looks like the same product.

| Rule | In the patient app |
|---|---|
| Brand | Teal `#0FB4BB` (fill only), navy `#082957`, ink `#0B1F33`, background `#F4F8FA`, lines `#D6E1E7`; **Bricolage Grotesque** headings, **Plus Jakarta Sans** body; brand mark from `public/icon-192.png` |
| Contrast | Primary buttons are teal with **navy text** (white on teal fails). Teal text uses `#08767B`; green `#1A7A50`, amber `#9A5B00`, red `#C2413A` all pass 4.5:1 |
| Navigation | **Bottom tab bar: Home · Find · Visits · Records · More.** Top bar: Back/title and at most two icons |
| No centred pop-ups | Every confirm, picker, family switcher and form is a **bottom sheet** (20 px corners, handle, buttons at the bottom, Back closes it first). Booking confirmation is the reference sheet |
| Lists | Cards, never tables. Filters = a button with a count + removable chips. Chip rows scroll sideways, never wrap |
| Touch | Inputs **16 px or larger** (no iPhone zoom), tap targets **44 px or larger**, right keyboard per field (phone pad for numbers) |
| Thumb reach | Main action fixed at the bottom (Continue, Confirm booking, Share PDF, Book step 3). The + / Book button floats **above** the tab bar |
| Theme | Light / Dark / System in **More → Appearance**, never on a top bar |
| Safe areas | Content clears the notch / Dynamic Island and the home bar on both iPhone and Android |
| Motion | Screens slide in from the right, sheets rise from the bottom; off under reduced motion |

**Screens on the canvas**
1. **Sign in**: navy brand header with the form as a sheet over it; mobile number; *Verify with WhatsApp*; a note for numbers without WhatsApp (ask the clinic to update the number).
2. **Verify**: the `LOGIN 4821-K9` code, a countdown, 3 steps, *Open WhatsApp*; the same note for numbers without WhatsApp.
3. **Who is this for?**: profiles grouped by clinic, masked MRNs, *Link as me* for the same person at two clinics, *Add family member*, a note on the MRN check.
4. **Home**: family switcher, next visit card, medicine reminder with *Taken*, the **review request card** (§2.10; a `reviewCard` tweak hides it), quick actions (Book, Prescriptions, Treatment, Ask Flexica), specialty chips, nearby clinics.
5. **Find care**: search, Clinics / Doctors / Specialties, Filters · 2 + chips, Map toggle, doctor cards with the next free slot and *Book*.
6. **Doctor & slots**: profile, clinic picker, a sideways date strip, morning/evening slot chips (booked ones crossed out), fixed *Continue*.
7. **Confirm booking (sheet)**: summary, who it's for, visit type, reason, slot-hold countdown, *Confirm booking*.
8. **Visits**: today's visit before arrival (token number, "You haven't checked in — please go to reception", "Your place in line shows here once reception marks you arrived", *Directions*) and once reception checks the patient in (**live queue**, §2.7: token #17, "You're 2nd in line · About 10 min", three boxes **Now serving #15 · Next #16 · Then you #17**, a line that #12 and #13 aren't here yet so they're skipped, the clinic's late-arrival rule, "Checked in at 10:12 by reception"; token numbers only, never names; tweaks `checkedIn` and `lateGoToBack`), upcoming visits as cards with status chips and ⋯, floating *Book*.
9. **Records**: tabs Visits / Prescriptions / Plans / Reports / Bills, the locked-clinic MRN banner, prescription cards.
10. **Prescription**: **AI explainer** (English / اردو / Roman Urdu), medicines, reminder switch, *Share PDF*.
11. **Treatment plan**: progress, step timeline, cost (total / paid / remaining), *Book step 3*.
12. **Ask Flexica**: **"Asking for: <member> ▾" header** (changing it starts a new conversation; "Who is this for?" first if none is selected), messages left today, emergency banner, a voice message with a checked transcript, specialist suggestion with urgency, follow-up question, mic button (60–90 s, audio never saved).
13. **More**: profile, settings list, Appearance, Sign out, Delete account.

**Clinical history & specialty records (row 5 on the canvas)**

14. **Health & history (dental patient, Ahmed)**: allergy banner, conditions and medicines, *Tell the clinic*, visits with "treatment done" lines and detail chips (Tooth 16); tabs include **Teeth · Dental**.
15. **Same number, core-only patient (Sara)**: the same Records screen **without** a Teeth tab, an empty health summary with *Fill in before the next visit* (clinic reviews it), a core consultation, and the empty plan state.
16. **Dental · Teeth tab**: one jaw at a time (upper/lower), and **Permanent / Primary / Mixed** like the clinic app's Odontogram — it opens on what the clinic has charted (the clinic's `autoDentition`: milk teeth only → Primary, both → Mixed, otherwise Permanent) and the patient can switch; Mixed shows both sets, each with a heading ("Permanent (adult) teeth", "Primary (milk) teeth"); milk teeth are 5 a side (51–55, 61–65, 71–75, 81–85) lined up under the matching adult teeth in Mixed (shown alone, both milk rows start at the left edge). 68 px tooth cells, the bottom tab bar as on the other Records screens, **each with a drawing of the tooth above its number, like the clinic app's Odontogram** (incisor / canine / premolar / molar from the FDI number; upper teeth roots-up; treated = filled crown, missing = faint and dashed, root canal = canals drawn in), legend (going on / treated / missing); tapping tooth 16 opens a **sheet** with that tooth's history and *Open treatment plan*.
17. **Derma · Skin tab**: area chips, before/latest photo (placeholders), laser session progress, aftercare warning, daily routine with reminders, a photo-consent note.
18. **Hair · Hair tab**: FUE summary (2,500 grafts by zone, donor area), growth timeline Day 0 → Month 12 with "now: month 4", reassurance text, aftercare checklist, *Book the month-6 check-up*.

**Ratings & reviews (row 6 on the canvas, §2.10)**

19. **Review your visit (sheet)**: doctor stars with a word (Poor → Excellent); chips that switch with the stars (4–5 "What went well?", 1–3 "What went wrong?" in amber); a separate clinic block (waiting time, cleanliness, front desk); optional comment with "Don't include health details"; on a low rating, *Ask the clinic to contact me*; name shown as "Ahmed K." or "Verified patient"; *Post review*, *Not now*, *Don't ask again*. A `stars` tweak shows both states.
20. **Doctor's reviews** (from "★ 4.8 · 126 reviews" on screen 6): average and star bars, most-mentioned chips with counts, star filter chips, review cards with **Verified visit** and the doctor's public reply, *Book* fixed at the bottom.
21. **Clinic's reviews** (clinic page, Reviews tab): the clinic's own rating with waiting time / cleanliness / front desk bars, each doctor's average (a doctor under 5 reviews shows "New · 3 reviews"), a review with the clinic's reply.

**Search by specialty (row 7 on the canvas, §2.3)**

22. **Specialties**: Find's Specialties tab, with the "Lahore ▾" city button — "Your family has seen" (Dentist) and every specialty as a tile with its icon and how many doctors are in the city ("None in Lahore yet" when none).
23. **Typing "cardi"**: suggestions grouped as Specialties (Cardiologist, Paediatric cardiologist), Problems (Chest pain → Cardiologist), Doctors with their rating, Clinics in Lahore, and **In other cities · name matches only** (a Karachi clinic whose name matches, with its distance); a line saying it also finds "heart", "dil", "دل", and a link to Ask Flexica.
24. **Cardiologists**: sort and filter chips, a "Lahore ▾" city button, "14 cardiologists in Lahore · highest rated first", doctor cards with stars, review count and top chip, a "New · 2 reviews" doctor, next free time and *Book*. Screen 5's doctor cards now show the rating too.

25. **Reviews waiting (sheet)**: opened from "+2 more waiting" on Home, or after posting a review (green "Thanks, your review is posted"; `afterPost` tweak). Each waiting review: family member, doctor ("and 1 other doctor"), date and clinic, days left, *Review* / *Skip*; a note that a root canal is asked about after the last session; *Later*; "We send at most one review reminder a day."

**Doctor's profile (row 8 on the canvas, §2.11)**

26. **Doctor profile** (drawn full length): from the slots screen's "Profile" link — photo, specialties, registration as the clinic typed it ("PMDC · 12345-D", no badge), three figures (experience, rating with reviews, fee — "Rs 2,000 · from · 2 clinics" when the doctor works at more than one), a **Works at** card listing each clinic with its own fee, distance and next free time (opens that clinic's slots), treatments, qualifications, About and languages, *Book* at the bottom (the nearest clinic's next free time). Search cards (screen 5) and the slots screen (6) show "Endodontist · BDS, FCPS · 10 yrs".
- **Clinic app · Add team member (doctor)**: the "Profile for patients" section — specialties; **national identity number** (country + number, "Never shown to patients. Once saved, the clinic sees only 35202-*****67-1"), and under it, when another clinic has the same doctor, the **Copy profile** offer (patient-visible fields only, not fee, hours or specialties; `copyOffer` tweak); qualifications rows; practising since ("Shows as 10 years' experience"); registration, optional ("Patients see it exactly as typed. Left empty, the team list says 'Registration number not added'"); treatments offered as chips; the account picture (uploaded after adding); About; languages — and a side panel with the **Show in the patient app** switch (off until the account picture is added; "Profile incomplete" on the team list until then), the checklist (specialty, a degree, practising since, national identity number, photo), and a preview of the search card.
- **Clinic app · Doctor leaving** (§2.11): suspending a doctor first asks what happens to their upcoming appointments ("14 upcoming appointments") — **Move them to another doctor** (a doctor picker; all of them move), **Cancel them** (patients see "Cancelled – doctor no longer available" and can book again) or **Leave them** (stay booked for reception to sort out); the button names the choice ("Cancel 14 appointments & suspend"). A note that app users get a push only, no WhatsApp; a preview of that push; and **Call these patients** — the ones without the app, each with appointment number, date, time, masked phone and a *Called* button. The doctor leaves this clinic's search at once.

**Doctor moves, team list, doctor's account & live queue setting (row 9 on the canvas)**

27. **Favourite doctors**: a saved doctor who left shows "Dr … has left <clinic>", then "Available at <clinic>" with distance, next free time, fee and *Book* for each clinic he is at now, or "Not available at any clinic right now" with *Remove*.
- **Clinic app · Team**: "Profile incomplete" and "Registration number not added" badges, a filter for each, a banner counting doctors not yet in the patient app, and an older doctor's staff record that can't be saved until national identity number, a degree and practising since are filled in.
- **Clinic app · Doctor's own Account page**: account picture upload; the profile for patients (qualifications, practising since, registration with "Registration number not added", treatments, About, languages); the patient-app checklist; and a read-only "Set by your clinic" card (specialties, masked national identity number, fee, hours, permissions).
- **Clinic app · Settings → Live queue**: late arrivals go next (token order, default) or go to the back (arrival order), with a worked example of the doctor's list in each order (tweak `lateGoToBack`).

**Still to design:** the review sheet with a star row per doctor (several doctors in one visit), the sort sheet, the review request on a completed visit (Visits), the Teeth tab's lower jaw (48–41 / 31–38, milk 85–81 / 71–75), the dark-mode pass, the family-switcher sheet, the MRN-check sheet, the ⋯ action sheet, the map view, empty, loading and error states, and the Urdu (RTL) layout check.

---

## 5. Tech Stack — Decision: **React Native (Expo) + TypeScript**

### Existing clinic app (`D:\flexicaai`)
Next.js 16 (App Router) · React 19 · TypeScript strict · zod · Drizzle ORM · PostgreSQL · custom session auth (bcrypt + `sessions` table) · local file storage · AiSensy WhatsApp · Anthropic Claude · self-hosted Linux + nginx.

### Why React Native over Flutter here
| Factor | React Native (Expo) | Flutter |
|---|---|---|
| Language | **TypeScript — same as clinic app** | Dart — new language for the team |
| Code sharing | **Reuse zod schemas, API types, phone normalization, date/money helpers** directly | Must rewrite all models/validation in Dart |
| Skills | Team already writes React components | Learn new widget system |
| Single API contract | One `shared/` package of types used by both backend and app | Types duplicated and can drift |
| Performance / UI | More than enough for a booking/records app | Slightly smoother animations — not important here |
| OTA updates | **Expo EAS Update** — push JS fixes without store review | Needs store release (Shorebird as add-on) |
| Builds | EAS Build in the cloud — iOS builds without owning a Mac | Needs a Mac for iOS |

Flutter would be the pick only for a team that already knows Dart, or for an app heavy on custom graphics. Neither applies here.

### Stack
| Layer | Choice |
|---|---|
| Mobile app | **Expo (React Native) + TypeScript**, Expo Router (file-based routes, like Next.js App Router) |
| UI | NativeWind (Tailwind for RN, same classes as the web app) + a small component kit |
| Server state | TanStack Query (caching, retries, offline-friendly) |
| Local state | Zustand (selected patient, auth) |
| Forms / validation | react-hook-form + **zod (shared schemas)** |
| Secure storage | expo-secure-store (tokens) |
| Maps & location | react-native-maps + expo-location; distance query in PostgreSQL (lat/lng already on clinics) |
| Push | expo-notifications (FCM/APNs) |
| Login verification | **WhatsApp only.** The patient SENDS the code to the central FlexicaAI number (inbound, free) and the server receives it through the **WhatsApp Cloud API** webhook (Meta direct, not AiSensy). No SMS provider and no outbound OTP. |
| Reminders / updates | **Push notifications (free)**; WhatsApp utility templates only for patients without the app |
| Backend API | **New route handlers inside the existing Next.js app**: `src/app/api/patient/v1/*`, logic in `src/core/patient-portal/` |
| Patient auth | Bearer token (opaque, SHA-256 hashed in DB) — same pattern as the existing `sessions` table, but a separate `patient_sessions` table. Not cookies. |
| Files | Existing `core/integrations/storage` + short-lived signed download URLs |
| AI | **Claude Haiku 5.5** (`claude-haiku-5-5`) via the server's existing `core/ai/prompt-runner` (see section 3a) |
| Voice input | **On-device speech recognition** (`expo-speech-recognition`) first; self-hosted Whisper (Speaches) as fallback. No audio stored. |
| Builds / releases | EAS Build + EAS Submit + EAS Update |
| Crash reporting | Sentry |

---

## 6. Backend — Patient API (draft endpoints)

### Auth
```
POST /auth/challenge             { mobile, deviceId } → { challengeId, code, waLink, expiresAt }
GET  /auth/challenge/{id}        poll → pending | verified (+ accessToken, refreshToken) | expired
POST /auth/pin                   set / change PIN
POST /auth/pin/login             { mobile, pin, deviceId }
POST /auth/refresh
POST /auth/logout

(webhook) POST /api/whatsapp/webhook   existing inbound route; add "LOGIN <code>" handling
```
### Patients (linked to the mobile number)
```
GET  /me/profiles                         patient rows for this phone, grouped by clinic
POST /me/members                          add family member (app-side until first booking)
POST /me/members/{id}/link                { patientIds[] } "these are both me" (merged view)
POST /me/profiles/{patientId}/unlock      { mrn } first-time record access check (§2.8)
GET  /patients/{id}                       profile
PUT  /patients/{id}                       update profile (allergies, blood group…)
```
### Discovery
```
GET /clinics?city=&lat=&lng=&radiusKm=&specialization=&q=     city by default; radiusKm only when the patient picks it; q also returns other cities' name matches (§2.3)
GET /clinics/{id}
GET /doctors?q=&specializationId=&city=&clinicId=&lat=&lng=&availableOn=&sort=recommended|rating|distance|earliest|fee
GET /cities                               the cities with FlexicaAI clinics (city picker; location → nearest city)
GET /doctors/{id}                         profile: qualifications, experienceYears (worked out from practisingSince), registrationChecked, treatments, photo, about, languages (§2.11)
GET /specializations
GET /doctors/{id}/slots?clinicId=&date=
```
### Appointments
```
POST   /appointments/hold                 { doctorId, clinicId, slotStart } → holdId (5 min)
POST   /appointments                      { holdId, patientId, visitType, reason, attachments[] }
GET    /appointments?patientId=&status=
GET    /appointments/{id}
PATCH  /appointments/{id}/reschedule      { slotStart } same doctor; checkDoctorSlot; cutoff + limit (§2.9)
PATCH  /appointments/{id}/cancel          applyAppointmentStatus; cutoff (§2.9)
GET    /appointments/{id}/queue-status
```
### Records
```
GET /patients/{id}/visits
GET /patients/{id}/prescriptions          (+ /{rxId}/pdf)
GET /patients/{id}/treatment-plans        (+ /{planId})
GET /patients/{id}/reports
GET /patients/{id}/invoices
```
### AI (Ask Flexica)
```
POST /ai/conversations                    { memberId, clinicId? } → new conversation for that member
POST /ai/conversations/{id}/messages      { text } → answer (+ inScope, urgency, slot request); 429 when over a limit or in cooldown
GET  /ai/limits                           messages left today, cooldown until
GET  /prescriptions/{rxId}/explainer      stored explanation (generated once)
```
Each call checks, in order: the member belongs to the account → the profile is unlocked (for medical data) → `data_consent` → clinic feature switch → account/device limits and cooldown.

### Notifications
```
POST   /devices                           register the push token (expo-notifications)
DELETE /devices/{id}                      on logout
GET    /notifications                     the in-app list (every push is stored)
PATCH  /notifications/{id}/read
```
### Reviews (§2.10)
```
GET    /review-requests                   open requests for the account's members (completed visits, ≤ 14 days)
POST   /review-requests/{id}/snooze       Not now (asks once more) | /decline  Don't ask
GET    /review-chips?doctorId=            core chips + the doctor's specialty chips, by star band
POST   /reviews                           { appointmentId, memberId, doctorRating, clinicRating, clinicAspects, chips[], comment, nameShown, contactMe }
PATCH  /reviews/{id}                      edit, within 7 days
GET    /doctors/{id}/reviews?stars=&cursor=   published only; average hidden below 5 reviews
GET    /clinics/{id}/reviews?stars=&cursor=
```

**Security rule on every endpoint:** the `patientId` requested **must** have `patients.phone` equal to the logged-in account's verified phone, belong to a clinic with the patient app enabled, and (for records) be unlocked. This blocks one user from reading another family's records.

---

## 7. Changes Needed in the Existing Clinic Application

> **Progress is tracked in the clinic repo:** `D:\allFlexicaAiApps\flexicaai\docs\patient-app-clinic-changes.md` (ids like PA-APT-2, status Done / Partly / To do, and a dated log). This section is the design; that file says what is built.

> **First look at `D:\flexicaai` (not yet a full review):** the system already has tables and tests for `patients`, `clinics` + `cities` (clinic geo / location tests exist), doctor specialties, `appointments` + `appointment_sources`, `doctor_leaves`, clinic hours, **queue tokens**, `visits`, `prescriptions` (with a public `/p/rx/[token]` link), `treatment_plans` + items, `invoices`, `patient_payments`, `recalls`, `notifications` and WhatsApp messaging. Much of the list below may already exist and only needs exposing through the patient API. Phase 0 confirms each item.

1. **Mobile ↔ patient mapping**: `patients.phone` already exists (E.164). Add an index on `phone` for the cross-clinic lookup, and clean up any badly formatted numbers.
1a. **Per-clinic "patient app enabled" setting**, plus a reception action to **unlink a number** from a patient.
1b. **WhatsApp webhook**: handle inbound `LOGIN <code>` messages on the central FlexicaAI number (and optionally on clinic numbers). No reply is sent.
2. **Clinic geolocation** — add `latitude`, `longitude` and a full address to each clinic.
3. **Doctor schedules as slots** — working hours per doctor per clinic, slot duration, breaks, leaves/holidays, max bookings per slot.
4. **Online booking settings** per clinic/doctor — enable/disable online booking, booking window (e.g. next 14 days), cancellation cutoff, advance fee.
5. **Appointment source** field — `walk-in | phone | mobile_app`.
6. **Visibility flags** on records — which notes, prescriptions and reports patients can see.
7. **Doctor public profile** (§2.11) — qualifications, practising since (experience worked out), registration + a FlexicaAI check, treatments offered (module list with synonyms), photo, about, languages, and the "Show in the patient app" switch; entered on Add team member and the staff record.
8. **Specializations master list**.
9. **Real-time updates** — new app bookings appear on the reception dashboard (WebSocket / polling).
10. **Live queue** — nothing new to build for check-in: reception marks arrivals as today (`arrived` status, `appointments.arrived_at`), and the patient API reads the status and appointment numbers to show the queue. No QR (§2.7).
11. **Patient AI oversight** — `ai_usage` rows tagged with the patient account and member; a super-admin view of heavy users, flagged accounts and per-account AI off; patient-AI cost per clinic (and platform cost for questions with no clinic) on the P&L.
12. **Push notifications from the clinic app (§2.9)** — a core `sendPushToPatient` beside `sendWhatsAppToPatient`, called from `applyAppointmentStatus` and reschedule (confirmed, moved, cancelled, checked in, next in line), plus the 24 h / 1 h reminders in the reminders cron. Skips the WhatsApp reminder for a patient who has the app with push on. Same "clinic must be usable" check.
13. **Shared cancel / reschedule** — move the rules out of the WhatsApp handlers (`core/appointments/cancel.ts`, `reschedule.ts`) into one core function each, used by WhatsApp, the patient API and (where it applies) reception, so the three can't drift.
14. **Online cancel / reschedule settings** per clinic (clinic admin, `/clinic/settings`): cancel on/off, reschedule on/off, cutoff hours (default 2), max reschedules (default 2). Today's `whatsapp_cancel` feature stays the WhatsApp switch.
15. **"Changed by the patient" for reception** — the activity log names the patient app as the actor, and reception gets a notice (and the appointment a small "from app" mark) when a patient cancels or moves a visit.
16. **Reviews (§2.10)** — a `reviews` clinic feature (super admin / account manager, on by default); the review request after `completed` (push 2–3 h later, from a cron); `reviews` table + chips (core list + the module's `reviewChips`); the automatic check before publishing; replies (doctor replies on/off for the clinic admin); report → super admin decides; low-rating notice to the clinic admin; a Reviews page in the clinic panel and a reported-reviews list in `/admin`.

---

## 8. Data Model (key entities)

```
── New (patient app) ──────────────────────────────────────────────
PatientAccount (id, phone E.164 unique, pinHash, verifiedAt, lastLoginAt)
PatientSession (id, accountId, deviceId, tokenHash, refreshHash, expiresAt)   same pattern as `sessions`
LoginChallenge (id, phone, deviceId, code, status, expiresAt, verifiedAt, attempts)
AccountMember (id, accountId, displayName, relation, dob, gender)             app-side family member
AccountMemberPatient (memberId, patientId)                                    "these are both me" → many clinic rows
ProfileUnlock (accountId, patientId, unlockedAt)                              MRN check passed
AiConversation (id, accountId, memberId, patientId?, clinicId?, feature, startedAt)   one member per conversation
AiMessage (id, conversationId, role, text, inScope, tokensIn, tokensOut, createdAt)   deleted after 90 days
AiStrike (accountId, deviceId, reason, createdAt)                             off-topic / abusive → cooldown
AiAccountControl (accountId, aiDisabled, cooldownUntil, flaggedAt)            super-admin kill switch

── Existing (clinic app) ─────────────────────────────────────────
Patient (id, clinicId NOT NULL, mrnLabel, fullName, phone E.164, dob, gender…)  one row PER CLINIC; dob = estimated from the age reception types (§2.8)
   → found for an account by: phone = account.phone AND clinic.patientAppEnabled AND not deleted
Clinic (id, name, address, lat, lng, phone, timings, photos, isOnlineBookingEnabled)
Doctor (id, name, photo, qualifications[{degree, subject, institution, year}], practisingSince, registration{body, number, checkedAt}, treatments[], fee, about, languages[], showInApp)   experience = this year − practisingSince (§2.11)
Specialization (id, name, icon)
DoctorSpecialization (doctorId, specializationId)
DoctorClinicSchedule (doctorId, clinicId, dayOfWeek, start, end, slotMinutes)
DoctorLeave (doctorId, clinicId, date, reason)
SlotHold (id, doctorId, clinicId, slotStart, expiresAt, mobileAccountId)
Appointment (id, patientId, doctorId, clinicId, start, end, status, visitType, reason, source, arrivedAt)
Visit / Encounter (id, appointmentId, diagnosis, notes, isPatientVisible)
Prescription (id, visitId, items[], instructions, pdfUrl)
TreatmentPlan (id, patientId, doctorId, title, steps[], status, totalCost)
Report / Document (id, patientId, type, fileUrl, uploadedBy)
Invoice (id, patientId, amount, paid, status)
DeviceToken (mobileAccountId, token, platform)
Notification (id, mobileAccountId, patientId, appointmentId, title, body, type, sentAt, readAt)   in-app list; text has no medical detail
Appointment.rescheduleCount, changedByPatientAt                              for the reschedule limit and reception's notice
── Reviews (§2.10) ─────────────────────────────────────────────────
Review (id, clinicId, appointmentId UNIQUE, patientId, memberId, doctorId,
        doctorRating 1–5, clinicRating 1–5, clinicAspects {wait, clean, staff},
        chips text[], comment, nameShown, contactMe, status checking|published|returned|hidden,
        editableUntil, soft delete)                                   one per completed visit
ReviewRequest (appointmentId, memberId, sendAt, askedCount, state open|snoozed|declined|done, expiresAt)
ReviewReply (reviewId UNIQUE, authorUserId, text, editedAt)
ReviewReport (reviewId, reportedBy, reason, decision keep|hide, decidedBy, decidedAt)
Clinic feature `reviews` (super admin / account manager) · clinic setting doctorRepliesAllowed
```

---

## 9. Security, Privacy & Compliance

- HTTPS everywhere. Opaque bearer tokens (SHA-256 hashed in DB), short expiry, refresh token rotation.
- Login challenges: single-use, 5-min expiry, tied to device; sender number must equal entered number; at most 3 per phone per hour and 10 per device per day.
- Verify the WhatsApp webhook signature (`X-Hub-Signature-256`) before trusting the inbound `from` number.
- Every record request is checked against phone → patient ownership + clinic app enabled + profile unlocked (MRN).
- Signed, expiring URLs for reports/PDFs; no public file links.
- Audit log of who viewed which record.
- Encrypt sensitive data at rest; no medical data in push notification text ("You have a new report", not the diagnosis).
- Patient consent screen and privacy policy, which app stores also require.
- Account deletion option (required by Apple and Google).
- Follow local health data regulations.

---

## 10. Delivery Phases

### Phase 0 — Discovery (1 week)
- Review the existing clinic app: tech stack, DB schema, how patients, doctors, schedules and appointments are stored.
- Finalize the feature list and UI design (Figma).

### Phase 1 — MVP (≈ 6–8 weeks)
- WhatsApp login, patient selection, add family member
- Nearby clinics (list + map), search doctor / specialization
- Slot-based booking, cancel/reschedule
- Upcoming/past appointments
- Visit history, prescriptions (with PDF), treatment plans (view)
- Push notifications + appointment reminders
- Clinic-side changes from section 7 (items 1–8)

### Phase 2 — Engagement (≈ 4–6 weeks)
- Online payments, invoices
- Live queue/token (reception checks the patient in)
- Medicine reminders, follow-up prompts
- Reports/documents upload & view
- Ratings & reviews (§2.10), favorites
- Urdu language support

### Phase 3 — Advanced
- Teleconsultation, chat
- AI symptom → specialist suggestion, prescription explainer, chatbot
- Pharmacy/lab integrations, packages, insurance

> Timelines are rough estimates for a small team (1–2 mobile devs, 1 backend dev, 1 designer/QA) and depend heavily on the state of the existing backend.

---

## 11. Open Questions (to answer before building)

1. ~~What is the clinic app built with?~~ **Answered:** Next.js + Drizzle + PostgreSQL at `D:\flexicaai`. The patient API will be added there.
2. Is it a **single organization with multiple branches**, or a **platform with many independent clinics**? This affects search, branding and data separation.
3. Should app bookings be **auto-confirmed** or **need clinic approval**?
4. Do clinics use **fixed time slots** or **token/queue numbers**?
5. Is an **advance payment** needed at booking? Which payment gateway?
6. Can a patient book for a **new family member** who has never visited, and does reception verify them on arrival?
7. What can patients see: full doctor notes, or only prescription and plan?
8. Which languages are needed at launch?
9. ~~Which SMS provider is already used?~~ Resolved 2026-12-06: no SMS, WhatsApp login only (§2.1).
10. Branding: app name, logo, colors.
11. Is there a **central FlexicaAI WhatsApp number** on the Cloud API yet, or does one need registering (separate from the clinics' sender numbers)?
12. Should clinics be **opted in** to the patient app by default, or switched on one at a time?
13. Is the MRN check before opening records acceptable to clinics, or do they want something stricter or simpler?
14. Should a patient with the app (push on) stop getting the clinic's WhatsApp day-before reminder? Proposed: yes, push replaces it (§2.9).
15. **A doctor at two clinics** has two staff records. Should they be linkable as one person with one overall rating (broken down by clinic), and who links them — the super admin? Until decided, each clinic's profile has its own rating (§2.10).

---

## 12. Next Steps

1. Share the existing clinic application code or DB schema, or point to where it lives.
2. Answer the open questions in section 11.
3. Lock the MVP scope and create wireframes.
4. Set up the Flutter project plus the Patient API module and start Phase 1.
