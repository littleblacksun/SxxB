# SxxB Local Storage Mini Program Implementation Plan

> **For AI developers:** Follow this plan step by step. Each step is intentionally small and must be verified before moving on. Do not introduce cloud development, cloud functions, cloud databases, login, `openid`, token authentication, backend services, UI libraries, chart libraries, or cross-platform frameworks.

**Goal:** Build the first version of SxxB as a local-only WeChat Mini Program for recording personal expense data on the current phone.

**Architecture:** Use a native WeChat Mini Program. Pages handle presentation and user interaction; `services/expense-store.js` owns all local data operations; utilities own category, money, date, storage, and ID behavior. Data is persisted only through WeChat local storage.

**Tech Stack:** WXML, WXSS, JavaScript, WeChat DevTools, WeChat local storage APIs, page-level state, local service modules.

---

## File Structure To Create

- `miniprogram/app.js`: app initialization.
- `miniprogram/app.json`: page registration and tab bar configuration.
- `miniprogram/app.wxss`: global styles.
- `miniprogram/pages/home/`: home summary and quick entry.
- `miniprogram/pages/records/`: filtered expense list.
- `miniprogram/pages/statistics/`: text-based statistics.
- `miniprogram/pages/profile/`: default profile and local storage notice.
- `miniprogram/pages/expense-form/`: add and edit expense form.
- `miniprogram/pages/expense-detail/`: expense detail, edit entry, delete action.
- `miniprogram/components/expense-item/`: reusable expense row.
- `miniprogram/components/category-picker/`: built-in category selector.
- `miniprogram/components/amount-input/`: amount input wrapper.
- `miniprogram/components/empty-state/`: reusable empty state.
- `miniprogram/services/expense-store.js`: all local expense CRUD, filtering, summary, statistics, backup, and initialization.
- `miniprogram/utils/categories.js`: built-in category list and validation.
- `miniprogram/utils/money.js`: amount validation and cent/yuan formatting.
- `miniprogram/utils/date.js`: Beijing date formatting and day/month range helpers.
- `miniprogram/utils/storage.js`: Promise-based wrapper around local storage APIs.
- `miniprogram/utils/id.js`: local unique expense ID generation.

---

## Task 1: Scaffold Native Mini Program Project

**Files:**
- Create: `miniprogram/app.js`
- Create: `miniprogram/app.json`
- Create: `miniprogram/app.wxss`
- Create: all page folders listed above
- Create: all component, service, and utility folders listed above

- [ ] **Instruction:** Create the native WeChat Mini Program folder structure exactly as listed in this plan. Register the four tab pages: home, records, statistics, and profile.
- [ ] **Verification:** Open the project in WeChat DevTools. Confirm the Mini Program starts without build errors and the four tab entries are visible.
- [ ] **Verification:** Search the project for cloud-related strings. Confirm there is no cloud initialization, cloud function call, cloud database reference, `openid`, login token, or backend API URL.

## Task 2: Define Built-In Categories

**Files:**
- Create: `miniprogram/utils/categories.js`

- [ ] **Instruction:** Define the exact first-version category set: 外卖, 买菜, 水果, 购物, 交通, 饮料, 娱乐, 学习, 其他. Provide category listing and category validation behavior for other modules.
- [ ] **Verification:** Confirm the category list contains exactly nine entries in the expected order.
- [ ] **Verification:** Confirm valid category checks accept all nine built-in categories and reject an empty category, an unknown category, and a renamed category.

## Task 3: Define Money Handling Rules

**Files:**
- Create: `miniprogram/utils/money.js`

- [ ] **Instruction:** Implement amount validation, yuan-to-cent conversion, cent-to-yuan formatting, and display formatting. Store money only as integer `amountCent`.
- [ ] **Verification:** Confirm `20`, `20.5`, and `20.50` are accepted and stored as integer cents.
- [ ] **Verification:** Confirm empty input, zero, negative numbers, non-numeric input, and more than two decimal places are rejected with a clear validation result.
- [ ] **Verification:** Confirm formatted display always shows two decimal places.

## Task 4: Define Date Handling Rules

**Files:**
- Create: `miniprogram/utils/date.js`

- [ ] **Instruction:** Implement date formatting, current Beijing time helpers, natural day range calculation, natural month range calculation, and `YYYY-MM` month parsing.
- [ ] **Verification:** Confirm the current day range includes records from today and excludes yesterday and tomorrow.
- [ ] **Verification:** Confirm the month range for `2026-06` starts at June 1, 2026 and ends before July 1, 2026.
- [ ] **Verification:** Confirm invalid month strings are rejected.

## Task 5: Wrap Local Storage APIs

**Files:**
- Create: `miniprogram/utils/storage.js`

- [ ] **Instruction:** Create a Promise-based wrapper for reading, writing, and removing local storage values. Support default values when a key does not exist.
- [ ] **Verification:** In WeChat DevTools, write a sample value, read it back, remove it, and confirm the default value is returned after removal.
- [ ] **Verification:** Simulate a storage read failure if DevTools supports it, or temporarily force the wrapper failure path. Confirm callers receive a clear error result instead of a silent failure.

## Task 6: Generate Local Expense IDs

**Files:**
- Create: `miniprogram/utils/id.js`

- [ ] **Instruction:** Add local expense ID generation using the required `exp_${timestamp}_${random}` pattern and provide a uniqueness check against existing records.
- [ ] **Verification:** Generate 100 IDs and confirm every ID starts with `exp_`.
- [ ] **Verification:** Confirm no duplicate ID appears in the 100 generated IDs.
- [ ] **Verification:** Confirm a collision with an existing record ID is detected and regenerated.

## Task 7: Initialize Local Expense Store

**Files:**
- Create: `miniprogram/services/expense-store.js`

- [ ] **Instruction:** Add local storage initialization for `sxxb_expense_records`, `sxxb_storage_meta`, and `sxxb_expense_records_backup`. Store `schemaVersion` as `1`.
- [ ] **Verification:** Clear Mini Program storage, open the app, and confirm the records key is initialized as an empty array.
- [ ] **Verification:** Confirm metadata contains `schemaVersion`, `initializedAt`, and `updatedAt`.
- [ ] **Verification:** Close and reopen the Mini Program. Confirm initialization does not overwrite existing records.

## Task 8: Implement Create Expense Behavior

**Files:**
- Modify: `miniprogram/services/expense-store.js`

- [ ] **Instruction:** Add local create behavior with validation for amount, category, remark length, and expense time. Save new records to `sxxb_expense_records` and update metadata.
- [ ] **Verification:** Create a valid expense and confirm it appears in local storage with `id`, `amountCent`, `category`, `remark`, `expenseTime`, `createdAt`, and `updatedAt`.
- [ ] **Verification:** Confirm invalid amount, invalid category, too-long remark, and invalid time are rejected and do not change local storage.
- [ ] **Verification:** Confirm the backup key is updated before the main records key changes.

## Task 9: Implement List, Filter, Sort, And Pagination

**Files:**
- Modify: `miniprogram/services/expense-store.js`

- [ ] **Instruction:** Add list behavior with optional month filter, optional category filter, descending expense-time sort, total count, page, and page size.
- [ ] **Verification:** Seed records across two months and confirm a month filter returns only records from that month.
- [ ] **Verification:** Seed multiple categories and confirm category filtering returns only the selected category.
- [ ] **Verification:** Confirm records are sorted newest first.
- [ ] **Verification:** Confirm page size 20 returns at most 20 records and page 2 returns the next records.

## Task 10: Implement Detail, Update, And Delete

**Files:**
- Modify: `miniprogram/services/expense-store.js`

- [ ] **Instruction:** Add detail lookup by ID, update by ID, and delete by ID. Updates must reuse the same validation rules as create.
- [ ] **Verification:** Confirm detail lookup returns the correct record for an existing ID.
- [ ] **Verification:** Confirm detail lookup for a missing ID returns a record-not-found result.
- [ ] **Verification:** Update a record and confirm only that record changes while its original `createdAt` remains unchanged.
- [ ] **Verification:** Delete a record and confirm it no longer appears in detail, list, home summary, or statistics.

## Task 11: Implement Home Summary And Statistics

**Files:**
- Modify: `miniprogram/services/expense-store.js`

- [ ] **Instruction:** Add home summary behavior for today total, month total, and recent 3 to 5 records. Add statistics behavior for today total, month total, and category amount ranking.
- [ ] **Verification:** Seed records for today, this month, and a previous month. Confirm today total only includes today.
- [ ] **Verification:** Confirm month total only includes the current month.
- [ ] **Verification:** Confirm recent records are newest first and limited to the configured count.
- [ ] **Verification:** Confirm category ranking is sorted from highest amount to lowest amount.

## Task 12: Build Reusable Display Components

**Files:**
- Create: `miniprogram/components/expense-item/`
- Create: `miniprogram/components/category-picker/`
- Create: `miniprogram/components/amount-input/`
- Create: `miniprogram/components/empty-state/`

- [ ] **Instruction:** Build small reusable components for expense rows, category selection, amount input, and empty states. Keep each component focused on display and user interaction only.
- [ ] **Verification:** Render each component in at least one page and confirm it displays without layout errors.
- [ ] **Verification:** Confirm `expense-item` displays amount, category, optional remark, and expense time.
- [ ] **Verification:** Confirm `category-picker` exposes only the nine built-in categories.
- [ ] **Verification:** Confirm `empty-state` appears when a page has no records.

## Task 13: Build Home Page

**Files:**
- Create or modify: `miniprogram/pages/home/`

- [ ] **Instruction:** Build the home page with today total, month total, recent records, “记一笔” entry, and “全部记录” entry.
- [ ] **Verification:** With no data, confirm totals show zero and an empty state or no recent list appears.
- [ ] **Verification:** After adding records through the store, confirm totals and recent records refresh when returning to home.
- [ ] **Verification:** Confirm tapping “记一笔” navigates to the add form.
- [ ] **Verification:** Confirm tapping a recent record navigates to the detail page.

## Task 14: Build Add And Edit Expense Form Page

**Files:**
- Create or modify: `miniprogram/pages/expense-form/`

- [ ] **Instruction:** Build a shared form page for adding and editing expenses. It must include amount, category, remark, expense time, and save action.
- [ ] **Verification:** Open add mode and confirm the expense time defaults to the current time.
- [ ] **Verification:** Save a valid expense and confirm it persists after closing and reopening the Mini Program.
- [ ] **Verification:** Try invalid amount, missing category, too-long remark, and invalid time. Confirm each case shows a clear error and does not save.
- [ ] **Verification:** Open edit mode and confirm the existing record values are prefilled.

## Task 15: Build Expense Detail Page

**Files:**
- Create or modify: `miniprogram/pages/expense-detail/`

- [ ] **Instruction:** Build the detail page with amount, category, remark, expense time, created time, edit entry, and delete action.
- [ ] **Verification:** Open detail for an existing record and confirm every field matches local storage.
- [ ] **Verification:** Open detail for a missing record ID and confirm the page shows a record-not-found state.
- [ ] **Verification:** Tap edit and confirm navigation to edit mode with the same record ID.
- [ ] **Verification:** Tap delete, cancel the confirmation, and confirm the record remains.
- [ ] **Verification:** Tap delete, confirm the confirmation, and confirm the record is removed.

## Task 16: Build Records Page

**Files:**
- Create or modify: `miniprogram/pages/records/`

- [ ] **Instruction:** Build the records page with month filter, category filter, paginated list, pull-to-refresh, and load-more behavior.
- [ ] **Verification:** With records in multiple months, confirm selecting a month changes the list correctly.
- [ ] **Verification:** With records in multiple categories, confirm selecting a category changes the list correctly.
- [ ] **Verification:** Confirm pull-to-refresh reloads the first page from local storage.
- [ ] **Verification:** Seed more than 20 records and confirm load-more appends the next page without duplicating records.

## Task 17: Build Statistics Page

**Files:**
- Create or modify: `miniprogram/pages/statistics/`

- [ ] **Instruction:** Build the statistics page using text and lists only. Show today total, month total, and category ranking.
- [ ] **Verification:** Confirm no chart library is installed or referenced.
- [ ] **Verification:** Seed known category totals and confirm the ranking order and displayed amounts are correct.
- [ ] **Verification:** Confirm the page refreshes after adding, editing, or deleting records.

## Task 18: Build Profile Page

**Files:**
- Create or modify: `miniprogram/pages/profile/`

- [ ] **Instruction:** Build the profile page with default avatar, default nickname “本地用户”, about text, and local storage notice.
- [ ] **Verification:** Confirm the page does not request avatar or nickname authorization.
- [ ] **Verification:** Confirm the page clearly states that data is only stored on the current phone.
- [ ] **Verification:** Confirm there is no data export, import, clear-all, cloud sync, or login entry.

## Task 19: Add App-Level Refresh Behavior

**Files:**
- Modify: page files that display expense data
- Modify: `miniprogram/services/expense-store.js` only if needed

- [ ] **Instruction:** Ensure home, records, statistics, and detail pages reload relevant data when returning from add, edit, or delete flows.
- [ ] **Verification:** Add a record and return to home, records, and statistics. Confirm all affected values update.
- [ ] **Verification:** Edit a record and confirm updated values appear on detail, records, home, and statistics.
- [ ] **Verification:** Delete a record and confirm no page still shows stale deleted data.

## Task 20: Add Local Data Recovery Behavior

**Files:**
- Modify: `miniprogram/services/expense-store.js`
- Modify: `miniprogram/utils/storage.js`

- [ ] **Instruction:** When main records data is missing or malformed, attempt to recover from the backup key. If recovery fails, fall back to an empty array with a user-visible warning.
- [ ] **Verification:** Manually corrupt the main records key in DevTools and confirm the app recovers from backup.
- [ ] **Verification:** Corrupt both main and backup records and confirm the app does not crash.
- [ ] **Verification:** Confirm the user sees a clear storage warning when recovery fails.

## Task 21: Final Constraint Audit

**Files:**
- Review: entire repository

- [ ] **Instruction:** Audit the implementation against the approved constraints.
- [ ] **Verification:** Search the repository and confirm there are no references to cloud development, cloud functions, cloud databases, `wx.cloud`, `openid`, login token, Spring Boot, Node backend API, Taro, uni-app, Vant, ECharts, Redux, or MobX.
- [ ] **Verification:** Confirm all expense persistence uses the local storage service module.
- [ ] **Verification:** Confirm page files do not directly manipulate storage keys.

## Task 22: End-To-End Acceptance Test

**Files:**
- Review: full Mini Program

- [ ] **Instruction:** Run the complete first-version user journey in WeChat DevTools and on at least one real device if available.
- [ ] **Verification:** Add one valid expense.
- [ ] **Verification:** Close and reopen the Mini Program and confirm the expense still exists.
- [ ] **Verification:** Edit the expense and confirm all pages reflect the new values.
- [ ] **Verification:** Filter by month and category and confirm the record appears only when it should.
- [ ] **Verification:** Confirm statistics update after add, edit, and delete.
- [ ] **Verification:** Delete the expense and confirm the deletion requires confirmation.
- [ ] **Verification:** Confirm the profile page explains local-only storage.

## Task 23: Documentation Update

**Files:**
- Review and modify if needed: `memory-bank/design-document.md`
- Review and modify if needed: `memory-bank/tech-stack.md`
- Review and modify if needed: `AGENTS.md`

- [ ] **Instruction:** Update documentation only if implementation decisions differ from the current approved documents.
- [ ] **Verification:** Confirm documentation still states the project is local-only and does not use cloud services.
- [ ] **Verification:** Confirm file paths in documentation match the implemented project structure.
- [ ] **Verification:** Confirm any newly added test or development commands are documented in `AGENTS.md`.

---

## Completion Criteria

- The Mini Program runs in WeChat DevTools.
- Users can create, view, edit, delete, filter, and summarize local expense records.
- Data persists after closing and reopening the Mini Program on the same device.
- Money is stored as integer cents and displayed as two-decimal yuan amounts.
- No cloud service, backend service, login, `openid`, or token logic exists.
- Every task above has been completed and verified.
