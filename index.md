---
layout: default
title: Due Something
description: Planner with Persistent Alerts - Until It’s Done
---

# Support

### Need help with Due Something? You're in the right place.

## Frequently Asked Questions

### Why am I not getting notifications?

- Start at **Settings → Notifications → Notification Status** in the app. It tells you what's scheduled and, if the system won't show Due Something's alerts, exactly what's stopping them — with a button that takes you to the setting that fixes it. A warning triangle appears on the row when that's the case, so you don't have to go looking. See _How do I check my notifications are working?_
- Or go to **Settings → Due Something → Notifications** on your device and make sure notifications are allowed.
- A task needs a due date to alert. Tasks with a date but no time alert at your **Default Due Time** (set in the app's Settings — 8:00 AM unless you've changed it).
- Several tasks due the same day with no time all alert together at that time, unless you spread them out: **Settings → Notifications → Stagger Notifications** sends the first at your Default Due Time and each one after it 1, 3, 5, or 10 minutes later, oldest task first. Each task's row shows the time it will alert. Tasks with a time of their own aren't moved.
- Focus modes can silence alerts. By default Due Something's alerts are time-sensitive and break through Focus — you can restrict that to only **Emergent** tasks in the app's Settings.
- iOS limits how many alerts an app can schedule ahead, so opening the app now and then keeps the queue topped up. Due Something also refreshes in the background when iOS allows it — if **Background App Refresh** is switched off for Due Something, or Low Power Mode is on, the alerts already scheduled still arrive but no new ones are added until you open the app. Notification Status tells you when that's what's happening.
- If a task is waiting for a place (see _Can I snooze a task until I get somewhere?_), its alerts are paused until you get there or its safety net runs out.
- If you set **Create Alarm** on a task, that's a separate thing from its notifications and needs its own permission — see _My alarm didn't go off_.

### Why do I keep getting alerts for the same task?

That's Due Something doing its job — overdue tasks are re-notified until you complete them, so nothing slips through. You're in control of how persistent it is:

- Change the resend interval, or turn off **Resend Indefinitely** and set a limit, in the app's **Settings → Notifications**.
- Give an individual task its own schedule with **Custom Snooze** in the task editor.
- Use a snooze option on the alert to quiet a task for a while, or **Mark Complete** to finish it.
- To keep nights quiet, use a Focus or Scheduled Summary in iOS **Settings → Notifications**; Due Something's alerts respect them like any other app's.

### What does Emergent mean?

It's a step above flagged, for the few things that genuinely can't wait. Turn it on in the task editor — it's offered once a task has a due date — and the task shows a red exclamation mark in its row.

- If you've set alerts to break through Focus for **Emergent Only** rather than every task, these are the ones that get through.
- You can toggle Emergent on several tasks at once from Agenda — see _Can I change several tasks at once?_
- Emergent marks sync to your other devices.

### What is Create Alarm?

A real alarm — the kind that rings through Silent mode and Focus, with the system alarm sound and a Stop button — for the few tasks a notification isn't enough for.

It's in the task editor, just below **Emergent**, and appears only when a task has a **Date**, a **Time**, and **Emergent** all turned on. Those three together are what makes an alarm appropriate, so it can't be set by accident.

- The alarm rings at the task's due time, including any snooze you've applied.
- **Stopping the alarm doesn't complete the task.** It still appears in your lists and still gets its normal reminders.
- A repeating task gets an alarm for its current occurrence; completing it moves the alarm on to the next one.
- The first time you turn it on, iOS asks for permission to set alarms. This is separate from notification permission.
- Your ordinary Due Something notifications carry on as well — an alarm is added to them, not a replacement for them.

Alarms are on iPhone and iPad. Your choice is remembered on the Mac and syncs, but macOS has no alarm to set.

### My alarm didn't go off

- Check that the task still has **Date**, **Time**, and **Emergent** on. Turning any of them off clears the alarm.
- Check alarm permission in **Settings → Due Something**. Each device asks separately, so allowing it on your iPhone doesn't cover your iPad.
- An alarm has to be in the future. Setting one for a time that has already passed won't ring.
- If the task saved but the alarm couldn't be set, Due Something says so at the time rather than failing quietly.

### Can I snooze a task until I get somewhere?

Yes. On an overdue task, open the snooze menu and choose **Snooze Location**, then **Until I Arrive** or **Until I Leave**, and pick a saved place. The task moves to a **Waiting for Location** section in Agenda and stays quiet until you get there, then becomes due right away.

- Set up your places in **Settings → Snooze → More Options → Location-Based**. Your saved places sync to your other devices.
- You can also add one there and then: **New Location…** appears under both **Until I Arrive** and **Until I Leave**, and opens the map so you can pick a place without leaving the task. It's saved with your other places when you confirm it, and the task starts waiting for it straight away. It's in the batch snooze menu and the swipe snooze menu too.
- Allow Location access — **Always** is best so it works in the background. If Location access is turned off, Due Something tells you when you try to snooze to a place.
- If you choose **Until I Arrive** for a place you're already at, the task wakes within a few seconds.
- The **Safety Net** in the same screen re-notifies you after a set time (one hour unless you change it) if you haven't reached the place, so nothing waits forever.
- To cancel a wait, tap the location icon on the task and choose **Stop Waiting**. Snoozing the task any other way also ends the wait.

### Can I snooze until a place from a notification?

Yes. In **Settings → Snooze → More Options → Location-Based**, turn on **Show in Notifications** and choose one place and direction. That option then appears on every reminder notification and the Lock Screen, above Mark Complete.

### Can I snooze a task to a specific date or time?

Yes. Open the snooze menu and choose **New Date/Time**, below Location. Set a date, a time, or both:

- **A date only** — the task moves to that day and keeps its own time of day.
- **A time only** — the task stays on its own day and moves to that hour.
- **Both** — the task moves to exactly that moment.

It works on a selection too: select tasks in Agenda, tap the alarm icon, and choose New Date/Time. Leaving one half out is what makes this useful in bulk — pick a time only, and ten tasks spread across the week each move to that hour on their own day.

A task with a date but no time stays that way when you move it to another date; choosing a time is what gives it one. Turn the option off under **Settings → Snooze → More Options → Snooze to Date/Time**.

### Why isn't my location reminder triggering?

Location reminders rely on Apple's Core Location services, which need permission to work reliably:

- Go to **Settings → Privacy & Security → Location Services → Due Something** and make sure it's set to **Always** (not "While Using") if you want reminders to trigger while the app is in the background.
- Make sure Location Services are turned on system-wide (**Settings → Privacy & Security → Location Services**).
- Arrival/departure alerts can take a minute or two to trigger due to how iOS manages background location — this is expected behavior, not a bug.
- The same applies to tasks snoozed until a place.

### Does a location alert change when a task is due?

Yes. A task with a location alert comes due at its due date **or** when you reach the place, whichever happens first. Arriving early makes it due there and then; if you never go, the original due date still stands. Nothing is lost either way.

This is different from **Snooze Location** above, where a task has no due moment at all until the place — or its safety net — wakes it.

### How do I check my notifications are working?

**Settings → Notifications → Notification Status** answers it in one place. It reads what's actually set up on your device rather than what the app intended, so what you see is what will happen:

- **Next Alert** — when the next one is due, and which task it's for.
- **Alerts Queued** — how many are set up out of the number iOS allows an app to hold at once.
- **Tasks Covered** — how many of your dated tasks have an alert waiting. If it's fewer than all of them, that's normal: iOS only holds so many at a time, so the furthest away are set up as the nearer ones go off. Nothing is lost.
- **Last Topped Up** — when Due Something last rebuilt the queue. **Refresh Notifications** rebuilds it immediately.

If the system won't show alerts at all — notifications turned off, never allowed, delivered quietly, or allowed with **Banners** and the **Lock Screen** switched off — a warning at the top of that screen says which, and takes you to the setting that fixes it.

### Can I be notified when someone changes a shared list?

Yes. Mark the list as shared: turn on **Shared List** in its List Info, or in **Settings → List: Tasks & Events → Shared Lists**, which lists all your lists. Then choose at the top of that page what you want to hear about: **New Tasks & Events**, **Edited**, **Deleted**, and **Completed**. All four are on to start.

It works for a calendar you share too: turn it on in the calendar's settings, and you'll hear when someone adds, changes or deletes an event. Your phone can't tell apps which calendars are shared, so you mark them yourself.

Due Something checks when you open the app and from time to time in the background, so these come within a few minutes rather than instantly. Several changes at once come as one notification per list. Changes you make yourself in Due Something, on any of your devices, don't notify you; changes you make in Apple's Reminders or Calendar apps can't be told apart from other people's, so they do. Turning on Shared List also switches off Fetch Link Titles for that list, so other people's tasks stay as they wrote them. Lists synced from a calendar never fetch link titles: their titles come from Calendar.

### Can I keep a list's tasks without being notified?

Yes. Open the list's **List Info** and, under **Notifications & Review**, set **Notifications** to **Mute**. Its tasks still show in the list and the calendar, and still show as overdue and count toward the app icon badge, but they don't alert you. Tasks marked **Emergent** still alert.

**Duration** sets how long: **Always** keeps the list muted until you change it, or pick a time, from minutes to months, after which it turns itself back on. Tasks that came due while it was muted alert when the mute ends.

A calendar's list has its alert choices in the same place: **Default** follows **Calendar Defaults**, **At Time of Event** and **Notify Earlier** are for this calendar alone, and **Mute** works as above. Events that show as events never alert in Due Something; only Calendar alerts you about them.

### If I travel, do my alerts move?

A task with a time doesn't move. Due at 3:00 PM means that exact moment wherever you are, so flying somewhere doesn't shift it forward or back by the time difference.

Tasks with a date but no time work the other way, because your **Default Due Time** is a time of day rather than a fixed moment. Those follow the clock where you are — you'll get them at 8:00 AM local — from the next time you open the app after landing. The **Daily Briefing** is the same kind of thing, and follows the local clock straight away.

### What is the Daily Briefing?

One notification each morning at your Default Due Time with the day's tasks and events, and how many tasks are overdue. It's skipped on days with nothing planned and nothing overdue. Turn it off in **Settings → Notifications → Daily Briefing**.

Tap it to see your day in order: overdue tasks first, then all-day items, then everything with a time. Tap a task or event for its details, check a task off with its circle, tap **Snooze** to give it a new date or time, or tap **Make Task** to turn an event into a task. You can also open it any time from the **•••** menu in **Agenda**.

It follows the lists and calendars you show in Agenda. Muted lists are left out of the notification but still show in the briefing.

### Where does tapping a notification take me?

To **Agenda**, with the task near the top. The Daily Briefing opens its own sheet with the day's tasks and events. Tapping the body of an alert never completes or changes anything — use the notification's own buttons to snooze or complete.

### What does the number on the app icon count?

Your choice, in **Settings → Look & Feel → Icon Badge**:

- **Overdue** — tasks whose time has passed. This is the default.
- **Due Today** — everything due today, whether or not its time has come.
- **All Scheduled** — every task with a due date, however far off.
- **Today's Date** — the day of the month, like a calendar. It changes at midnight by itself; if you haven't opened the app for a week, open it once to bring the date up to date.

The first three rise and fall as you add and complete tasks. A task waiting on a place isn't counted by any of them, because it has no due moment until the place wakes it.

### Can I use Due Something in light or dark mode?

Yes — **Settings → Look & Feel → Appearance**:

- **System Default** — follows your device, which is how it starts.
- **Light Mode** and **Dark Mode** — the app stays as you set it, whatever the rest of the device is doing.

The change takes effect straight away, including on anything already open. It's one of the settings that can be kept the same on all your devices — see _Can I choose what syncs?_

### Can I change the app icon?

Yes — **Settings → Look & Feel → App Icon**. Besides the default there are Blue, Green, Yellow, Orange, Red, Purple, and Multicolor. The choice belongs to each device rather than syncing, so your iPhone and iPad can differ.

- On iPhone and iPad it changes the Home Screen icon. Notifications can keep showing the previous icon until you restart the device — an iOS issue the app can't work around.
- On the Mac it changes the Dock icon while Due Something is running. Finder and notifications keep the default icon.
- The Apple Watch app always uses the default icon.

### What are the small badges on list icons?

They mark what kind of list it is, in the lists drawer (and the Mac sidebar):

- **Calendar** — a calendar's list
- **Gears** — a smart list
- **Two panes** — a Multi-List
- **Two people** — a list you've marked **Shared List** in its List Info
- **Lock** — a list shared with you as view only, or the list of a read-only calendar (birthdays, holidays, subscriptions)

A list can be more than one of these, such as a calendar you share. Its List Info shows them all under the name, in **List Type**, with the one on its icon highlighted. Due Something picks one for you: view only first, then shared, then calendar. Tap another to show that one instead, or **Off** for no badge. Your choice syncs to your other devices.

### Can I change the color of the task circles?

Yes. In **Settings → Look & Feel → List View**, **Task Circles** is **List Color** (each circle takes its list's color) or **Gray**.

### Can I change Agenda's icon?

No — it's a calendar page showing today's date, in the drawer, the widget, and on Apple Watch, and turns over at midnight. You can still rename Agenda and change its color in its List Info.

Agenda used to be called **Scheduled**. If you renamed it yourself, your name is kept.

### Voice dictation isn't working

Voice dictation uses Apple's Speech Recognition, which needs both microphone and speech recognition permissions:

- Go to **Settings → Due Something** and confirm both **Microphone** and **Speech Recognition** are enabled.
- Speech Recognition also requires an internet connection on some devices, depending on your settings.

### Can I go straight from one task to another?

Yes. With a task open, tap another one in the list behind it and Due Something saves the first and opens the second in its place. The task you're editing is highlighted in the list, so you can see where you are.

The list stays live while the editor is open — you can scroll it to find what you want next.

If the first task can't be saved — an empty title, a permission still to grant, or a conflict to review — it stays open so nothing is lost. A task you haven't changed, or one in a list you can only read, switches without writing anything.

### Can I put a new task aside while I check something?

Yes. On iPhone and iPad, swipe New Task or New Event down (or tap **X** and choose **Minimize**) and it shrinks into a small bar at the bottom of the screen with its title. Look through your lists, then tap the bar and it opens again exactly as you left it. To throw it away, tap **✕** on the bar or swipe the bar sideways; either way it asks first.

You can minimize several. They stack on top of each other like a rolodex; swipe up or down on the stack to flip through them. They stay on your device, even after you close the app, until you save or discard them. An empty New Task or New Event just closes.

On a Mac, New Task opens in its own window, so you can drag it wherever you like and keep using your lists behind it.

### Why don't my notes show in the list?

Since 1.8, lists show just each task's title and details, without its notes, so they stay easy to scan. To show the notes (and the links in them) under each title again, turn on **Settings → Look & Feel → List View → Show Notes**. A task's notes are always in its editor, and a task with a link still shows the link icon by its title.

### How do I attach a photo or document to a task?

Tap the paperclip next to the Notes field in the task editor — you can take a photo, scan a document, pick from your photo library, choose a file, or make a drawing. Taking photos or scanning needs camera permission (**Settings → Due Something → Camera**). Picking from your library uses Apple's photo picker, which only shares the photos you select — Due Something never sees your library. Files up to 25 MB can be attached. Tap an attachment to view it full-screen or mark it up. A task with attachments shows a small paperclip in its row, with a count when there's more than one. To see the attachments themselves, turn on **Settings → Look & Feel → List View → Show Attachment Previews**: a thumbnail appears at the right of the task, with up to two more stacked behind it when there are several.

### Do attachments sync between my devices?

Yes. Photos, scans, drawings, and files you attach on one device appear on your others through your iCloud account. Until a file has finished downloading, the attachment shows a cloud icon and "Waiting for iCloud" — tap it to try again if it's taking a while. Attachments count toward your iCloud storage; if it's full, new attachments stay on the device where you added them until space is freed, and Due Something tells you once.

### Can I add attachments on my Mac?

Yes. In the task editor, tap the paperclip next to Notes to add a photo from your library or choose a file. Take Photo, Scan Document, and Drawing are available on iPhone and iPad only. On the Mac, clicking an attachment opens it in its default app, such as Preview.

### Can I share or print a task?

Yes. The share button in the task editor turns a task into a PDF — its title, due date, list, location, repeat, marks, link, notes, and a page for each attachment. From there you can send it, save it to Files, or print it.

You can do it for several tasks at once too: select them in a list, tap the share icon, and choose **Export as Separate PDFs** or **Export as One PDF**, which adds a cover page listing them all.

### What is the Mac menu bar item?

A small panel that lives in your menu bar, so Due Something is one click away without switching apps. The icon shows your overdue count, and clicking it opens Agenda in miniature — the same grouping, with your events among the tasks (click one to open it in the app), snooze and complete on each task, and a field at the top for adding a task or an event. A task you complete there stays crossed out for a few seconds, as it does in Agenda, so you can uncheck it.

Once a calendar is switched on, type an event in the field as you'd say it — "Lunch with Sam Friday 1–2pm at Cafe Rio". A **Task | Event** slider appears under the field, already on the one it sounds like, with the time, the place and the calendar it's going to. Click the other one to change it, then press Return. An event needs a day: without one, New Event opens in the app so you can choose it.

To show the calendar above your tasks, click **•••** and choose **Day**, **Week**, **Month** or **Year**. **Hide Calendar** in the same menu puts it away.

All of it is under **Settings → Mac Only**:

- **Menu Bar Item** turns it on and off.
- **Menu Bar Icon** is the **Checkmark**, **Today's Date** (a calendar page that changes each day) or the **App Icon**.
- **Show Menubar Window** sets a keyboard shortcut that opens it from any app.
- **Start at Login** opens Due Something when you log in.
- **Hide Mac App in Dock** keeps the app running in the menu bar alone, with no Dock icon. It needs the menu bar item switched on, since that becomes the only way back in.

### Can I narrow down what a list shows?

Yes, in any of them. Open the options menu (the **…** button) and choose **Filter by Tags**. Switch on the tags you want to see — the default ones (**Alarm**, **Emergent**, **Flagged**, **Location**, **Repeating Task**, **Calendar**, **Links**, **Attachments**, and **Reminder** if you've switched it on) and any of your own — and the list updates behind as you go; the menu stays open while you pick. Pick more than one to widen the net. While any filter is on, a filter button sits beside **…** so you can change them in one tap. **Clear All** turns them all off and puts the button away (it reads **Close** when none are on). On a Mac, **Filter by Tags** is a submenu that closes after each pick. Each matches the tag shown on a task's row, so what you filter by is what you can see. A tag switched off in Settings → List: Tasks & Events → Tags isn't offered here.

This works in Agenda, in any of your own lists, in All, in Completed, and in Recently Deleted. Deleted tasks are matched on what was saved with them when they were deleted, and past completions in Completed on the marks the task had when it was completed. Completions from before version 1.4 only match **Repeating Task**.

Turn them all off to go back to everything. Switching lists clears them.

### What happens when I check off a task?

It stays where it is, crossed out, for about five seconds — the same time an Undo lasts — and then leaves the list. Uncheck it before then and it's as if you never checked it. Leaving the list moves it along straight away. Checking off several in a row keeps them all in place until you stop, so nothing shifts under your finger.

This is the same in every list: Agenda, your own lists, All, Flagged, Alarms, Location, smart lists you've made, and the Mac menu bar panel. With VoiceOver or Switch Control on, crossed-out tasks stay until you leave the list, so there's time to reach them.

A repeating task's next date appears straight away, beside the crossed-out one. Unchecking the crossed-out one takes the new date away again.

### Can I see when I last completed a repeating task?

Yes. Open the task: **Last Completed**, just under Repeat, shows when you last finished it. Tap it for every time it's been completed and how many times that is.

Past completions also appear in **Completed** among your other finished tasks, in date order, with a small repeat symbol. A list with **Show Completed** on shows its own, and so does a smart list you've made that includes completed tasks. Tap one to see its details, or swipe it to remove it from your history — which also takes it out of the Due Something Report — with an Undo in case you didn't mean to. Your history syncs across your devices.

Completions from before version 1.4, or made in Apple's Reminders app, are matched to a task by its title and list, so renaming a task leaves its earlier completions out of Last Completed.

### Can I change several tasks at once?

Yes. Open the options menu (the **…** button) in a list, in Agenda, or in Completed, and choose **Select**. Tap the tasks you want and a bar appears at the bottom with what you can do to them:

- **In any list, and in Agenda** — snooze (including Smart Presets, a location, or a new date and time), flag, mark Emergent, set a location alert, move to another list, share as a PDF, complete, or delete.
- **In Completed and Recently Deleted** — restore or delete.

The snooze button offers the same durations as a single task's snooze: your **Static** intervals or **Adaptive**'s suggestions, whichever **Settings → Snooze → Select Mode** is set to, with the Smart Presets and other options alongside.

Snoozing a task that has no date gives it one — the time you snooze it to. Marking an undated task **Emergent** gives it the current date and time, since Emergent only means anything against a deadline. A task that already has a date keeps it.

The bar shows five buttons at a time; if you have more than that turned on, slide it sideways to reach the rest.

Choose which buttons appear at all in **Settings → List: Tasks & Events → Batch Select Options**. Turn one off and it leaves every bar that had it. With all of a list's buttons off, Select leaves that list's menu, since there'd be nothing to do with a selection.

Tap **Edit** on that screen to drag the buttons into the order you want instead; the checkmark saves it. The order you set is used in every selection bar, whichever way round it's drawn.

Tap the **✕** on the bar to finish. On iPad and Mac, the sidebar button in the top corner turns into an **✕** while you're selecting, which does the same. With a keyboard, **⌘⇧K** completes the selection and **⌘⌫** deletes it. Completing or deleting a selection can be undone from the toast that follows.

### Can I change what swiping a task does?

Yes — **Settings → List: Tasks & Events → Swipe Actions**, or **Customize → Swipe Actions** in any list's options menu. Each direction has three positions, and you can put Complete, Flag, Emergent, Location, Snooze, Share, Duplicate, Move, or Delete in any of them, or leave a position empty. The one nearest the row's edge is what a full swipe does.

**Completed** and **Recently Deleted** have their own swipes, set on the same screen: two positions each way, each one **Delete**, **Restore**, or empty. They start with Delete on one side and Restore on the other. A past completion can't be restored, so it only offers Delete.

While a row's swipe buttons are showing, the row is highlighted, so it's clear which task they belong to.

### Can I see my calendar's events with my tasks?

Yes. Go to **Settings → Calendar Connect → My Calendars** and switch the calendar on. Due Something makes a list named and coloured like it and asks how to show its events:

- **Show Events** shows them as events: in the calendar's list, in Agenda among your tasks, and in the calendar views. An event has a bar in the calendar's colour where a task has its circle. Nothing is copied into Reminders, and only Calendar alerts you. Events leave the list once they're over.
- **Turn Events into Tasks** makes every event a task too, which alerts, can be snoozed and checked off, and shows in Apple's Reminders. See "How does syncing with a calendar work?" below.

Change your mind any time with **Turn Events into Tasks** in the calendar's settings (tap its name in My Calendars). Turning it off asks whether to **Keep as Tasks** or **Delete Tasks**; your events stay in Calendar either way.

If you move an event to another calendar, a task you made from it follows it there. With Turn Events into Tasks, the old calendar's task goes to Recently Deleted, and the new calendar shows the event its own way.

Tap an event to see it, then the pencil to change it; the change goes straight to Calendar. Swipe it, or press and hold, to act on it (see _Can I change what swiping an event does?_). A task you add to the calendar's list yourself stays an ordinary task. Events also show in Agenda, All, the **Events** widget and on Apple Watch, and Siri includes them. In Apple's Reminders the list shows only its tasks.

### Do calendars I switch on show on my other devices?

Yes, once each device can see the calendar. Switch a calendar on in one place and, with iCloud Sync on, Due Something switches it on everywhere. The first time, a new iPhone, iPad or Mac asks for access to your calendars; choose **Allow Full Access**. The calendar's account also has to be set up on that device, under the same name. If it's missing, add it in **System Settings → Internet Accounts** on the Mac, or in the Calendar settings on iPhone and iPad. Until then the calendar's list there says **Calendar Not on This Mac** (or iPhone, or iPad).

If a device has two calendars with the same name in the same account, the list may ask **Which Calendar Is This?** Tap the right one; the next event in each is shown to tell them apart.

Calendars you've subscribed to work the same way: each device reads them from its own Calendar app. Keep the subscription in iCloud and it's on all of them.

### Can I change what swiping an event does?

Yes — **Settings → List: Tasks & Events → Swipe Actions**, then **Events** at the top. It works like the task swipes: three positions each way, and the one nearest the row's edge is what a full swipe does. **Show Action Title** there is for events only. Choose from:

- **Make Task** opens New Task filled in from the event. Or have it make the task straight away: **Default Notify Earlier** uses the calendar's own setting, and **Custom Notify Time** sets how long before the event it alerts.
- **Join Meeting** opens its Zoom, Meet, Teams or other meeting. It only shows on events that have one.
- **Directions** opens your maps app. It only shows on events with a location.
- **Share** makes a PDF of the event.
- **Duplicate** puts copies on other days (see below).
- **Move** puts the event in another calendar you've switched on. For a repeating event, only that one moves. An event with guests can only move within the same account, so nobody is left off it.
- **Open in Calendar** and **Delete**, which asks first.

Press and hold an event for the same choices.

### Can I copy a task or event to other days?

Yes. Open it and tap **Duplicate**, then tap every day you want a copy on and tap the checkmark. You can also choose **Duplicate** as a swipe in **Settings → List: Tasks & Events → Swipe Actions**.

Each copy keeps the same time, list, notes, tags, attachments and alerts. Copies don't repeat, and an event's guests aren't invited to them. You can pick today or any later day.

### How do I see or edit a task or event?

Tap it. It opens laid out to read: its list and tags, when it is and how long until then, its notes with working links, and previews of its attachments. Tap the **pencil** to edit it, and the checkmark to save. **X** while editing goes back without saving, and asks first if you changed anything.

If it has an online meeting (Zoom, Google Meet, Teams, Webex, FaceTime and others), there's a **Join** button, whether the link is in the notes, the location, or the event's link. If it has a street address or a place picked on the map, you'll see a map; tap it to open the place in your maps app. If people are invited, **Invitees** lists them with their answers; add or remove people in the Calendar app.

### How do I turn an event into a task?

Swipe the event right and tap **Make Task**, or tap the event and choose **Make Task**. New Task opens filled in, due when the event starts. Once saved, the task takes the event's place in the list. If the event moves or is renamed, the task follows, unless you've changed that part of the task yourself; if the event is deleted, the task goes to Recently Deleted. Completing or deleting the task never changes the event. For a repeating event, Make Task makes a task for that one date.

### How do I turn a task into an event?

If the task is in a calendar's list, tap it and choose **Make Event**; it's there while you're editing the task too, and any changes you've made are saved first. New Event opens filled in with the task's title, notes, link, date and time, repeat, and place. If the task has no date or time, choose them first, or turn on **All-Day**; you can't save until you do. Once saved, the event is in your calendar and the task moves to **Recently Deleted**. Events don't have flags, tags, attachments, or snoozing, so those stay with the deleted task.

If the task is in another list, change its list to a calendar's list first. **Make Event** isn't there for calendars you can't add events to, or for calendars set to **Turn Events into Tasks**, where a task with a date is already an event.

### Can I choose where new tasks and events go?

Yes, in **Settings → List: Tasks & Events → Default Lists**. **New Tasks** can be any list, including a calendar's; **System Default** is the default list in the Reminders app. **New Events** can be any calendar you've switched on that takes new events; **Last Used** is the calendar you last added an event to. With a list open, a new task goes to that list, and with a calendar's own list open, so does a new event. You can always change it before you save.

### Can I choose which lists show in Agenda or the calendar?

Yes. Open Agenda's options menu (the **…** button) and choose **List Info**: **Agenda Lists** has a switch for each list, and **Settings → Calendar Connect → Calendar View** chooses the lists every calendar in the app shows, and whether the calendar in a list shows everything, dims the other lists, or shows that list only. All lists are on to start. A list you turn off still shows on its own, still alerts and still counts on the app icon's badge.

### Can I hide shared lists in Agenda?

Yes. Open Agenda's options menu (the **…** button) and choose **Hide Shared** to see your own schedule by itself. It leaves out every list and calendar with **Shared List** on, from Agenda, its calendar and its count. **Show Shared** brings them back. On the Mac it's also in the menu bar window's **•••** menu, and changes both. It's there once you've marked a list or calendar as shared, and each device remembers its own choice. Alerts, the app icon's badge, widgets, Apple Watch and Siri aren't affected.

### How does syncing with a calendar work?

With **Turn Events into Tasks** on, each event becomes a task kept in step with the calendar in both directions. Each refresh adds new events, updates the titles, notes, links and dates you haven't changed yourself, and moves tasks whose events were deleted to Recently Deleted. Refreshes happen when the app runs or gets background time after the interval you chose; use **Refresh Now** (under **Refresh Calendar** in the calendar's settings) to refresh straight away.

- **Editing goes both ways.** Tap one of the calendar's tasks and it opens as **Edit Event**: change its title, notes, place, dates or repeat and the event in Calendar changes too. For a repeating event you're asked whether the change covers just this occurrence or all future ones.
- **Deleting asks first.** Deleting an open task from a calendar deletes its event, so Due Something asks (**Delete This Occurrence** or **Delete All Future** for a repeating event). Completing a task never changes its event, and deleting a completed task leaves its event in Calendar.
- **Repeating events** show one task at a time. Complete it and the next date appears.
- **Read-only calendars** (birthdays, holidays, subscriptions, calendars shared with you as view-only) only sync into the app. Their events open as **View Event**: you can see everything, but changes can't be saved, since the event can't be changed in Calendar either.
- **Restore Deleted Events** (read-only calendars only) brings back tasks you deleted or moved out of the list whose events are still in Calendar, within the sync window, and resets the others to match Calendar. Completed tasks are kept. Calendars you can edit don't need it: deleting a task there deletes its event too.
- **Notify Earlier** makes an event's task come due a little before the event starts (the event itself doesn't move). Events you make in Due Something keep the alert you gave them.

- **All-day events over several days** give one task by default. Set **Calendar Defaults → All-Day Events** to **Notify Daily** and checking off today's task brings tomorrow's, until the event is over.

Switch a calendar off to choose **Keep as Normal List** or **Delete List**; your calendar is never changed either way.

Tap a calendar's name for its own settings: how far ahead to sync, **New Events** (**Ask Me** or **Add Automatically**), how often to refresh, and, under **Notifications & Review**, **Notifications** — **Default** follows **Settings → Calendar Connect → Calendar Defaults** (which also sets what newly switched-on calendars start with), **At Time of Event** has tasks fall due when the event starts, **Notify Earlier** sets this calendar's own **Move Up Due Time By**, and **Mute** stops its alerts. To stop syncing a calendar, switch it off in **My Calendars**. Read-only calendars are under **Show Read-Only Calendars** and start with three months of events. A calendar with more than 500 events ahead asks before switching on.

As a safeguard, if a refresh would remove more than half of a list's tasks at once (at least 5), it asks first — **Remove** sends them to Recently Deleted, **Keep** leaves them as ordinary tasks. A device whose calendar is still downloading, such as a new iPhone, never removes anything on its own. Renaming the calendar in the Calendar app keeps it syncing. The sync settings and which event each task came from sync through iCloud, so all your devices show the same tasks.

### What happens when new events are added to a calendar?

A calendar that shows its events just shows them. With **Turn Events into Tasks** on and **Ask Me** (the default), events added after the calendar was switched on wait for you. The list's button beside **…** shows **New Events**, and Agenda's shows every calendar's; tap it to see them by day and **Add** or **Skip** each one, or **Add All** / **Skip All**. You have a few seconds to **Undo**. Your answers apply on all your devices. A skipped event is asked about again only if it moves to another day or time. Events you make in Due Something are added without asking. Turn **Notify About New Events** on in Calendar Defaults for a notification when some arrive. Invitations you've declined, and cancelled events, never become tasks.

### Can I add events?

Yes. In **New Task**, slide to **Event** at the top. Type something like "Lunch with Sam Fri 1–2pm at Café Rio" and the day, times and place fill in. If you start typing an event in **New Task** — a time range, a time and a place, or something like "Dentist Tue 3pm" — a **Make Event** chip appears under the title; tap it to switch, keeping what you typed (✕ hides it). New Event offers **Make Task** the same way for things like "Buy milk". New Event works like a task: dictation, notes and links, a **Location** switch (set it on the map or pick one of your Saved Places), **All-Day**, **Starts** and **Ends**, **Repeat**, an **Alert** at the time of the event or at a **Custom** time, **Emergent**, **Custom Snooze**, tags, flag, and the calendar (one you've switched on in My Calendars). The event goes to that calendar. If the calendar shows its events as events, the **Alert** is Calendar's own and a **Make Task** switch also makes a task for it; with **Turn Events into Tasks** on, it becomes a task in the list by itself. Inviting people isn't available; add them in the Calendar app.

To make an all-day event that runs several days, switch on **All-Day** and set **Ends** to its last day.

Tap an event, in a list or in the calendar views, to change it with **Edit Event**.

If you delete an event, **Undo** stays on screen for about five seconds. The event leaves Calendar once that's gone, or when you leave the app.

### Can I see my week as a timeline?

Open the calendar and turn your iPhone sideways: the week shows hours down the left, events as blocks as long as they last, and tasks with a time as lines (red when overdue). A line across the week marks the time now, with a dot on today. An event that runs past midnight is cut square at midnight, and says when it ends on its last day. Swipe sideways to scroll through the days; tap the month in the corner to come back to today. Press and hold a day to see just that day, and tap the small arrow above the hours to go back to the week. Tap an event for its details or a task to open it, or drag right from the hours to pull out your tasks; swipe left on them to put them away. With the calendar closed, your list stays as you turn. Events come from the calendars switched on in My Calendars. In the pull-down calendar, events that run over several days, or past midnight, show as coloured bars; in iPhone's month view, every day has dots instead, in the colours of its items' lists.

### How does the calendar work on iPad?

In **Week**, swipe sideways to scroll smoothly through the days; the title shows the month and year. The calendar button shows today's date. While the calendar is open, the buttons for **Day**, **Week**, **Month** and **Year** come out beside it (the same icons as in its press-and-hold menu); tap the calendar button to hide the calendar and they go back into it. On iPhone, if they don't all fit, swipe them sideways for the rest. On iPhone Duo's side toolbar, two show at a time when space is short: scroll them for the others. You can also press and hold the calendar button to jump straight to a view, or choose **Agenda**. On iPhone, **Day** shows the day's timeline in place of the list: swipe for other days, tap the date for today, tap the small arrow above the hours to go back, or the calendar button to hide the calendar. On iPad and the iPhone Duo's inner display, **Show Calendar** puts the calendar beside your list in landscape and above it in portrait. There, **Month** runs on week after week as you scroll, with no gaps between months: a line in the app's color goes around this month, and a gray one separates the others. **Year** shows six months at a time and scrolls the same way; tap a day in it to open its month. In **Agenda** and a calendar's list, the list and Month scroll together: scroll the list and the month follows, scroll the month (or use its arrows) and the list goes there too. The arrows move back and forward; tap the title to come back to today. Every list has the calendar button: it shows all your tasks and events, with the list's own items bright and the rest dimmed (or everything bright, or only the list's own items: **Settings → Calendar Connect → Calendar View → In a List's Calendar**). Tap one of the list's own to jump to it and open it beside the list; tap a dimmed one to open it on its own. While a Smart List's or Multi-List's calendar is open, its tasks and events are listed under date headers, as in Agenda, and tapping a day scrolls the list to it. In a Multi-List, tap the calendar button and the two lists show as one beside (or under) the calendar; tap it again to go back to two lists. A list shown as columns becomes a list while its calendar is open, and its columns come back when you close it.

On the Mac, the window has the same calendar as iPad: beside your list, or above it when the window is taller than it is wide. Opening a task moves the calendar aside if there isn't room for both. Scroll with two fingers, or use the arrows by the title. Right-click the calendar button for the same menu as press and hold. A small window shows the iPhone's calendar instead.

### Can I put tasks without a date first?

Yes, in a list that's showing date headers: a calendar's list, a Smart List or combined Multi-List with its calendar open, or a combined Multi-List with **Date Groups** on. Choose **Sort By → Undated Items First** in its options menu, and **No Date** moves above the days. Each device remembers it for each list.

### Why does Due Something ask for Calendar access?

To show your calendars' events beside your tasks, to keep the calendars you switch on in step with their lists in both directions, and to write events: ones you create with **New Event**, changes you make with **Edit Event**, and tasks you save in a calendar's list. Decline it and everything else in the app works exactly as before.

### What happens to a monthly task on the 31st?

When you set a task to repeat monthly on the **29th, 30th, or 31st**, Due Something asks what to do in a month that hasn't got that date, under **If Day Is Missing**:

- **Last Day** — it comes due on the last day the month does have, so a task on the 31st arrives on the 30th in April and the 28th in February.
- **Skip Month** — that month is passed over and the next one with the date is used.

New repeats use **Last Day**. Tasks you set up before this choice existed keep behaving as they did, and a task already set to the last day of the month is unchanged.

A repeat you type into the title follows the same rule: typed in September, a monthly repeat on the 31st starts on September 30 rather than waiting for October 31.

The choice travels with the task, so it holds in Reminders, on your other devices, and if the task is archived and restored.

### How do I know a task is connected to a calendar?

A green calendar icon appears next to the task's title, on iPhone, iPad, Mac, and Apple Watch. It means one of two things:

- The task is an event in a calendar you've switched on in My Calendars (tasks imported by earlier versions also have a line in their notes naming the calendar).
- The task was given its own event by Add to Calendar in an earlier version.

You can show only these tasks in any list — see _Can I narrow down what a list shows?_

### Can I put a task on my calendar?

Yes. Switch the calendar on in **My Calendars**, then save the task in that calendar's list (or move it there): once it has a due date it's on the calendar, repeats included, and it opens as **Edit Event**. Moving it to another list takes it off the calendar. **Settings → Calendar Connect → Calendar Defaults → Default Duration** sets how long the event runs when the task has no end time (and how long a New Event starts out). A task with no time of day becomes an all-day event.

### Reminders aren't syncing across my devices

Due Something reads and writes directly to Apple's Reminders app, so your tasks and lists sync through Apple's iCloud.

- Make sure iCloud is signed in on all your devices (**Settings → \[Your Name\] → iCloud**).
- Confirm **Reminders** is toggled on under iCloud settings on each device.
- Give it a few minutes — iCloud sync isn't always instant.
- To check right away, tap **Sync Now** in **Settings → iCloud Sync**. It asks for your other devices' changes, as opening the app does; Reminders still syncs on its own schedule, so a change can take a minute or two to arrive.

A device that was off or asleep for a while can open with tasks you've since completed elsewhere. If you completed them in Due Something, they're hidden as soon as that device hears about it — usually within seconds of opening the app, well before Reminders catches up. (This needs iCloud Sync on, and doesn't cover tasks completed in Apple's Reminders app or in synced-calendar lists.)

Everything Due Something adds on top of Reminders — flags, attachments, snooze settings, list icons, and more — syncs separately; see _What does iCloud Sync keep in step?_ below.

### What does iCloud Sync keep in step?

Your tasks and lists already sync through Apple Reminders. Due Something's own extras sync through your iCloud account as well, on every device signed in to the same Apple Account:

- Flags, Emergent marks, and muted alerts on tasks
- Custom Snooze settings, snooze history, and location alerts on individual tasks
- Whether a task has an alarm
- Calendar events a task has written for itself (in a calendar's list, or from Add to Calendar in an earlier version)
- Attachments
- Tags, and which tasks have them
- List icons, the type each list's icon shows, hidden lists, muted lists, which lists show in Agenda and the calendars, sort order, list order, and manual task order
- Which lists and calendars you've marked Shared List
- Sublists — their names, icons, and order, which tasks are in each, and whether a list, All or a Smart List shows as columns
- Smart lists you've made, saved Multi-List layouts, list templates, and review reminders
- The settings of calendars you've switched on, which event each task came from, and your Add or Skip answers
- Your history of completed tasks
- Recently Deleted, so you can restore a task from any device
- Saved places for Snooze Location
- Which calendar events you've already imported
- Your Settings, section by section (see the next question)

It's on automatically when you're signed in to iCloud. Changes usually arrive on your other devices within a few seconds while they're awake, or the next time they open. When an update starts syncing something new, each device catches up on it by itself the first time it runs the new version — so something you set before updating still reaches your other devices. Everything is stored in your private iCloud account and end-to-end encrypted — we have no access to it.

### Can I choose what syncs?

Yes. Go to **Settings → iCloud Sync**.

- **Sync this Device with iCloud** turns syncing on or off for the device you're holding. When it's off, that device keeps everything it has and stops sending or receiving changes; turn it back on to catch up.
- **Sync Now** checks for changes from your other devices straight away, and shows when this device last checked.
- The switches below it choose which sections of Settings are kept the same on all your devices: Default View, Default Lists, Default Due Time, Notifications, Snooze, Widgets, Calendar Connect, Appearance, and Sounds & Haptics. Widgets and Sounds & Haptics start off, since they're about how one device shows and plays things. Turn a section off to let each device keep its own settings for it; turn it back on to share the settings of the device you turn it on from. These choices apply to all your devices.
- **Restore iCloud Sync Defaults** puts just these switches back to their defaults. It doesn't change your settings themselves.

You can also switch Due Something off entirely under **Settings → \[Your Name\] → iCloud → Saved to iCloud** on iPhone and iPad, or **System Settings → \[Your Name\] → iCloud → Saved to iCloud** on the Mac. The app keeps working from its local data.

### How do I put the settings back to how they started?

At the bottom of the app's Settings, tap **Restore Defaults** and confirm. It resets the app's settings to their original defaults: list names, icons, and colors; the default view; what the sidebar shows; hidden lists and list order; the default lists for tasks and events; the default due time; notification and snooze settings; Calendar Connect's defaults; each list's Customize choices; and sort preferences. The calendars you've switched on stay on.

Your reminder lists and tasks aren't touched. To reset only which settings sync between your devices, use **Restore iCloud Sync Defaults** in **Settings → iCloud Sync** instead.

### A list shared with me is marked view only

If someone shares a list with you as view only, Due Something shows its tasks with a lock next to the list name, and leaves the list out of the choices for new tasks. You can still change its tasks on your device, but those changes stay there — iCloud won't accept them for a list you can't edit — so the app warns you the first time. Ask the list's owner for edit access if you need to make changes that everyone sees.

### My list settings reset after I renamed a list

Due Something keeps a list's icon, sort, and visibility with the list by its name, and carries them over when you rename it — in Due Something, in Reminders, or on another device. The one case it can't tell apart is two lists with the same name in the same account; the second one keeps its settings on each device separately. Give them different names to sync both.

Deleting a list in Due Something clears its settings, so a new list with the same name starts fresh.

### What is the Shelf?

The group at the very top of the sidebar, holding Agenda to begin with. Put the lists and smart lists you use constantly on it and they stay above everything else.

- On iPhone and iPad, drag a row across the Shelf's line to move it on or off.
- On the Mac, right-click a row and choose **Move to The Shelf** or **Remove from The Shelf**.

### Can I make a template out of a list?

Yes. Choose **Create Template** from a list's options menu and it saves the list's name, color, icon, and the tasks in it — their titles, notes, links, priority, flags, and tags. Dates, alarms, and locations aren't part of a template, since those belong to the occasion rather than the shape of the list.

To use one, start a new list and pick the template under **List Type**; the tasks arrive with it.

Manage them in **Settings → List: Tasks & Events → List Templates**. You can rename a template's tasks, add and remove them, drag them into a different order, change their tags (the tag button beside a task, or type # and a tag's name in its title), and duplicate one. Templates sync across your devices.

A template is a snapshot, not a link — changing the list it came from doesn't change the template, and using a template doesn't tie the new list to it.

### Can Due Something remind me to review a list?

Yes. Open **List Info** (or set it while creating the list), and under **Review List** turn on **Review Reminder**. Choose a time and how often — daily, weekly on the days you pick, or monthly on a date.

- List Info then shows when you last reviewed it — **Never** to begin with — and when the next reminder is due.
- **Mark Reviewed** is in the list's options menu, and updates the last-reviewed date.
- Tapping the reminder opens that list.
- When a review is due, a dot appears on the list's icon in the drawer, and a button beside the list's menu marks it reviewed in one tap.

It works for your own lists and for Agenda, Completed, Recently Deleted, and smart lists you've made.

For a monthly review on the **29th, 30th, or 31st**, you're asked what should happen in a month without that date: **Last Day** uses the last day the month does have, and **Skip Month** passes it over. New reminders use Last Day unless you change it.

Review reminders sync across your devices through iCloud, along with when you last marked each list reviewed. The time you choose is read in each device's own time zone, so a 9:00 AM review reminds you at 9:00 AM wherever you are.

### Can I show two lists at once?

Yes, on iPad, Mac, and iPhone Duo. Open a list's options menu (the **…** button) and choose **Open Multi-List**, then pick the second list. They sit side by side in landscape and one above the other in portrait, each on its own rounded background.

- Lists turned off in **Hide or Show Lists** aren't offered. Turn one on there to pick it.
- The list you're working in is the active one. Tap an inactive list's name to switch to it.
- Tap the **active** list's name for a menu of the lists you could put there instead. The list already open on the other side is greyed out, so you can't have the same one twice.
- The **✕** next to the active name closes that list and keeps the other.
- **Select** works across both at once — choose tasks on either side and the bar acts on all of them. A selected task that leaves view, say because it was completed on another device while completed tasks are hidden, drops out of the selection, so the bar only ever acts on what you can see.
- Drag a task from one list to the other to move it — see _Can I drag tasks to reorder or move them?_

Rotating, folding, or resizing the window keeps both lists. If the window becomes too small for two, the one you were working in stays and the other closes.

### Can I save a pair of lists?

Yes. With two lists open, choose **Saved Layouts → Save Current Layout** from the options menu and give it a name. It remembers both lists and which one you were working in.

Reopen it any time from **Multi-List → Saved Layouts**. You can rename them, drag them into the order you want, and delete ones you've finished with.

If a list in a saved layout has since been deleted, opening it asks you which list to use instead rather than quietly picking one.

Layouts sync across your devices.

### Can a Multi-List show its tasks by day?

Yes, when it's shown as one list, as on iPhone and the Duo's front display. Open its options menu (the **…** button) and turn on **Customize → Date Groups**: tasks and events go under a header for each day, in time order. It's off to start with, and each device remembers it for each Multi-List. With the calendar open the days are always there. With two lists side by side, each keeps its own arrangement.

### Can I make my own Smart List?

Yes. Start a new list as usual, then turn on **Smart List** under the name. That turns it into a saved view — it looks through the tasks you already have rather than becoming somewhere tasks live, so nothing is copied or duplicated.

Tap **Edit Rules** to say what it should show:

- **Source Lists** — which lists to look in.
- **Due Date** — overdue, today, the next 7 or 30 days, anything with a date, or anything without one.
- **Task Status** — incomplete tasks, completed ones, or either.
- **Flagged**, **Emergent**, **Repeating**, **Location**, **Alarm**, and **Calendar Association** — the same marks you can filter any list by.
- **Tags** — pick one or more tags (your own or the default ones), and whether a task needs **any** of them or **all** of them.

Choose whether a task has to match **every** rule or just **any** of them. You can also give it an icon and a color, sort it by due date or title, hide its header, and pick which real list new tasks added from it should go to.

Smart lists of your own sit in the sidebar with everything else — reorder them, put them on the Shelf, hide them, or open one in Multi-List. They sync across your devices.

Deleting one removes the view, never the tasks in it.

### What are sublists?

Headings inside a list that group its tasks — say, **Produce** and **Dairy** inside **Groceries**. Each one can be collapsed with a tap on its heading, so a long list stays manageable.

- **Add Sublist** in the list's options menu (the **…** button) asks for a name, an optional icon, and which tasks go in it. Once a list has sublists, the same place becomes a **Sublists** menu: **View as Columns** (see _Can I see a list's sublists side by side?_), **Add**, and **Edit**, where you can rename them, change their icons, add more, and choose their tasks. Nothing changes until you tap the checkmark.
- **Changing their order**: move their columns in View as Columns, or drag a sublist's heading while you reorder the list.
- **In the lists drawer**, a list with sublists has a small arrow after its name. Tap it to show the sublists underneath, each with its number of open tasks, and tap a sublist to open the list scrolled to it (opening it if it was collapsed). The Mac and iPad sidebars have the same arrow. Each list stays open or closed on that device.
- **Deleting a sublist** asks whether to move its tasks back to the main list or delete them along with it.
- **Moving a task into one**: drag it there (see _Can I drag tasks to reorder or move them?_), pick the sublist in the task editor, or choose it under **Move** when you swipe a task or select several. Except when you drag it to a particular spot, it joins at the end of the sublist.
- They work in your own lists, lists shared with you, lists synced with a calendar, and Smart Lists you've made.
- With the list in **Calendar** view, tasks are shown by date and each one is labeled with its sublist. Search results show it too.
- A repeating task's next occurrence stays in the same sublist.
- Restoring a task from **Recently Deleted** puts it back in its sublist, in the place it had, as long as that sublist still exists.

Sublists sync across your devices — their names, icons, order, which tasks are in each, and whether a list shows them as columns. Whether a sublist is collapsed, and whether the drawer shows a list's sublists, is up to each device.

### Can I see a list's sublists side by side?

Yes. In a list (or a Smart List you've made) with sublists, open the options menu (the **…** button) and choose **View as Columns**. (A Smart List without sublists has a column for each list its tasks come from instead; drag a task to another column to move it to that list.) The main list and each sublist become columns you scroll across, like a board:

- On iPhone, iPhone Duo held upright, and in Multi-List, each column fills the screen with the next one peeking in from the side. On iPad, Duo turned sideways, and the Mac, the columns sit side by side.
- **Move a task to another sublist** by dragging it into that column. A line shows exactly where it will land — above a task, between two, or below the last — and an empty column lights up while the task is over it. Dropping on a column's name puts the task at the end of that column. Drag it into the main list's column to take it out of its sublist.
- **Reorder the columns** by pressing and holding a column's name until it lifts, then dragging it (on the Mac, just drag the name). The main list's column can move too. Columns follow the sublists' own order, so moving one moves that sublist in the normal view as well.
- Dropping a task at a particular spot switches the list to **Manual** sort, as dragging in the normal view does. In a Smart List, a drop only changes which sublist the task is in.
- Choosing **Sort By → Manual** shows grab handles on every task, as in a normal list; drag a task by its handle up and down its column or into another one, then tap the checkmark when you're done.
- Completed tasks sit at the bottom of their column.
- **Swiping**: a sideways swipe that starts on a task opens its swipe actions, as in any list. To scroll across the columns, swipe on a column's name, between columns, or below the tasks — or use two fingers anywhere. Tap a column that's partly off screen to bring it into view.
- **Tapping a task** opens it as usual, and its column slides over so you can still see it beside the editor.

While columns are showing, the same menu item reads **Hide Columns**, which puts the list back to normal. The choice is remembered for each list and syncs across your devices.

### Can I see All with each list as a column?

Yes. In **All**, open the options menu (the **…** button) and choose **View as Columns**. Each of your lists becomes a column, in the same order as the lists drawer, with its icon and colour at the top:

- **Move a task to another list** by dragging it into that list's column. It lands where you drop it, and that list switches to **Manual** sort so the spot sticks (a list synced with a calendar keeps its date order instead). While filters are on, a drop only moves the task to that list.
- **Every list has a column**, even one with no tasks, so you can drop into it. While filters are on, lists with no matching tasks hide.
- **Reorder your lists** by pressing and holding a column's name until it lifts, then dragging it (on the Mac, just drag the name). This is your lists' own order, so the lists drawer changes to match.
- View-only shared lists show their tasks but don't take drops.
- Tasks in a sublist show the sublist's name under the title, as in All's usual view.

**Hide Columns** in the same menu goes back to All's usual sections. The choice syncs across your devices.

### Can I drag tasks to reorder or move them?

Yes. Press and hold a task until it lifts, then drag it, on iPhone and iPad:

- **Within a list** — the list opens a space where the task will land, and a line marks the spot, so you can see the new order before you let go.
- **Into an empty list** — the list lights up, with a line at the top, while the task is over it.
- **To the bottom** — past the last task, a line appears instead of a space; let go and the task goes at the end.
- **Into a sublist** — the whole sublist is outlined while the task is over it, and the space opens inside it. Dropping on a sublist's heading puts the task at the end of that sublist. Drag it out again to put it back in the main list.
- **To another list** — in Multi-List, drag a task across to the other list to move it there.
- **Between columns** — with a list in View as Columns, drag a task from one column to another (see _Can I see a list's sublists side by side?_).

If you've turned off **Show Task Separator**, no separator lines appear while you drag, either.

Dropping a task at a particular spot switches the list to **Manual** sort so the order you chose sticks; sublists stay where they were. A list synced with a calendar keeps its date order, so a task dropped there goes where its date puts it. Read-only lists don't accept drops, and dragging is off while you're selecting tasks or reordering.

On the Mac, drag tasks within a list using the Mac's own row dragging, or between the two lists in Multi-List.

### How do I reorder my lists?

Open the lists drawer and tap **Edit** at the bottom, then drag rows into the order you want and tap **Done**. Rows can go anywhere — smart lists and your own lists can be mixed in whatever order suits you. The Mac sidebar has the same **Edit** button.

While you're editing:

- **＋ Divider** adds a divider line, so you can group lists — up to five. Drag one where you want it, or remove it from its row.
- A **New Lists Go Here** marker shows where lists you create from now on will appear. Drag it to wherever suits you.
- The Settings button becomes **Hide or Show Lists**, for choosing which lists and smart lists the drawer shows at all.

### How do I make a new list on iPad?

Open the lists drawer and tap **＋ List** at the bottom — the same on iPhone, iPhone Duo, and in the Mac sidebar.

### Can the lists drawer close after I pick a list?

Yes. On iPad and on iPhone Duo's inner display, the drawer stays open after you pick a list, so you can move between lists quickly. Tap the list you're already in, or tap outside the drawer, to close it. If you'd rather it close every time, turn on **Settings → List: Tasks & Events → Auto Close Drawer**. The setting is per device. On iPhone and on Duo's front display the drawer always closes after a pick; on Duo the setting still appears there and applies when you unfold.

### Can I give a list its own color?

Yes — **Customize** in any list's options menu. **Header Color** colors the large title at the top, and **List Color** colors the list itself; each is remembered per list and you can set either, both, or neither. **Hide Header** lives in the same place.

It's available in your own lists, in Agenda, Completed, Recently Deleted, and smart lists you've made. In lists that gather tasks from several places, with **List Color** off, each task's circle still shows its list's color; with **Task Circles** set to **Gray**, a small dot beside the title does instead.

These are display choices on the device you make them on; they don't change the list in Reminders.

### What happens when I hide a list?

In **Settings → List: Tasks & Events → Hide or Show Lists**, turning a list off hides its tasks and events throughout Due Something: your lists, Agenda, the calendars, search, widgets, Apple Watch, and Siri and Shortcuts suggestions. They don't alert or count on the app's badge either. Nothing is deleted, they stay in Apple's Reminders and Calendar, and turning the list back on brings everything back. A task you delete still shows in Recently Deleted, and a shortcut already set to one of the list's tasks keeps working.

**Lists in a Multi-List** are different. If a Multi-List you're showing includes the list, only the list's own row goes: its tasks and events still show, alert and count, and you can still add to it. You can do this from the Multi-List itself too: open its edit sheet and use the switches under **Also Show Separately**. If you then hide or delete the Multi-List, the list's tasks are hidden as well until you turn the list back on.

### Can I hide a list's name at the top of the screen?

Yes — **Customize → Hide Header** in any list's options menu, including Agenda and Recently Deleted. The list still works exactly the same; only the large title is hidden.

### Why does the app ask for Contacts access?

This is entirely optional. It's only used to make it faster to set a location reminder from a contact's saved address. If you don't use that feature, you can leave Contacts access off and everything else in the app will work normally.

### I deleted a reminder by accident

Open Due Something and check the **Recently Deleted** list — deleted reminders are kept there for 30 days before being permanently removed, so you should be able to restore it. Recently Deleted syncs, so a task deleted on your iPhone can be restored from your Mac, and restoring or permanently deleting it on one device removes it from the list on the others.

Restoring a task from a calendar puts its event back in Calendar (a read-only calendar's event never left, and the task reconnects to it), and the task keeps its Notify Earlier time. A task from a repeating event comes back as a single event on its date; later dates you deleted with **Delete All Future** stay deleted.

### How do snooze suggestions work?

**Settings → Snooze → Select Mode** decides what you're offered when you snooze:

- **Static** — the same intervals every time, set by you.
- **Adaptive** — Short, Medium and Long buckets whose durations drift toward what you actually pick.

A snooze of days, weeks, or months moves the task by the calendar, so a 1-day snooze keeps the same clock time even across a daylight-saving change, and 1 month from January 31 lands on the last day of February.

Adaptive learns from your own past snooze choices using a small model that runs on your device. The history it learns from — when you snoozed and for how long — syncs between your devices through your iCloud account, end-to-end encrypted, so suggestions are the same everywhere. Nothing is sent to us. Turn it off or clear the history in **Settings → Snooze**.

Two more ways to snooze sit under **More Options** in the same section: **Smart Presets** (Later Today, This Evening, Tomorrow Morning, This Weekend, Next Week) and **Location-Based**. **Snooze to Date/Time** is there too — see _Can I snooze a task to a specific date or time?_

### What is the Due Something Report?

A snapshot of how you're doing: what's open and overdue, what you completed recently, your streak, and how you snooze. It's computed on the spot from your own data and nothing is stored or sent anywhere. Find it in **Settings → Due Something Report**.

### Does Due Something require an account?

No. Due Something doesn't use accounts, logins, or developer-operated servers. Everything runs through Apple's own frameworks (Reminders, iCloud, Calendar, Location, Speech Recognition) directly on your device and in your own iCloud account.

### How do I use the widget?

Long-press your Home Screen, tap **＋**, and search for Due Something. Long-press the widget and choose **Edit Widget** to pick which list it shows. Tapping a task's circle completes it right from the widget; the **＋** in the widget's corner starts a new task. One note: when you complete a repeating task from the widget, its next occurrence appears the next time you open the app.

### Is there a widget for events?

Yes. Due Something has two widgets: **Tasks** and **Events**. Events shows what's coming up on the calendars you've switched on with **Show Events**, in small, medium, large, and Lock Screen sizes. **Edit Widget** picks one calendar or **All Calendars** (the ones on in **Agenda Lists**). An event leaves once it's over. Tap one to open its list, or **＋** for New Event. A calendar set to **Turn Events into Tasks** shows in the Tasks widget instead, since its events are tasks.

### Can I snooze from the widget?

Yes. Overdue tasks in the Home Screen widget show a snooze button. It pushes the task back by the duration in **Settings → Widgets → Snooze Duration** (10 minutes unless you change it).

### How do I put Due Something on my Lock Screen?

Long-press the Lock Screen, tap **Customize**, tap the widget area, and choose Due Something. There are three sizes: a circle showing your overdue count, a rectangle showing your next tasks, and a single line above the clock. Each can be set to any list.

### What is the overdue Live Activity?

When something is overdue, your oldest overdue task can appear on the Lock Screen and in the Dynamic Island with a count of how many more are overdue, plus Snooze and Complete buttons. It's off until you turn it on in **Settings → Widgets → Live Activities**. Once on, it starts the next time you open the app while something is overdue, and ends when nothing is. Live Activities end on their own after eight hours; opening the app starts a fresh one.

### Can I add a task from Control Center?

Yes. Open Control Center, tap **＋** in the top corner, tap **Add a Control**, and search for Due Something. The button opens the app straight to a new task. It also works as a Lock Screen button and with the Action button.

### Is there an Apple Watch app?

Yes. It shows your Agenda tasks grouped the same way the iPhone does — Overdue, Today, and on through the week — with the list's color beside each one, and Emergent, flag, and calendar marks where they apply.

- **Swipe a task to act on it.** Out of the box, swiping left completes it and swiping right snoozes it — see _Can I change what swiping does on my Watch?_ to set them to something else, including Delete, or turn one off.
- **Tap the ＋** at the top to add a task by dictation, scribble, or the keyboard. What you say is read for dates and repeats exactly as typing it into the app would be.
- Tasks arrive on the Watch through your iCloud account, the same as your other devices. Flags, Emergent marks, and snoozes you set elsewhere show up here too.
- **Calendar events** show among your tasks with a colored bar, for calendars set to **Show Events**. Tap one for its details. Prefer tasks alone? On your iPhone, set **Settings → Apple Watch → Show** to **Tasks Only**.
- A task in a list shared with you as view only can't be changed from the Watch, so its swipes are dimmed.

### I added a task on my Watch with my iPhone away. Will it still alert me?

Yes. When you add a task on the Watch, the Watch works out when it's due from what you said and sets its own alert for that time, there and then. That alert lives in watchOS, so it arrives at the right moment whether or not your iPhone is reachable — out of range, switched off, or left at home for the day.

A task with a time you gave it appears straight away among the others due then, with a small red **Apple Watch** mark beside its name. That mark means it lives on your Watch and nowhere else yet; it goes as soon as your iPhone has the task. Until then you can't complete or snooze it — there's nothing to act on — but you can swipe it to cancel.

A task with no time it could work out has nowhere to sit, so it waits in **Queued for iPhone** instead, with a line saying whether the Watch alert is set. If watchOS won't show alerts — turned off, or set to deliver quietly — that line says so rather than claiming it's scheduled, and a row only says more when there is more to say: that your iPhone has it and is syncing, or that it couldn't be saved at all.

Until then, the Watch alert repeats at your **Default Snooze** interval (**Settings → Notifications** on your iPhone), up to **Number of Alerts** times (**Settings → Apple Watch**).

Once your iPhone has the task and has set up its own alerts for it, the Watch hands over and drops its stand-in, so you're never told twice.

Two things it can't do:

- **A task with no time it can recognise** gets no Watch alert — there's no moment to set one for. The row says so.
- **A repeating task** is left for your iPhone to work out, so that its rule is read properly rather than guessed at.

### Can I cancel a task I added on my Watch?

Yes. Swipe the row — wherever it appears, whether among your other tasks or in **Queued for iPhone** — and tap **Cancel**. The task is withdrawn, its Watch alert goes with it, and no device picks it up later. If your iPhone had already saved it in the moment before you swiped, the cancel turns into a delete, so it ends up in Recently Deleted like anything else you delete.

### Can I change what swiping does on my Watch?

Yes, on your iPhone — **Settings → Apple Watch**. The section appears once the Watch app is installed.

**Swipe Actions** sets what each direction does: **Snooze**, **Complete**, **Delete**, or **Off** to turn that swipe off. Delete moves the task to Recently Deleted, the same as deleting it anywhere else, and it's the one action a full swipe won't trigger — you have to tap it, so a long swipe can't throw a task away by accident. **Show Action Title** puts the action's name on the button as well as its symbol.

**Snooze Swipe Duration** is how long a snooze swipe snoozes for — anything from 1 to 60 minutes or hours (10 minutes unless you change it). The task is snoozed straight away, without opening anything.

These settings travel to your Watch over its direct connection to your iPhone rather than through iCloud, so a change lands the next time the two are connected.

### Why does something I did on my Watch take a moment to appear?

watchOS doesn't allow apps to change reminders directly — only to read them. So anything you do on the Watch is carried out by your iPhone on its behalf.

- **With your iPhone nearby**, it happens straight away.
- **Without it** — your iPhone is off, out of range, or its battery has gone — the Watch holds what you did and sends it through iCloud instead. It's applied the next time the two are together or both online. You can carry on completing and snoozing in the meantime.

A task you've completed shows as done on the Watch while it waits, so you're never left wondering whether it took. A snooze keeps the time the Watch showed you as well — if you snooze something for 10 minutes at 2:00 and your iPhone only hears about it at 2:08, the task is still due at 2:10, not pushed out to 2:18.

### Can I put Due Something on my watch face?

Yes, two complications:

- **Agenda** — your next task and how many more are due. It comes in the circular, corner, rectangular, and inline shapes, so it fits most faces.
- **New Task** — a single button that opens straight into dictation.

Long-press your watch face, tap **Edit**, choose a complication slot, and pick Due Something. They refresh as your tasks change and when the Watch wakes them.

### Does Due Something work on iPhone Duo?

Yes, in every pose.

- **Unfolded** — the full inner display, with Multi-List available in both landscape and portrait.
- **Bent in landscape** — open a task or a list and its editor appears on the far half, with the list you were in on the near one, so you can see both.
- **The front display**, and **a single half** of the unfolded screen, both work as an ordinary iPhone would.
- The lists drawer opens from the left, and swiping from the edge opens it, the same as on any other iPhone. With the app on the left half of the unfolded screen, swipe from the side toolbar.
- On the front display, a Live Activity shares the side toolbar with the buttons. If New Task, or another screen you type in, runs out of room there while the keyboard is up, its **X** moves up beside the camera and the checkmark stays in the side toolbar, until the Live Activity ends.

Folding to a screen too small for two lists keeps the one you were working in and closes the other. Unfold again and you can reopen it, or use a saved layout.

### How do I search?

Pull down on a list and hold, or press **⌘F** with a keyboard. Search looks through every visible list: tasks by title and notes, and events by name and place, as far ahead as each calendar's Sync Ahead. Open tasks and events come in date order, with completed tasks last. A repeating event shows once, at its next date. Tap a result to open it.

### Can I find tasks with Spotlight?

Yes. Your open tasks appear in iPhone and Mac search. Tapping a result opens it in Due Something. The index lives only on your device.

### Can I add tasks from other apps?

Yes — share a webpage, selected text, a photo, or a file from any app and choose **Due Something** in the share sheet. The page's title becomes the task title, the link is saved in the notes, a shared photo or file becomes an attachment, and any date in shared text is picked up automatically. Share a list and each line can become its own task, without its bullets or numbers. Type # and a tag's name in a title to tag the task, with your tags suggested as you type; hashtags that were already in the shared text stay as text.

### Can I drag something in from another app?

Yes. Drag text, a link, or one or more files onto a list and Due Something starts a task from them:

- The first line of dropped text becomes the title and the rest becomes notes.
- A link is kept in the notes.
- Files come in as attachments. Drop several documents together and you get one task carrying all of them.
- Either side of Multi-List will take a drop.

The task opens in the editor with everything filled in, so **nothing is saved until you tap Save**. Cancel and the copied files are discarded.

Files are limited to 25 MB each, and one drop can carry up to 20 items and 100 MB in total. If something in the drop can't be read, the whole import stops and tells you, rather than quietly leaving part of it out.

Read-only lists don't accept drops.

### What are tags?

The small icons after a task's title are tags. Due Something has nine **default tags** that a task gets by itself: **Alarm**, **Emergent**, **Flagged**, **Location**, **Repeating Task**, **Calendar**, **Reminder**, **Links**, and **Attachments**. **Reminder** marks tasks that didn't come from a calendar with a green checkmark, and is off until you switch it on. You can also make your own.

- **Settings → List: Tasks & Events → Tags** lists them all. Tap a tag to change its icon and colour (a default tag has **Reset to Default**). Switch one off to hide it on tasks and in **Filter by Tags**; tasks keep it. The icons here follow **Settings → Look & Feel → List Icon** (Colored Icon, Circle, or Square), as your lists do. Under **My Tags**, tap **New Tag** to make one, drag to reorder, and swipe to delete (it comes off every task).
- **Adding tags to a task**: in the task's **Tags** row (above **Flag**), pick as many as you like, or make a new one with **New Tag…**. In a list that's shared with you as view only, you can still change a task's tags.
- **Typing them**: in a new task's title (in the app or the share sheet), type **#** and a name, like "Pick up parcel #errands". As you type, your matching tags appear under the title; tap one to finish it, or **Create** to make a new one. When the task is saved the tag leaves the title and shows as its icon. A name that isn't a tag yet becomes one, with an icon picked to suit its name where one fits (a cart for #groceries, a briefcase for #work) and a colour of its own; change either in Tags. Tap the **✕** on a tag's chip to keep that word as text. Names are matched loosely, so #homeoffice finds "Home Office". A tag has to start with a letter, so "#2" stays as text.
- **Where they show**: after a task's title, in its icon and colour, after the default tags. **Filter by Tags** in any list's menu lists every tag that's on, and **Smart Lists** can use them (see _Can I make my own Smart List?_).

Your tags sync with iCloud. They don't appear in Apple Reminders, which doesn't let other apps read or add tags.

### Can I add several tasks at once?

Yes — type them one per line in the title field and each line becomes its own task. Any attachments go on the first one.

- **Each line can have its own date.** "Call mom tomorrow at 9" and "Pay rent on Friday" get those dates, and the date words come out of the titles. A line without a date uses the Date and Repeat you've set below.
- **Each line can have its own list.** End a line with "/" and a list name — `Buy seeds /garden` — to send just that task there.
- **Paste a list.** Bullets, dashes, numbers, and checkboxes at the start of each line ("- Milk", "• Eggs", "1. Bread", "[ ] Call Sam") are left out of the task titles.
- **Dictate several.** Hold **+** (or tap the microphone by the title) and say **"next task"** between tasks — "Call mom tomorrow at 9, next task, buy milk". "New task" and "new line" work too. The sheet opens with one task per line so you can check them before saving.

With two or more lines, a **Tasks** row appears above the settings, with a chip for each task showing its date (and its list, if different):

- **All** — the settings below apply to every task that hasn't been given its own.
- **Tap a task** — the settings below now change that task only: its date, repeat, list, location, flag, Emergent, snooze, and notes. A dot marks a task with its own settings; **Use Shared Settings** puts it back.
- **Select Several** — tap more than one task to change them together. Only what you change is copied to the others, so each keeps its own date unless the date is what you change.

Another shortcut while you're typing a title:

- **Retype something you've done before** and after three letters Due Something offers matching completed tasks from that list. Picking one brings the original task back rather than making a copy, so your history stays in one place instead of filling up with duplicates.

### Can I type a date in a task's title?

Yes. Type "Call mom tomorrow at 9", "Pay rent on the 1st every month", or "Gym every Monday" and the date and repeat fill in as you type. A chip under the title shows what was read; tap its ✕ if those words weren't meant as a date (so "Watch Friday Night Lights" stays a title).

Choose how it works in **Settings → List: Tasks & Events → Dates in Titles**:

- **Use and Remove** — the date is set and its words come out of the title (the default).
- **Use and Keep** — the date is set and the title stays exactly as you typed it.
- **Off** — titles never set a date or repeat. A link in a title still moves to the notes.

The setting also covers the share sheet, Siri, Shortcuts, the Mac menu bar, and tasks added on Apple Watch.

### Does Due Something work with Siri and Shortcuts?

Yes. Try "Add a task to Due Something" or "What's overdue in Due Something" — phrases need to include the app's name. You can also snooze by voice: "Snooze my overdue tasks in Due Something for 30 minutes", "Snooze everything in Due Something", or "Snooze a task in Due Something", which asks you which task and how long. Ask "What's on my agenda in Due Something" to hear today's tasks and events together, or say "What do I have tomorrow in Due Something"; "Next 7 Days" works too. Searching finds both as well. Siri can add tags to a task too. The Shortcuts app has the full set of actions (add, agenda, search, snooze, batch snooze, and more) for building your own automations.

Deleting a task that's a Calendar event: Siri asks first and says it's deleted from Calendar too. Shortcuts' **Delete Task** leaves the event in Calendar unless you turn on **Also Delete Calendar Event** in the action, since a shortcut can run with nobody there to answer. On Apple Watch, deleting one asks **Delete Event?** first. A repeating event loses just that occurrence.

### Does Due Something have keyboard shortcuts?

On the Mac, and on iPad with a keyboard: **⌘N** new task, **⌘⇧N** new list, **⌘F** search, **⌘1** Agenda and **⌘2** through **⌘5** the smart lists, **⌘⇧K** complete the selected tasks, and **⌘⌫** delete them. In the task editor, **⌘↩** saves and **Esc** cancels. On the Mac, the View menu also has **⌘+**, **⌘−**, and **⌘0** to make the text bigger, smaller, or actual size, in your lists and the sidebar.

### Does Due Something work with VoiceOver and other accessibility features?

Yes. Every control is labeled for VoiceOver, undo toasts are announced and stay until you act on them, and the app follows Larger Text, Reduce Motion, Increase Contrast, and Differentiate Without Color.

Two notes about gestures that are held rather than tapped. Search is normally opened by pulling down on a list and holding; when VoiceOver, Switch Control, or AssistiveTouch is on, a search button appears in the toolbar instead. With Voice Control, use Siri or a keyboard to search.

---

## Still Need Help?

If your question isn't answered above, reach out and we'll get back to you:

📧 [duesomethingapp@gmail.com](mailto:duesomethingapp@gmail.com)

When reporting an issue, it helps to include:

- Your device model and iOS version
- What you expected to happen vs. what actually happened
- Steps to reproduce the issue, if possible

---

## Privacy

Curious about what data Due Something accesses and how it's handled? See our [Privacy Policy](https://asterisksomething.github.io/due-privacypolicy/).
