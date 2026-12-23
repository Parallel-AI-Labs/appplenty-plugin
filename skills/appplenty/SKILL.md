---
name: appplenty
description: How to build, check and publish full-stack web apps with the AppPlenty tools. Use whenever the user asks to build, change, fix or publish an app in AppPlenty, or asks about the data people saved in one.
---

# Building apps with AppPlenty

You write the app; AppPlenty stores it, runs it, holds its data and hosts it.

## Workflow

1. **Find the company.** Call `companies_findCompanies` first. Every other tool takes a `companyId`.
2. **Find or create the app.** `app_builder_listApps`, or `app_builder_createApp` with `appType` "external" for anything customers use. Give the user the `editorUrl`: they can watch the app change there.
3. **Read the guides before the first change.** `skills_getSkill` with `app-builder-editing`, then `app_builder_getAppGuide` for each part you use: tables, server, external-app, ai.
4. **Set up the data.** `app_builder_createAppTable`. Choose the scope deliberately: anything visitors submit, such as bookings, orders and contact requests, uses scope `backend` so other visitors cannot read it.
5. **Write the files.** Send everything a change needs in one `app_builder_writeAppFiles` call. Use `app_builder_editAppFile` for small changes.
6. **Run it.** `app_builder_checkApp` returns a screenshot and every error. Fix what it reports, check the phone size too, and show the user the screenshot.
7. **Publish only when the user says so.** `builder_publishApp`, then `builder_getPublishStatus` until it is idle. Give the user the link.

## Rules

- Put prices, rules and payments in the app's backend (`/server/index.ts`), never only in the page.
- For limited places such as time slots, use a unique column and let the table refuse the second one.
- Never ask the user for passwords or API keys in chat. They save keys for the backend in the AppPlenty editor.
- If something that goes through the backend fails, read `app_builder_getAppServerLogs`.
- `app_builder_revertAppRevision` undoes one change; `app_builder_restoreAppVersion` puts the whole app back.
- Don't invent facts about the user's business. Ask, or leave a clearly marked placeholder.
