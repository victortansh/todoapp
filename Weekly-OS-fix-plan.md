# Plan: fix and simplify Weekly OS

Artifact: Weekly OS (slug 3a91966f-a62e-4f21-8100-8b37764f4ca4), version reviewed 1795928755-4f1c.
Nothing has been changed yet. Each step is one `edit_version` on the live version, so it can be rolled back.

Updated: the Kanban section is removed, and the 37 open reflections are archived. Both choices were confirmed.

## Step 0: Inspect and back up the data (read-only)
- With the `db_*` tools, list every `commitments` row and note:
  - the `B-xx` rows (no week) and their status;
  - undecided Missed rows (no `carriedTo`, no `decision`) from W39 onward;
  - rows whose `carriedTo`, `followUpRow` or `promotedTo` points at an ID that no longer exists.
- List every `reflections` row with status `open`. Confirm the count is 37 and save their IDs to `Weekly-OS-open-reflections-backup.json` in this folder, so the change can be undone.
- Check whether the Sunday session task or any other automation reads `reflections.status`, so the new status does not break it.

## Step 1: Remove the Kanban, keep the decisions
Delete:
- HTML: the whole `#sec-kb` section (header, week nav, quick-add form, Add card form, board, footnote).
- CSS: every `kb*`, `kcol`, `kc`, `kid`, `kb-t` and `kempty` rule. Keep `.addform`, because Add task and the edit forms use it.
- JS: `renderKb`, `kbCols`, `kbCard`, `kbUpdate`, `kbPromote`, `kbCarry`, `kbJump`, `kbToggle`, their click, input and submit listeners, and the `renderKb()` call in `draw()`.
- The `kanban:"backlog"` handling in the edit-week code, and the `kanban` field written on new rows.

Port to "Open from earlier weeks":
- The section lists Open rows from earlier weeks, plus undecided Missed rows from W39 onward. This is the same Missed set the Kanban backlog showed, but not limited to last week.
- Each Missed row gets the decision buttons that lived in the Kanban:
  - a due-date input, defaulting to the Saturday of this week;
  - **Carry**, which creates a new row in this week with `carried+1`, then sets `carriedTo` and `decision:"Do"` on the old row;
  - **Delegate**, which sets status Delegated;
  - **Drop**, which sets status Dropped.
- Rule kept: a row carried twice shows only **Do (new date)**, **Delegate** and **Drop**, so there is no third carry without a decision.
- The tracker's "Add to This week" button also asks for a new date on a third carry.
- Open rows keep the Done, Missed, Delegated and Dropped buttons.

Existing `B-xx` backlog rows:
- Set `archive:true` on each. Nothing is deleted, in line with the no-delete rule.
- Ideas now enter through This week > Add task.

Check:
1. The page loads with no console errors and no Kanban section.
2. A Missed row from last week shows in Open from earlier weeks.
3. Carry it with a new date and see a new row in This week, with the old row linked.
4. Delegate and Drop work on a test row.
5. The Archive shows the `B-xx` rows without a week-less crash.

## Step 2: Archive the 37 open reflections
- Set `status:"archived"`, plus `archivedAt` and `archivedDate`, on each of the 37 rows. Answered and skipped rows are not touched.
- Change `renderRef()` so that:
  - the queue still shows only `status==="open"`;
  - the Answered log shows only `answered` and `skipped`. Today it shows every non-open status, so without this change archived rows would appear as "Answered" with a blank answer;
  - the badges (`q-n`, `rl-n`) count the same filtered lists.
- Auto-generated questions with the same ID (`W…-RD-n`, `W…-RS-n`) are written only if the row is missing or still open, so archived ones will not come back.
- Check: the queue shows 0 waiting, and the Answered log has the same entries as before. To undo, set the saved IDs back to `status:"open"`.

## Step 3: Make writes safe
- ID collisions: create new rows with a create-only write, or re-read and retry on a collision. Never overwrite an existing doc.
- Week change in the edit form: update the week in place and keep the ID. This removes the `set(new)` then `delete(old)` renumbering that orphans `carriedTo`, `followUpRow`, `promotedTo` and the avoid pick. (`kbPromote` is gone with the Kanban.)
- Check: change a task's week and confirm the ID, links and avoid pick survive. Add two tasks quickly from two tabs and confirm neither is lost.

## Step 4: One definition of "closed"
- Add a single `isClosed(r)` helper and a short label under the scoreboard saying what it counts.
- Decision needed: is a Delegated task closed? Done plus Delegated (scorecard and header today) or Done only (Coaching scoreboard today). Recommended: Done plus Delegated.
- Check: W49 shows identical T1 and T2 counts in the This-week scorecard, header and Coaching scoreboard.

## Step 5: Retire the stale resilience prompt
- Day 30 was 10 Nov. Change the prompt to a debrief (what stuck since then, what to keep practising) and drop "before Day 30".
- Stop auto-generating the weekly read once the course is closed out. Keep the manual "Read again" button.
- Decision needed: weekly, monthly or archive. Recommended: monthly.

## Step 6: Smaller fixes (one version)
- Escape `data-act` and the other unescaped attributes.
- Add `role="status"` to the toast and arrow-key navigation to the tabs.
- Raise the touch targets to at least 44px.
- Debounce `render()` so about 10 snapshot callbacks collapse into one frame.
- Remove the duplicate `reviews` subscription.
- Optional: collapse the Scorecard, Weekly log and Archive on the This-week tab.

## Order and risk
1. Step 0, then Step 1, Step 2, Step 3 and Step 4 as separate versions.
2. Step 5 after the decision.
3. Step 6 as one version.

Step 1 removes the most code, and Step 3 changes how rows are written. Test both on a throwaway row first. After each version, open the page and check the console. Step 2 changes data, so the saved ID list in Step 0 comes first.

## Decisions still open
1. Is Delegated closed? (Recommended: yes.)
2. Resilience read: weekly, monthly or archive? (Recommended: monthly.)
3. Do the optional collapse of the Scorecard, Log and Archive in Step 6?
