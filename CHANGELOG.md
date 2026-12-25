# 📋 Changelog

Every update to SCADALGERIA, newest first. Times are in Algeria time (UTC+1).

## 📅 25 December 2026 · 09:33

A much faster first load, smoother formula and script editing, and better reliability.

### 🚀 Improved

- ⚡ **Loading:** opening SCADALGERIA for the first time now downloads less than half as much, so it starts faster, especially on a slow or mobile connection.
- 🌍 **Languages:** the app only downloads the language you use. If a language cannot be loaded, a clear message tells you what to do.
- 🔧 **Reliability:** SCADALGERIA recovers by itself from more kinds of short interruptions.

### 🛠️ Fixed

- ✍️ **Formula, trigger and script editors:** in full screen, suggestions now open right where you type.
- 🖼️ **Designer:** if an image state saved long ago is no longer supported, the message now tells you to choose a new image.

## 📅 24 December 2026 · 11:30

🔧 Maintenance and reliability improvements.

## 📅 24 December 2026 · 10:55

Clearer invoices, the same language order everywhere in the app, and filters that keep up with you.

### 🚀 Improved

- 🧾 **Invoices:** text always stays at its normal, readable size. Longer invoices continue on a second page.
- 💰 **Base price:** invoices now show what the Base subscription costs on its own, with each upgrade listed below it, so the total is easy to follow.
- ➕ **Upgrade invoices:** a short note explains that you only pay for the added capacity, not for the Base subscription again.
- 🌍 **Languages:** language menus now always use the same order: English, Arabic, French, Chinese.
- ✍️ **Wording:** invoice texts are clearer and more consistent in all four languages, including amounts written in words in Arabic and French.

### 🛠️ Fixed

- 🔎 **Filters:** quickly switching a filter back to its previous value now always works, in Audit, Alarms, Connections, Reports and Billing.

## 📅 23 December 2026 · 22:04

Clearer emails in your language, simpler billing, a better mobile layout, and many small fixes across the platform.

### ✨ New

- 📧 **Emails in your language:** emails now come in English, French, Arabic or Chinese, and follow your light or dark theme.
- 📂 **Pick up where you left off:** SCADALGERIA reopens the last project you used. If you only have one project, it opens by itself.
- 🔄 **Audit:** a Refresh button now sits next to Clear filters.
- 🧮 **Formula editor:** `LIKE` and `NOT LIKE` are now suggested as you type, and formulas, triggers and scripts share the same suggestions and help.

### 🚀 Improved

- 💳 **Billing:** the price updates by itself as you change your plan. The extra "Calculate final price" step is gone.
- 🧾 **Pro forma invoices:** they now use the invoice language from your billing profile, and list only the capacity you are adding.
- 🏠 **Billing address:** the field has three lines and can be resized, and invoices keep your line breaks.
- 📱 **On your phone:** tabs and filters are arranged in two columns, page titles stay on one line, and the Historian toolbar fits on a single line.
- ⏳ **Loading:** only the part of the page that is changing shows as loading, with a single progress bar.
- 🌍 **Wording:** many texts are shorter and clearer in all four languages.
- 🎨 **Look and feel:** dialogs, icons and drag and drop now behave the same way across pages.

### 🛠️ Fixed

- 🏷️ **Workspace names:** the name of a deleted workspace can be used again right away, and choosing a name already in use shows a clear message.
- 🖊️ **Designer:** selecting several objects now shows their position, size and rotation together.
- 🔢 **Formulas:** `abs` on a whole number now gives a whole number.
- 🔌 **Connections:** opening another connection no longer skips your unsaved changes. You are asked to save or discard them first.
- 🚨 **Alarms:** your name no longer appears twice on messages you send in incident details.
- 📜 **Audit:** projects created automatically with a new workspace are no longer shown as created by an unknown person.

### 💡 Good to know

- **Joining text in formulas:** adding two texts now joins them, so `'1' + '2'` gives `'12'` instead of `3`. If one of your formulas adds numbers stored as text, please check it.
