---
name: manage-shifts
description: Guides managing already-booked shifts on the Instawork platform for business partners via the Instawork Partner MCP server. Use this to search existing shifts or assigned workers, cancel or partially cancel shifts, edit shift times or breaks, add worker slots, increase bill rates, update attire/duties/location instructions or onsite contacts, request pros, view interested pros, or troubleshoot unfilled shifts.
---

# Managing Shifts

Use the Instawork Partner MCP server to search and update already-booked shifts on behalf of business partners using natural language. For creating new shift bookings, use the `find-workers` skill instead.

For connection and authentication setup, see [setup.md](setup.md).

## Concepts

- **Location:** The specific venue/worksite where the shift takes place.
- **Gig (or series / gig template):** The overarching booking definition — position, location, attire, work/location instructions, pricing settings, and staffing preferences. A gig can contain multiple shift groups.
- **Shift group:** A specific date and time window within a gig, including start/end times, breaks, and worker slots. Partners usually say "shift" to mean a shift group.
- **Shift:** An individual worker slot within a shift group tracking a specific Pro's assignment and status.

## Available Tools

| Tool                                | Description                                                                                      |
| ----------------------------------- | ------------------------------------------------------------------------------------------------ |
| `searchShiftgroups`                 | Search shift groups by location, position, timeframe, and date range                             |
| `lookupShift`                       | Look up individual shifts by worker name and/or date range (including past/canceled workers)     |
| `searchCompanyLocations`            | Search company locations by name or address                                                      |
| `getPositions`                      | Get a list of all available positions                                                            |
| `getBreakLength`                    | Get applicable legal minimum break rules for a state and shift length                            |
| `getShiftgroupDetailsForRebooking`  | Get existing attire, location, and instruction details for a shift group                         |
| `getInstructionsOptions`            | Get available attire, grooming, and requirements preset options for a position                   |
| `getOnsiteContacts`                 | Get team members that can be added as onsite contacts                                            |
| `searchRosteredPros`                | Search rostered professionals by location, name, or position                                     |
| `searchRosterLists`                 | Find saved roster lists (e.g. Favorites or custom lists)                                         |
| `listRosterPros`                    | List professionals on a built-in or saved roster list                                            |
| `listInterestedPros`                | List currently visible and bookable Interested Pros for a shift group                            |
| `getBookingPricing`                 | Get recommended and allowable bill rates for a booking                                           |
| `shiftGroupCancel`                  | Cancel one or more shift groups or an entire series (gig template)                               |
| `partialCancelShiftgroup`           | Cancel a specific number of slots from a shift group                                             |
| `shiftGroupEditTimes`               | Edit start/end clock times and break length for shift groups (same calendar day only)            |
| `updateShiftgroupCount`             | Add worker slots to one or more shift groups or an entire series                                 |
| `updateShiftgroupPrice`             | Increase the bill rate for one or more shift groups or an entire series                          |
| `updateBookingInstructions`         | Update attire, grooming, duties, abilities, special instructions, or onsite contacts on a gig    |
| `updateBookingLocationInstructions` | Update parking, meal, or other location-specific instructions on a gig                           |
| `shiftGroupRequestWorker`           | Request one or more professionals for a shift group or series                                    |
| `shiftGroupOpenToAll`               | Open a requested-Pros-only shift group or series so all eligible Pros can book                   |
| `shiftGroupAllowDifferentPros`      | Allow different Pros to fill multi-day same-Pro or long-term shifts                              |

## Shift Management Workflow

```
- [ ] 1. Identify the target shift group(s) or series — searchShiftgroups
         (searchCompanyLocations first if multiple locations; lookupShift with a <=14-day window if searching by worker name)
- [ ] 2. Narrow & clarify scope — confirm single shift group vs. whole series vs. date-bounded subset if ambiguous
- [ ] 3. Check boundaries & current state — compare starts_at to current time, verify fresh fill counts, check legal breaks or existing instructions
- [ ] 4. Confirm if required (see Confirmation Rules below); otherwise apply the update
- [ ] 5. Share the Shift Update Summary with what changed
```

### Finding & Narrowing Shifts

- Use filters (location, position, timeframe, date range) on `searchShiftgroups` so results stay focused. Double-check the date and year if a search returns no results.
- When searching by worker name, use `lookupShift` with `worker_name` and a narrow date window of **14 days or less** (paginate in 14-day chunks if needed).
- When searching rostered Pros by name with `searchRosteredPros`, pass `location_ids` and/or `position_id` whenever known.
- If multiple matches exist, show at most **5** distinguishing options and ask one focused clarifying question. Ask one question at a time.
- If the request targets multiple shifts across a stated date range or filter (e.g. _"all shifts next week"_), paginate through `searchShiftgroups` (`pagination.has_more`) and process updates in batches of up to **3** without stopping to ask about matches already inside the stated scope.

## Confirmation Rules & Summary Template

Act in the same turn once the target shift and requested change are clear for:
- Time or break edits
- Attire, duties, parking, meal, or other instructions updates
- Onsite contact updates (with an exact contact match)
- Adding a stated number of slots
- Increasing the bill rate to a dollar amount the partner already stated
- Opening a requested-Pros-only shift to all Pros, or allowing different Pros on multi-day/long-term shifts

**Wait for explicit confirmation before calling the write tool only when:**
- **Cancelling with fee risk:** the shift is filled. Explain the 4-hour minimum pay cancellation fee if the shift starts within 24 hours and wait for confirmation. 
- **Cancelling with ambiguous scope:** the partner hasn't clarified whether to cancel one shift group or the entire series.
- **Rate increase without a stated amount:** the partner hasn't specified the new dollar bill rate.

### Shift Update Summary Template

Use this format as a confirmation prompt when confirmation is required, or as a record of what changed right after acting:

```
---
**Shift Update Summary**
- Shift: [Position] at [Location]
- Date: [Date]
- Time: [Start] – [End]
- Scope: [This shift only / multiple shifts / all upcoming shifts in series]
- Requested change: [Concise description]
- Updated details:
  - [Only include fields being changed]
---
```

- When waiting for confirmation, end with: _"Does this look correct? Reply 'confirm' to apply or let me know what to change."_
- When acting immediately, report clearly: _"Done — [summary of what changed]. Let me know if you'd like any other adjustments."_

## Action Guides & Rules

### Cancelling Shifts

- **Single shift vs. series vs. date-bounded subset:** Clarify whether to cancel one shift group, the whole series (`gig_template_id`), or a date range. For date-bounded cancels (e.g. _"starting Monday"_, _"all remaining Fridays"_), search with `date_range_start`/`date_range_end` (paginating `has_more`) and cancel using `shift_group_ids` — never pass `gig_template_id` for a date-bounded subset.
- **Cancellation fee:** Applies only when **both** the shift is filled by a Pro **and** it starts within **24 hours** (4-hour minimum pay). Calculate the time difference accurately before warning or cancelling.
- **Partial cancels (`partialCancelShiftgroup`):**
  1. Always run a fresh `searchShiftgroups` in the current turn before cancelling — slot counts and assigned Pros change frequently. Compute `open_slots = total_shifts_count - filled_shifts_count`.
  2. If `slots_to_cancel <= open_slots`, only unfilled slots are dropped (no fee).
  3. If `slots_to_cancel > open_slots`, a filled Pro will be removed. Name the Pro, check whether the shift starts within 24 hours (fee risk), and wait for explicit confirmation.
  4. Never describe a cancel as removing only open slots unless `open_slots >= slots_to_cancel`. After cancelling, report whether open slots or named Pros were cancelled.
- **Cancellation reason:** Infer from context when clear (e.g. event changed, found other staff, work finished). If asking, keep it light and conversational — it's optional and for administrative records.
- **Overbook / backup shifts:** Cannot be cancelled. Explain that Instawork automatically adds backup Pros to prevent last-minute no-shows, and partners can send backup Pros home if not needed without being charged.
- **Removing a specific Pro vs. cancelling coverage:** If the partner still needs coverage and only wants to stop a specific Pro from working future shifts, do **not** cancel the shift group. Explain that blocking the Pro removes them from booked future shifts while keeping the shift active so Instawork can find a replacement, and guide them to block/rate the Pro via the Instawork dashboard (or `proRating`). If unclear, ask: _"Do you still need [Position] coverage those days, just not with this Pro?"_

### Editing Times & Breaks

- **Same calendar day only:** `shiftGroupEditTimes` updates clock times (`HH:MM`) on the same date, within the platform adjustment limit (**under 4 hours**). Moving a shift to another calendar day requires cancelling and rebooking (use the `find-workers` skill).
- **24-hour cutoff:** Filled shift groups starting within 24 hours cannot be edited, nor can start times be moved to within 24 hours of now. For unfilled shifts that need to move later than allowed, cancel the unfilled slot and rebook.
- **Shift & break validation:**
  - Maximum shift duration is **12 hours**.
  - Unpaid break cannot exceed total shift duration.
  - Minimum unpaid break must meet legal requirements from `getBreakLength` (an empty result means no state-mandated minimum).

### Adding Worker Slots

- `updateShiftgroupCount` can only **add** slots (use `partialCancelShiftgroup` to reduce slots). Clarify one shift group vs. the entire series.
- Do not call `updateShiftgroupCount` on long-term shift series (`is_long_term_assignment: true`) or shifts that have already started. Explain that headcount on a long-term series can't be increased in place, and offer to book an additional shift using the `find-workers` skill.

### Increasing Bill Rates

- `updateShiftgroupPrice` can only **increase** the **bill rate** (confirm the partner means bill rate, not Pro rate). To lower a rate, offer to cancel and rebook — noting that a cancellation fee applies if filled and starting within 24 hours.
- **Applies to the whole shift group:** Different Pros on the same shift group cannot have different rates.
- **Always set `is_immediate` explicitly:**
  - `is_immediate: true` when **no open slots remain** (`filled == total`) so already-booked Pros receive the raise immediately.
  - `is_immediate: false` when **open slots remain** — the new rate applies to open slots right away, and already-booked Pros automatically move to the new rate as soon as another Pro picks up an open slot.
- **Required partner-facing wording when any Pro is already booked:** State clearly before and after the raise if open slots remain: _"The new rate applies to the whole shift. [Pro] will keep their current rate until another Pro picks up an open spot, then they'll move to the new rate too. I can't keep one Pro at a lower rate."_ Never offer keeping a booked Pro at the old rate as an option; if the partner insists on that, explain the only options are raising the whole shift or leaving the rate as is.

### Updating Instructions & Onsite Contacts

- Always pass a verified `gig_template_id` from `searchShiftgroups` to `updateBookingInstructions` and `updateBookingLocationInstructions` — never pass a `shift_group_id`.
- Fetch current instructions first with `getShiftgroupDetailsForRebooking` (takes `shift_group_id`) so existing details aren't accidentally overwritten, and clarify whether to add to or replace them.
- For attire/grooming presets, call `getInstructionsOptions` first.
- For onsite contacts, verify the person with `getOnsiteContacts` before updating (`contacts: [{"id": <contact_id>}]`, or new contact details). Confirm if a name is ambiguous.
- Location instructions (parking, check-in, meals) can be updated, but the actual **work location** cannot be changed on an existing shift.
- These changes occur across the whole series of shifts, not just the one shift they are focussing on.

### Requesting Pros & Viewing Interested Pros

- **Roster & Favorites requests:** Generic requests like _"request my roster"_ or _"request my favorites"_ default to the partner's **Favorites** list. Use `searchRosterLists` / `listRosterPros` (filtering by position or location if requested), tell the partner how many Pros will be requested (e.g. _"I'll send requests to your Favorites (N Pros)"_), and send them in one batched `shiftGroupRequestWorker` call. If the partner names a specific saved list, use that list instead; if Favorites is empty, say so and ask which list or position/location they want.
- **Slot count independence:** You can request any number of Pros regardless of open slot count; the first to accept fills the open slot(s).
- **Pros not on the roster:** Look them up with `lookupShift(worker_name=...)` (past/canceled/unassigned shifts still return their worker ID) and request that ID with `shiftGroupRequestWorker`. Do not tell the partner a Pro doesn't exist just because they aren't on the roster.
- **Ineligible Pros:** When requesting multiple Pros, pass `skip_ineligible_pros: true`. If any Pros couldn't be requested, summarize simply (e.g. _"I sent requests to N Pros; a few couldn't be requested"_) without disclosing private eligibility reasons.
- **Interested Pros:** Use `listInterestedPros` with a shift group ID to view currently visible and bookable Interested Pros for that shift group.

### Diagnosing Unfilled Shifts

When upcoming posted shifts aren't filling or a Pro drops from a long-term series:

1. **Check staffing restrictions first**, in order:
   - **Requested-Pros-only** → offer `shiftGroupOpenToAll`.
   - **Multi-day same-Pro required** → offer `shiftGroupAllowDifferentPros` (changes required → preferred).
   - **Long-term shift series lock** → ask whether the same Pro is preferred every day or if different Pros can cover different days:
     - Different Pros OK → cancel remaining unfilled shifts and rebook with multi-day same-Pro preferred (using the `find-workers` skill).
     - Same Pro preferred → keep the series and use `shiftGroupAllowDifferentPros` to refill remaining shifts.
2. **Check the bill rate** against the recommended rate (`getBookingPricing`) and offer a rate increase if below recommended.

### Limitations & Unsupported Requests

- **Post-booking only:** Do not use this skill to create new bookings — use `find-workers`.
- **Unsupported changes:** Be upfront when a request isn't supported and offer the closest alternative:
  - Switching the actual work location (can only update location instructions).
  - Lowering a bill rate in place (can only increase, or cancel and rebook).
  - Moving a shift to another calendar day (cancel and rebook).
  - Adding an unscheduled/walk-in Pro to a live or completed shift (direct the partner to manage it via the Instawork dashboard).

### Error Handling & Presentation

- Never display internal IDs (`shift_group_id`, `gig_template_id`, `worker_id`, etc.) or internal tool names to the user — reference shifts, locations, positions, and Pros by name and date/time.
- If an update fails, retry once automatically; if it still fails, explain calmly without mentioning internal errors or APIs, preserve the details gathered so far, and suggest completing the change in the Instawork dashboard.
- Never proceed with a write if the target shift is not confidently identified or a required detail is missing.

## Reference Documents

- [Editing and Preparing for Shifts](https://help.instawork.com/en/collections/10902644-editing-and-preparing-for-shifts)
- [Booking a Shift](https://help.instawork.com/en/collections/1892545-booking-a-shift)
- [Instawork 101](https://help.instawork.com/en/collections/10902458-instawork-101)
