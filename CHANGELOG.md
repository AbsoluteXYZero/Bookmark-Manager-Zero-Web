## Changelog

### v7.0 (Current)

**Changes:**
- **Typing in the search box is no longer delayed** - On large libraries, each letter could take a while to appear, because every letter redrew the full list first. BMZ now waits for a short pause in your typing, then shows the results. Long result lists fill in from the top while you keep typing.
- **Folder pickers open at the picked folder** - When a folder is already picked, the folder tree now opens with that folder at the top of the box, or as close to the top as the list allows.
- **A simpler Android share window** - The Cancel and Save buttons now stay in view at the bottom of the window, and the header is only the BMZ logo. After you tap Save, the window scrolls to the save status.
- **Clearer folder tree icon** - The button that switches a folder picker back to the tree has a redrawn icon.

### v6.9

**Fixes:**
- **Exported files contain your bookmarks again** - The HTML export on the website and in the Android app saved an empty file and reported success. If you made a backup there before this version, export it again. The browser extensions did not have this problem.
- **Export checks its own file** - BMZ now confirms that every bookmark is in the file before it saves. If one is missing, the export stops with a message, and "back up, then replace" does not replace anything.
- **Import works on the setup screen** - Importing a file from the menu before setup was finished ended in an error. It now starts local mode with your file. If the device already has saved bookmarks, nothing is changed.
- **Empty files are refused** - An import of a file with no bookmarks now says so.

### v6.8

**Changes:**
- **Long folder paths are easier to read** - In the folder search results, a path that only fits at a very small size now shows at full size and scrolls in a loop while you hover over its row, and while its row is picked. At rest it still fits on its line.
- **Tooltips in the folder search results** - With a mouse, hover over a folder result to see its full path at normal size. Hover over a bookmark under an open folder to see its full title and its URL.

### v6.7

**Changes:**
- **One folder tree for adding bookmarks** - The add bookmark dialog now uses the same folder tree as the other dialogs, in the browser and in the Android share window. The drop-down list and the share window's tap-to-open tree are gone.
- **Search for a folder in every folder picker** - The add bookmark, add folder, move, and bulk move dialogs have a search button next to the folder label. In search mode, type to find any folder or child folder by its name. Each result shows the full folder path. BMZ remembers whether you used the tree or the search last.
- **Find a folder by the bookmarks inside it** - Turn on the Titles or URLs chip to also search bookmark titles or addresses. Each folder with a match shows open, and it lists only the matching bookmarks. BMZ remembers the chips you used last.
- **Look inside a folder result** - The arrow on a folder result lists the bookmarks directly inside it. An Expand All / Collapse All button opens or closes every result at once. Long result lists show 200 rows at a time, with a Show more button at the end.
- **Save waits for a folder** - The save button stays greyed out until a folder is picked. In search mode, no folder is picked until you choose a result or a Recently saved to chip.
- **Recently saved to includes your last folder** - The most recent folder now has a chip too, so you can pick it in one click from search mode.
- **The folder box keeps its height** - A switch between the tree and the search never moves the save button.

### v6.6

**Changes:**
- **Search finds folders** - Search now matches the names of folders and child folders. A folder that matches shows everything inside it, and active filters still apply to those contents. Root folders such as Bookmarks Toolbar do not match by name.
- **Bookmark tooltips show the folder path** - Hover over a bookmark to see its link, with its folder path on the next line. Turn this off with Tooltip Path in Display Options.

### v6.5

**Changes:**
- **Sort has its own row in the Filter bar** - The single Sort chip that you tapped through is now a Sort row with separate chips: Off, A-Z, Z-A, Newest, and Oldest. One chip is active at a time, and Off is the default.

### v6.4

**Changes:**
- **Sort your bookmarks by title or date** - A new Sort chip in the Filter bar changes the order inside your folders. Each tap moves through A-Z, Z-A, Newest, Oldest, and off. Folders stay ahead of bookmarks. The sort is view only, so your real bookmark order does not change. While a sort is on, dropping an item onto another folder still moves it, and any drop that would change an item's position shows a message instead.
- **Date sort shows the stored date** - Dates come from your saved bookmark data, so imported or synced bookmarks may not show the original date.
- **Import and export are HTML only** - JSON import and export are gone. Export now asks you to confirm, and Cancel cancels it. To use a JSON backup, first import it into a browser that accepts it, then export HTML from there.

**Bug Fixes:**
- **"Save a backup file first" saves a file** - The button did nothing when you connected a repository. It now saves the backup.
- **A backup before a replace works** - Choosing to save a backup before replacing your bookmarks failed. It now saves the file, and the replace stops if the file was not saved.

### v6.3

**Changes:**
- **Filter results open by themselves too** - Search already opened the folders that hold a match, and filters now do the same, including child folders. When you clear the search or filter, your folders return to how you left them. Turn this off with the new Expand Results option in Display Options.
- **Expand All and Collapse All button** - A new button to the right of Quick Access and Recent opens or closes every folder and child folder. During a search or filter, it acts on the results only. Expand All shows saved statuses and does not start a scan. Hide the button with the new Expand All option in Display Options.
- **Quick Access and Recent counts line up** - The gap between each title and its count is now the same in both tabs.

**Bug Fixes:**
- **A click closes a folder during a search** - Folders that a search opened stayed open when you clicked them. A click now opens or closes the folder as usual.

### v6.2

**Changes:**
- **Token events are in the Event Log** - Renewing your GitLab token, a failed renewal, a token picked up from Supabase, a token you enter by hand, and every change of token storage between Local and Supabase now each leave an entry, with the reason. The token itself is never written there.
- **The renewal message says why other devices need the new token** - When the new token stays on this device, the message now says whether that is because this device uses Local token storage or because the save to Supabase did not happen, and what to do about it.

**Bug Fixes:**
- **Signing in through Supabase now sets Supabase token storage** - Signing in with GitLab through Supabase, or loading your token from Supabase in the token form, used the Supabase token but left this device on Local token storage. A renewal on that device then saved the new token here only, and your other devices kept the old one, which no longer worked.
- **A renewal no longer claims success it did not have** - If this device's Supabase sign-in had expired, the message said your other devices would pick up the new token, although nothing was saved to Supabase. It now shows what really happened.

### v6.1

**Changes:**
- **Your GitLab token is renewed earlier** - BMZ now offers to renew your token when 65 days are left, not 30. The renewal now comes before GitLab's first "your token will expire" email, which GitLab sends at 60 days.

**Bug Fixes:**
- **Renewing your token waits for your answer again** - When the page loaded, BMZ renewed the token without asking, then showed the "Token Expiring Soon" prompt behind the result. It now renews only when you press Renew Token Now. If saving the new token to Supabase fails, a message now tells you so.
- **A token renewed on another device is picked up at once** - Renewing the token on one device stops the old token working everywhere. In Supabase mode, the first time GitLab refuses the old token, BMZ now gets the new token from Supabase and repeats the request. Before, sync failed until you reloaded the page.
- **A refused token is reported as one** - When GitLab refused the token, sync said "Repository does not contain bookmarks.json". It now shows the real error. A failed read of your pinned items also no longer looks like an empty pins list.

### v6.0

**Bug Fixes:**
- **Choosing a folder works again** - Since 5.9, the folder you picked in the folder tree was lost when adding a folder, in the move dialog and when moving a selection, so the item did not go where you chose. Every folder picker now keeps the folder you choose. Thank you to everyone who reported it.
- **"Add bookmark here" and "Add subfolder" start on that folder** - They opened the form on the last folder you used and only then switched, so the picker highlighted a different folder from the one that was used.
- **Titles with quotes or symbols display correctly** - A bookmark whose title or address held a quote, a `<` or an `&` could show broken text in the duplicates list, the changelog and the sync change summary, and a quote in a title could break the markup around it.

### v5.9

**Changes:**
- **Dragging bookmarks is now BMZ's own, and the scroll wheel works while you drag** - The browser's built-in drag would not let the wheel scroll the list, would not start from a touch at all, and drew its own "you cannot drop here" cursor over places where you plainly could. BMZ now handles the drag itself: the wheel scrolls the list with an item in hand, the item follows the pointer without lagging behind it, and Escape cancels a drag part way.
- **Scrolling by dragging to the edge finally moves** - Holding a bookmark near the top or bottom of the list was supposed to scroll it, and barely did. There are now three speeds. The middle of the list does nothing, so a careful drop is still possible, the outer third scrolls gently, and the last few pixels at each end scroll quickly.
- **Choosing a folder now shows your folders as a tree** - Every place that asked where to put something listed every folder and subfolder in one flat run, with spaces faked in front of the names to suggest a structure. Moving an item, moving a selection, adding a bookmark and making a folder all now show the real tree, collapsed, with the folder you are already in opened for you.
- **The alphabetical sort option is gone** - It re-ordered that flat list across every level at once, so a subfolder could appear above the folder it lives in. The tree shows the real order, which is the order you arranged.
- **Select everything in a folder in one press** - Multi-select offered all, one at a time, or the folder itself. Each folder row now has a button that selects everything inside it, subfolders and their contents included, and pressing it again clears them.
- **Folders still open and close while selecting** - Turning multi-select on used to turn the whole folder row into a checkbox, so you could not browse into a folder while building a selection. Only the checkbox selects the folder now.
- **The multi-select toolbar no longer shoves your bookmarks down** - It slides down out of the panel above and sits over the top of the list, so nothing moves, and the list gains matching headroom at the very top so the first bookmark is still reachable. The checkboxes slide in from the left and back out.
- **Press and hold now starts multi-select on a touch screen** - It opened the context menu instead, which the button at the end of each row already does.
- **Approving sync changes shows what it is doing** - The window stays open with a count and a progress bar instead of closing and leaving you to guess, and the whole approval is recorded in the Event Log as one entry that can be undone in one action.
- **The folder tree shows each folder's icon and its bookmark count** - A folder picker listed bare names. Every folder now carries the same icon the sidebar draws, with the same number inside it, counting everything in that folder including its subfolders.
- **The multi-select button turns red while multi-select is on** - It lit up in the theme colour, which read as decoration rather than as a state. That button is the only way to leave the mode, so it now wears the same red as Delete until you press it again.
- **Announcements are published instead of built in** - The "What's New as of Aug 27" card is gone. Update messages now arrive as a message from BMZ, which means a new one no longer has to wait for a new release, and it is kept in the Event Log so a message you missed is still there.
- **Folder order now syncs** - Rearranging bookmarks or folders stayed on the device you did it on. The order inside each folder now travels too, and the device that changed it last decides it for everyone.
- **Connecting to a repository that already has bookmarks asks what to keep** - It used to merge, or hide the option to overwrite the cloud behind a warning. Now you choose between merging both, replacing this device's bookmarks with the cloud's, and replacing the cloud's with this device's, each shown with its real bookmark counts. When both sides already hold the same bookmarks, it connects without asking.
- **Connecting shows what it is doing** - The button used to say only "Connecting..." while thousands of bookmarks were being brought across. Each step is now named, and the long ones count as they go.
- **The fullest root folder is shown first** - The top-level folders are listed by how many bookmarks each holds, most first. Everything inside them keeps its own order, and nothing that is saved or synced changes.
- **Update messages arrive as one** - The newest message is shown, with every earlier one behind a collapsed row you can open, instead of one message after another. They can hold bullet lists, and a message about a release only appears once your copy of BMZ runs that release.
- **Folders open at once** - Opening a folder waited for every saved link and safety status inside it to load, one at a time. The folder now opens immediately and the status dots fill in, and loading them is many times faster.

**Bug Fixes:**
- **Large changes are no longer partly dropped** - Anything needing approval was cut to the first 200 items. Renaming a folder holding more than that moved 200 bookmarks, left the rest behind, and then pushed the leftovers back under the old name, splitting the folder across both names on every device.
- **Renaming a folder now reaches your other devices** - A folder rename was never recorded as a change made by this device, so the next sync read it as something another device had done and offered to undo it. The rename never travelled.
- **Moving a selection no longer flattens a folder** - Selecting a folder together with bookmarks inside it and moving them put the folder in the destination and lifted its contents out of it. Anything already inside something else in the selection is now left alone and travels with its folder.
- **Deleting or moving thousands of items no longer loses track of who did it** - The record of this device's own changes was capped, and a big folder could overflow it. Once an entry was pushed out, the next sync treated your own deletion as someone else's addition and put it back.
- **A merge no longer scrambles the order of your folders** - Bringing cloud bookmarks into a device created them in the wrong sequence, so folders could end up below loose bookmarks, and the merge then wrote that order back to the cloud. New items now go exactly where the cloud has them.
- **A renamed folder keeps its place on your other devices** - It used to move to the bottom of its parent everywhere except the device where it was renamed.
- **Signing out and back in shows the right button** - Disconnecting from the GitLab sync settings left the sync button showing until the app was restarted, and signing back in with a stored token could leave the connect button showing and sync not running.

**Website and Android:**
- **Drag to reorder now works with a finger** - A touch could never start a drag at all, so on the phone the list could only be rearranged through the Move button. Press and hold a bookmark or a folder: it lifts under your finger, the phone gives one short buzz, and you drag it where you want it. Dropping follows the same rules as the desktop, into a folder, between two rows, or onto Quick Access, and holding near the top or bottom of the list scrolls it.
- **Press and hold, then let go, selects instead** - The same press that picks an item up enters multi-select if you lift your finger without moving. The context menu no longer opens on a long press, because the button at the end of each row already does that.
- **A finger that moves still scrolls** - The list only stops scrolling once the press and hold has completed, so ordinary scrolling is untouched.
- **The status bar is visible again in mobile Chrome and mobile Firefox** - It was hidden behind the browser's address bar.
- **Exporting in the Android app saves a real file and asks where** - The export reported success but never wrote a file, because the app's browser view drops downloads. It now opens Android's own "save as" screen. This needs version 1.8 of the app or newer.

---

### v5.8

**Changes:**
- **The connected store is shown up front, with its name** - The sync settings said only "Connected to: 86198128", and said it behind the Cloud Sync Options toggle, which is collapsed exactly when a store IS connected. It now sits under the sync button and reads "Connected to Repository: you/bmz-bookmarks" or "Connected to Snippet: BMZ Bookmarks". The kind appears instantly and the name fills in a moment later.
- **The scanning tooltip no longer quotes a stale speed** - It claimed 10 bookmarks every 300ms. The real figure had changed, and more to the point scan speed now follows the Scan Intensity setting, so any fixed number goes wrong the moment you move that slider. It now describes what scanning does and points at the setting.
- **The Bookmark Changelog is now the Event Log** - It no longer records only bookmark changes, so the old name had stopped being accurate. The three versions had also drifted apart and called it three different things: "Bookmark Changelog", "Bookmark Changes History" and "View Bookmark Changelog". All of them now read Event Log.
- **BMZ can now tell you about updates** - When something changes that is worth knowing about, a short message appears once as a toast the next time you open BMZ, and is kept in the Event Log so it is not lost if you missed it. Nothing is sent to you and nothing is tracked: BMZ reads one small file from the BMZ website on open, remembers which messages it has already shown, and stays silent if that file cannot be reached.
- **Errors are recorded in the Event Log** - BMZ already kept the last 50 errors with their stack, but reading them needed a developer console, which is not available in the Android app. Errors now appear in the Event Log with the message, where it came from and the first line of the stack. They carry no Restore button, since there is nothing to restore, and a repeating error is recorded once every 30 seconds so a failing loop cannot flood the list.

**Bug Fixes:**
- **Error messages are readable again** - The error toast set its background and text from two colour tokens that were never defined anywhere, so it painted transparent with inherited text. An error was reported invisibly on top of your bookmarks. Both tokens are now defined.
- **The Copy button in the token viewer no longer runs off the edge** - The token field refused to shrink below the width of the token itself, which pushed the last button out of a narrow window. The field now takes its own row and the buttons sit below it.
- **The scan progress text no longer overlaps the label beside it** - The middle of the status bar could not shrink below its own text, so a long message spilled out of both sides and landed on top of "Scan All Bookmarks". It now fits the space available, scaling down rather than being cut off, because those messages are mostly counts and an ellipsis would eat the numbers.
- **Sync toasts and prompts no longer say "Snippet"** - Several were built across two lines and escaped the rename in 5.7, including "Synced. Snippet updated." and the paused-sync card's summary.

---

### v5.7

**Changes:**
- **Your bookmarks now sync to a GitLab repository instead of a snippet** - A snippet has a storage limit, and it counts every past version of your bookmarks rather than only the current one. A large collection reaches that limit eventually, after which GitLab refuses every save and reports an error that names no cause. Reading still works, so the only outward sign is that your devices quietly stop matching. A repository does not work this way. New setups create one, and if you are still on a snippet BMZ offers to move you. Nothing is lost in the move, and it asks before changing anything on either side.
- **Setting up sync now asks how you want it done** - Four choices instead of a list of snippets. BMZ can create a private repository for you, use an empty one you made yourself, walk you through making one step by step, or connect to a repository that already holds your bookmarks. That last one reads what is already there and merges, rather than writing over it, which is what a second device needs.
- **Sync now tells you when it has stopped** - A store that has run out of room refuses every write and explains nothing. BMZ now recognises that specific failure, says so in plain terms, confirms your bookmarks are safe, and offers to move them. Previously syncing just stopped.
- **Change Repository** - Snippet users could always switch snippets. Repository users can now switch repositories from Cloud Sync Options, without disconnecting and re-entering your token.
- **The two overwrite buttons show which way your bookmarks move** - "Overwrite Cloud with Local" and "Overwrite Local with Cloud" differ only in word order, which is easy to misread when both are destructive. Each now carries an arrow, up for this device writing to the cloud and down for the cloud writing to this device.
- **Wording no longer says "Snippet" everywhere** - The settings, buttons and messages now say cloud, because where your bookmarks live is a detail that can change. The snippet-specific screens keep their wording, since that is still what they do.
- **Pick your repository from a list instead of pasting an address** - BMZ already holds your GitLab token, so it now reads the repositories on your account and offers them in a dropdown on every screen that asks for one. Only repositories you can actually write to are listed, most recently active first, so one you just made is at the top. The address field is still there for anything the list cannot show.
- **Pointing at an existing repository checks what is in it first** - "Use an empty repository I already made" writes your bookmarks into whatever you choose, and never checked that it was empty. Typing a full address made a wrong choice unlikely; a dropdown of every repository makes it a slip. If the one you pick already holds bookmarks, BMZ says so, names the join option as the thing you probably meant, and only continues if you confirm. If it holds an actual project instead, BMZ names a couple of the files, explains that nothing there will be deleted but that it would commit to that repository on every sync, and asks. A repository holding only a README counts as empty, since that is what BMZ creates and what the instructions tell you to make.
- **The setup options are in a more useful order** - Connecting to a repository that already has your bookmarks is now first, because it is the right answer for every device except the one you set up first. Creating a new repository moved down, since on a second device that is the choice that splits your bookmarks across two stores. Change Repository and the migration screen also gained a Back button.

**Bug Fixes:**
- **Migrating a second device now offers to join the repository the first one made** - The move-to-a-repository screen showed only three choices and hid the fourth, on the reasoning that you are moving your own bookmarks rather than joining someone else's repository. That is only true of the first device you migrate. Every device after it is moving to a repository that already exists and already holds your bookmarks, and joining is the only correct answer for them, so the one option they needed was the one being hidden. All four choices now appear.
- **Review changes always answers you** - When there is nothing waiting, it now says so and clears the card, instead of returning silently.
- **The sync settings offer a way in when nothing is connected** - A device holding a token but connected to no store had no setup button at all, leaving the settings with Disconnect and Cancel and no route to a store. It now shows a Set Up Bookmark Sync button whenever nothing is connected.
- **The share window no longer refers to your Snippet** - The list of changes waiting for your approval still said "Remove 2 bookmarks from your Snippet". It now says cloud bookmarks, like everywhere else.
- **Connecting for the first time no longer offers to delete your own bookmarks** - When a bookmark is on this device but not in the cloud, BMZ decides what to do by checking whether it watched you add it. If it did, the bookmark is sent up. If it has no record, it assumes another device deleted it and asks your permission first. Bookmarks brought in by an import carry no such record, and neither does a device connecting for the very first time, so your own bookmarks looked like things to delete. Everything already on the device is now treated as yours at the moment you first connect.
- **A bookmark whose name differs by an invisible space is no longer treated as renamed** - Browsers happily store a title with a trailing space, and exporting and re-importing strips it. The two copies then disagreed over a character nobody can see, producing a request to approve renaming something to the name it already had. Names are now compared ignoring spaces at either end, and neither copy is rewritten.
- **A failed read no longer disconnects you** - If BMZ could not read your bookmarks from the cloud, it forgot which store you were using and dropped you back into setup. One bad connection, one expired token or one bad address was enough. It now keeps the connection and reports the failure instead.
- **Joining a repository no longer writes over it while a decision is pending** - When merging found something it would have to remove or overwrite, it stopped and asked, and then sent this device's bookmarks up anyway, undoing exactly what it had just protected. It now waits for your answer.

---

### v5.6

**Changes:**
- **BMZ opens roughly twice as fast** - Opening the site used to wait for a full check against your snippet before it would show you anything, even though your bookmarks were already stored on this device and were what the list draws from. The list now appears straight away and the cloud check runs behind it, so anything waiting in your snippet arrives a moment later on its own. If a sync needs your approval, that card now appears just after the list rather than with it.
- **Sharing a link to BMZ opens faster** - The share window checked your snippet twice, once before the window could appear and once after, and both checks did the same work. It also built your entire bookmark list behind a window that completely covers it, along with the link and safety data that share windows never use. It now checks once and prepares only what the share form actually needs: your folders, and whether the link is already saved.

**Bug Fixes:**
- **Bookmarking the same link twice no longer loses a copy** - Sync treated a web address as the name of a single bookmark, so two bookmarks pointing at the same place counted as one. A device setting itself up from your snippet built only one of the pair, and never saw the other as missing, so no later sync put it back - that machine simply held one fewer bookmark than the rest, with nothing to say which one. Deleting one of two copies was invisible for the same reason: the address was still there, so sync decided nothing had changed and the deletion never travelled anywhere. Each copy is now counted and followed separately, so duplicates arrive intact on a new device and removing one of them asks for approval and syncs like any other deletion.

---

### v5.5

**Changes:**
- **Opening the sync dialog no longer starts a sync** - It used to begin the moment the dialog appeared, on the assumption that opening it meant you wanted to sync. That made the dialog impossible to reach for anything else: turning background auto-sync off, or changing which snippet you use, meant triggering the very sync you were trying to avoid. Syncing now happens when you press the sync button and not before.

---

### v5.4

Version number only, raised to stay in step with the Chrome and Firefox extensions. No new features, changes or fixes in this release - everything described under v5.3 below is what you already have.

---

### v5.3 - Sync That Decides For Itself

**Version numbering:** This release jumps from 2.1 to 5.3 to match the Chrome and Firefox extensions. Nothing was skipped - the web version had simply been counted separately since it began as a smaller thing, and it has now caught up to the extensions feature for feature: the same sync model, the same review-before-anything-is-removed rule, the same undo everywhere, the same checks on what you type. Carrying two numbering schemes for one product made the same release look like different software depending on where you opened it. From here all three move together, so "v5.3" means the same set of behaviour whether you are in the browser extension or on the web.

**New Features:**
- **Sync now runs on its own** - BMZ checks the cloud every five minutes while it is open, and again about half a minute after you add, rename, move, or delete a bookmark. A bookmark added on your phone shows up here without you asking for it, and one added here travels the other way. Previously the web version only pulled from the cloud on the rare occasion it opened with no bookmarks stored, which in practice meant it almost never pulled at all.
- **One sync button instead of two** - The GitLab Sync Settings dialog now has a single large button that starts working the moment the dialog opens. A ring around it shows what is happening: white while it checks, green when both sides agree, amber when it needs you to decide, red when something failed. The old pair of directional buttons were not the safe options they looked like — "Sync from Device to Cloud" overwrote the cloud copy with no confirmation whatsoever.
- **Sync asks before it removes anything** - Adding is never destructive, so additions in either direction now happen silently and without a dialog. Anything that would delete a bookmark, or rename or move one you did not change yourself, stops and waits. The sync button turns amber, and a "Sync changes to review" dialog lists exactly what would be affected and from which side. You can approve it or leave it for later.
- **Renames and moves travel properly** - Renaming or moving a bookmark here now propagates to your other devices without being asked about, because you made the change and clearly meant it. A rename that arrives from another device asks first, because BMZ only sees that two names differ and cannot know which one you want.
- **Background auto-sync can be switched off** - A toggle under Snippet Sync Options stops all automatic syncing. Manual sync still works when it is off.
- **A card explains a paused sync** - When a sync stops and waits for you, a card appears at the top of your bookmark list, above Quick Access, showing the sync icon and a Review changes button. Nothing opens over what you were doing, and dismissing it with "Not now" leaves the amber sync arrows in place so the signal is never fully silenced. The card clears itself as soon as the difference is resolved, including when you resolve it on another device.
- **Both overwrite directions are always available** - "Overwrite Snippet with Local" and "Overwrite Local with Snippet" now live permanently in Snippet Sync Options, each naming how many bookmarks would be lost before it does anything. Automatic sync resolves everything it safely can, so without these a difference it will not resolve on its own would never surface a choice.
- **Quick Access pins now sync on their own** - Pinning a bookmark saved the pin to this device and nowhere else. It reached your snippet only if some unrelated bookmark change happened to trigger a sync, so pinning something and then changing nothing else never synced at all. Pins are now sent to the cloud a few seconds after you pin, unpin, or reorder them.
- **A rename that arrives through sync is now recorded** - Approving a rename or move made on another device changed the bookmark and left no trace in the changelog, so there was nothing to review afterwards and no way to undo it. It now writes the same kind of entry that renaming a bookmark in BMZ's own edit dialog does, carrying the old and new names, and can be undone from there like any other change.
- **Deleting now asks straight away** - A deletion needs your approval before it travels to your snippet, and that request used to wait for the background sync and then sit as a marker until you next opened BMZ - so a bookmark deleted before bed simply had not gone anywhere by morning. BMZ now checks immediately after you delete, just after the undo window closes, so the choice is in front of you while you are still looking at what you removed. Deleting several in a row asks once, listing all of them.
- **A warning when an address does not look like a link** - Typing something into the address field that cannot work as a bookmark - most often by putting the title and the address in the wrong boxes - used to save without comment and then sync, after which stricter clients rejected it and complained on every sync afterwards. BMZ now says so, and offers to swap the two fields for you. It never refuses to save: if you want to keep it exactly as typed, you can. The same check runs when you edit an existing bookmark.
- **A "What's New" card** - A short summary of the latest changes now appears at the top of your bookmark list, with a Got it button that dismisses it for good. It returns only when there is genuinely something new to say.

**Bug Fixes:**
- **Editing a bookmark no longer overwrites your other devices** - Any change here started a timer that pushed this device's entire collection over the cloud copy. Anything another device had added that this one had not yet seen was erased by it. Every automatic sync now reads the cloud first, adds what is missing on either side, and refuses to remove anything without asking.
- **"Merge Bookmarks" merged nothing** - Choosing Merge when connecting to a snippet read your bookmarks from an internal store that has never had anything written to it, so it always found zero bookmarks and pushed the snippet back unchanged. Your local bookmarks were then replaced by it on the pull that followed. This was never visible, because the same empty read also made BMZ believe you had no local bookmarks at all, so the dialog offering the choice never opened. The same fault made "Create New Snippet with Current Bookmarks" create an empty one.
- **Connecting to a snippet no longer silently discards your bookmarks** - Because of the fault above, connecting always took the "nothing here to worry about" path and pulled the snippet straight over whatever was on this device. You are now asked how to handle it, as was always intended.
- **Setup no longer had two conflicting versions of itself** - The code defining what happens when you create a new snippet existed twice, and the second copy quietly replaced the first. It treated every button in the merge dialog as a yes, so even "Keep Local Bookmarks" would have gone ahead and created a snippet.
- **A restore point is now saved before "Overwrite Local with Snippet"** - That button replaces every bookmark on this device and was the only action in BMZ with no way back. It now saves a full snapshot of your bookmarks to the changelog first. BMZ could already display such snapshots and restore from them - nothing had ever created one, so the safety net was there but unreachable.
- **Automatic syncing never started if you connected in the same session** - Setting up GitLab sync started everything except the five-minute check for changes made on other devices, because that check was only ever started by a page load that already had a snippet connected. It began working after the next reload and not before, which made the first session look as though background syncing simply did not work.
- **The setup screen no longer flashes before your bookmarks load** - Opening BMZ briefly showed the "set up sync or use local bookmarks" screen before your bookmarks appeared. It was deciding whether you were already set up by looking for a saved value that has never actually been written, so the answer was always "not set up" until the real check finished a moment later. BMZ now shows a loading indicator until it knows which screen belongs on screen, and waits until your bookmarks are drawn before clearing it.
- **Bulk deletion can be undone** - Deleting several items at once, or clearing duplicates, recorded nothing and offered no undo - so the two most destructive actions in BMZ were the only ones with no way back, and the warning saying so was accurate. Both now log every item and show an undo button, exactly like deleting a single bookmark. Folders are captured with their entire contents.
- **Restoring a folder from the changelog brings its contents back** - It recreated an empty folder and told you the contents were lost, even though BMZ had stored them all along. Restoring now rebuilds the folder and everything inside it. If the original location no longer exists, the item is restored to a top-level folder and BMZ says where it went, instead of failing.
- **Selecting a folder and something inside it no longer breaks the delete** - Ticking both meant BMZ tried to delete the same bookmark twice, which failed and reported the whole operation as unsuccessful even though the items had gone. The contained selection is now recognised and skipped.
- **Bookmarks restore to the folder they came from** - Bulk deletion recorded the bookmark but not where it lived, so restoring it put it in Other Bookmarks instead of its original folder. Both are now recorded. Items deleted before this change still restore, and BMZ tells you it could not tell where they belonged.
- **Safety checking no longer calls unknown sites "safe"** - One of the security sources returns a normal-looking page for any site it has never examined. BMZ counted the warnings on that page, found none, and recorded the site as safe - when what had actually happened was that nobody had ever looked at it. Those now read as no verdict from that source, and the result rests on the blocklist check alone rather than on a claim nothing supported.
- **Safety checks are around ten times faster** - They were routed through three public relay services, two of which had stopped working entirely and a third that regularly took twenty seconds to fail. A folder of ten bookmarks took nearly nineteen seconds to check and now takes about two. Those relays have been removed.
- **Clearing the cache now actually rescans** - "Clear Cache" reset every status indicator but kept a private record of when each folder was last scanned, so expanding a folder afterwards found that record, decided it was recent, and scanned nothing - for up to a week. That record is now cleared along with everything else.
- **Dead links are now detected properly** - The web version reported almost every link as live, including ones that were plainly gone, while the browser extensions correctly showed them as dead. A web page is not permitted to see the result of a request to another site, so the check had nothing to read and assumed the best - "live" really meant "something answered", not "the page is there". Link checking now happens in two steps that a web page is allowed to see: first whether the domain still exists at all, and then what the page itself returns. A missing domain marks every bookmark under it dead in one step.
- **A new "could not verify" state** - Some sites refuse automated checks entirely. Rather than guessing, those are now marked with a yellow question mark meaning the link could not be verified - it is most likely fine, and opening it is the way to be sure. They are not re-checked on every visit, since nothing about them will change. Links that failed to check for our own reasons, such as a dropped connection, stay grey and are retried normally.
- **Turning on safety checking no longer freezes the page** - Loading the security database locked the tab until all ten lists finished - around 97 MB and three million domains - and it happened again on the first scan of any later session, even with nothing to download, because the saved copy was rebuilt the same way. All of that work was being done on the same thread that draws the page, then copied a second time to hand it to the scanner. It now happens entirely in the background worker that actually uses it, so the page stays responsive throughout and the data is held once instead of twice.
- **Repeat scans start immediately** - Every folder you expanded rebuilt the scanner from scratch, which meant reloading three million domains before it could begin. The scanner is now created once and kept for the session, so only the first scan waits.
- **Scans no longer report the wrong count** - A scan could announce "2 of 3 bookmarks scanned" when all three had finished, because the last result was still being saved when the scan declared itself complete.
- **Blocklists no longer download when safety checking is off** - The security database was fetched before a scan without ever checking whether safety checking was actually switched on, so a device with the feature turned off still downloaded all ten lists and used the bandwidth to do it, for data nothing would ever read. BMZ now only fetches them when the feature is in use, and picks them back up as soon as you turn it on again.
- **A finishing blocklist download no longer interrupts a scan** - When the download completed it wrote "Blocklists loaded" over the status bar regardless of what was there, wiping the progress of a scan already running and leaving it with no visible indication it was still going. A scan now keeps the status bar to itself.
- **A folder is no longer marked as checked when nothing was checked** - Expanding a folder recorded it as scanned as soon as the attempt finished, without distinguishing a completed scan from one that never ran. If checking was switched off at the time, or the scan was stopped part-way, the folder was still stamped as done for seven days - so turning checking back on left it showing no statuses, with no way to prompt it short of waiting the week out. The timestamp is now written only when the bookmarks were genuinely checked, or were already up to date.

**Improvements:**
- **One notification per sync, not five** - Each step of a sync announced itself separately, so a single sync could produce a stack of toasts. Only the action you actually started reports now, and when the sync button itself shows the outcome there is no toast at all.
- **"Snippet Options" is now "Snippet Sync Options"** - and the GitLab Sync Settings heading is centred.
- **The review dialog says less and means more** - Each section now states plainly what syncing would do - "Remove 2 bookmarks from your snippet to match this device" - instead of a paragraph explaining that your consent is required, which the heading and the buttons already made obvious. Counts read as "1 bookmark" or "3 bookmarks" rather than "1 bookmark(s)", and renames show as "old name to new name" with an arrow.
- **Three buttons became two** - "Decline Sync - Keep Everything" and "Decide later" did almost the same thing, and once the notice card gained its own dismiss button the distinction stopped being worth making. There is now Approve and Cancel. Cancel changes nothing on either side and leaves the sync arrows amber, because the difference is genuinely still unresolved - nothing switches that warning off any more without actually settling it.
- **The Approve button is no longer red** - Red read as danger on a button whose entire job is to apply changes you have just reviewed and chosen. It now uses the same amber as the rest of the paused-sync flow, so the card, the sync arrows and the button are visibly one thing. The individual bookmarks listed above it keep their red and amber markers, which is where that warning belongs.
- **Sync dialogs match the rest of BMZ** - They were built in a way that never picked up the shadows every other panel in BMZ has, so they sat flat against the page while everything around them lifted off it. They now carry the same depth, and on the enhanced and tinted themes the same hairline border and lit top edge that the header and settings menu use. The plain themes stay flat, exactly as they do everywhere else.
- **The review dialog accounts for what synced silently** - Bookmarks that arrive from your snippet need no approval, so they are added without asking - but a dialog appearing while bookmarks quietly show up left that unexplained. It now says how many were added and how many of yours are about to go up, each expandable to name them.

---

### V2.0 - Sync Clarity & Share Reliability

**Bug Fixes:**
- **The share window no longer hangs forever after saving** - Sharing a link could leave the window stuck on "Syncing to GitLab..." with no error and no way forward, even though the bookmark had already been saved. None of BMZ's requests to GitLab had a time limit, so a stalled mobile connection left the sync waiting indefinitely rather than failing. Every request now gives up after 30 seconds and reports what went wrong, with the option to retry. Reporting a failure is safe to act on: the bookmark is written to your device before the sync begins, so nothing is lost either way.
- **Sharing a link no longer resurrects bookmarks you deleted elsewhere** - If another device had deleted bookmarks that this one had not caught up on yet, the share window did not notice, and saving pushed your out-of-date list back to the cloud, restoring every one of those deleted bookmarks. The share window now detects that situation before saving anything.

**New Features:**
- **Resolve sync differences without leaving the share window** - When your bookmarks differ from the cloud, the share window now shows what changed and names the specific bookmarks that a sync would delete, along with the folder each one sits in. You can then sync in either direction on the spot, or save to this device only. Previously this meant backing out of the share, opening the full app, and running a sync there just to see what the difference was.
- **A warning when a sync is taking too long** - If a save has not finished after ten seconds, the share window now says so, reminds you the bookmark is already saved on your device, and lets you close it rather than sit and wait. The sync keeps running in the background and still completes on its own.
- **Snippet Options are tucked away** - The GitLab Sync Settings dialog now opens to just the two sync buttons. The snippet ID, token storage, and the create, select, and disconnect actions live behind a "Snippet Options" section you expand when you need it, which are things you set once and rarely revisit.

**Improvements:**
- **Clearer sync button wording** - The two sync buttons now read "Sync from Cloud to Device" and "Sync from Device to Cloud", which say plainly which way your bookmarks are about to move. They previously referred to a "Snippet" or a "Browser" depending on which version of BMZ you were using, and "Browser" was misleading here, since the web app and Android app keep bookmarks in their own storage rather than in a browser's bookmarks.
- **Identical sync wording everywhere** - The Firefox, Chrome, and web versions had drifted apart, naming the same things differently in each. Every label in the GitLab sync dialogs is now the same across all three.
- **Token storage options explain themselves** - Local and Supabase each carry an information icon with a full explanation of what that choice means for your token when it renews.
- **Quick Access menu item no longer moves** - Add and Remove now occupy the same position in the right-click menu, just above Delete, so the item stays where you expect once a bookmark is pinned. Remove is shown in red and asks for confirmation first, with a reminder that it only unpins and never deletes the bookmark.

---

### V1.9.0 - Quick Access & Recently Opened

**New Features:**
- **Quick Access** - Pin the bookmarks you use most to a section at the top of the list. Right-click any bookmark and choose "Add to Quick Access", or drag one onto the section. Pinned entries are mirrors, not copies: the same bookmark, shown in a second place. Delete the bookmark from its real folder and the pin disappears with it. Removing a pin only unpins it and never touches the underlying bookmark, so there is no way to destroy a bookmark from the Quick Access section.
- **Drag to reorder Quick Access** - Arrange your pins in whatever order you like by dragging them within the section. Pins cannot be dragged out into your real folders, so reordering can never move or rearrange the actual bookmarks.
- **Recently Opened** - The last 5 bookmarks you opened from BMZ, so getting back to something takes one click. Opening the same bookmark twice in a row moves it to the top instead of adding a second row. This list stays on this device and is never synced.
- **Shared collapsible row** - Quick Access and Recently Opened share a single row split in two and behave as an accordion, so opening one closes the other and neither eats space when you are not using it. Your choice is remembered between sessions.
- **Display toggles** - Both sections can be shown or hidden independently from the Display Options button in the toolbar, and the setting is remembered. Hiding one gives the other the full width.
- **Quick Access syncs across devices** - Your pins travel with your GitLab snippet and arrive on every device using it, including the browser extensions. They are stored in a separate file inside the snippet, so versions of BMZ that do not yet support Quick Access cannot erase them, and pins made on two devices merge rather than overwrite. Unpinning on one device propagates instead of being resurrected by the other.

**Bug Fixes:**
- **HaGeZi TIF blocklist restored** - This source had stopped loading entirely, reporting HTTP 403. Two unrelated breakages happened at once: the jsDelivr CDN began refusing every file in the list's repository once the repository outgrew its 150 MB limit, and the project separately reorganised its folders so the old path no longer existed. Now loaded from GitHub directly using the current path. All ten blocklist sources were checked and the rest were unaffected.
- **Browser-internal bookmarks no longer show as phantom sync changes** - A bookmark such as `about:debugging` was reported as changed on every single pull, forever, even when nothing had changed. Chrome rewrites browser-internal addresses when it saves them, so the same bookmark ends up written slightly differently in each browser. BMZ was correctly noticing the difference and wrongly presenting the browser's own edit as yours. Sync now recognises these as the same bookmark, and nothing is rewritten or overwritten.
- **Merge dialog no longer appears when bookmarks already match** - Connecting to a snippet last written by a different browser always prompted you to choose a merge strategy, even with identical bookmarks. The check compared an exact fingerprint of the whole collection, and because Firefox names its toolbar folder "Bookmarks Toolbar" where Chrome names it "Bookmarks bar", that fingerprint could never match across browsers. BMZ now falls back to a real comparison and connects quietly when there is genuinely nothing to reconcile.
- **Scan results now update every copy of a bookmark** - With a bookmark visible in both the list and Quick Access, only the first copy on the page received link and safety results. The other stayed on a stale icon until the next redraw.

---

### V1.8.0 - Share to BMZ (Android)

**New Features:**
- **Share a link straight into BMZ (Android app)** - Sharing a page from any mobile browser now offers "Save to BMZ" in the Android share sheet. It opens a small floating window over the browser rather than launching the full app, so a link can be filed without leaving what you were reading. Saving no longer means waiting for a bookmark to travel through a browser account sync to a desktop before BMZ ever sees it.
- **Recently saved-to folders** - The Add Bookmark dialog now defaults to the folder you last saved a bookmark into, with up to five other recent folders offered as one-tap chips underneath. Only folders you actually saved or moved a bookmark into are counted; simply browsing a folder does not affect the list. Applies to the normal Add Bookmark dialog as well as the share window.
- **Duplicate warning without a popup** - The share window shows an inline note under the URL when the page is already bookmarked, with a button to reveal the full folder path of every existing copy. The old blocking confirm dialog still applies everywhere else.

**Sync:**
- **Share saves sync immediately** - When GitLab sync is configured, the share window pulls the latest bookmarks before writing and pushes the new bookmark straight afterwards, so it reaches your other devices without waiting for the next app launch. Pulling first matters: the phone usually holds the stalest copy, and pushing from a stale copy would overwrite changes made elsewhere.
- **Every stage reports its own failure** - If the pull, the save, or the push fails, the window says which stage failed and why (offline, GitLab unreachable, expired token, missing snippet, rate limit) and offers a retry. A failed pull additionally offers to save on this device only. A bookmark that saves but fails to push stays flagged as pending and syncs on the next launch.
- **Stale window protection** - After a share saves a bookmark, the main app window reloads its bookmark tree when reopened, so it cannot save its pre-share copy over the top of what was just added.

**Changes:**
- **No scanning during a share** - Link checking and safety checking are disabled entirely in the share window, including the usual scan of a newly added bookmark. Filing a link stays a quick write with no burst of network requests behind it.

---

### V1.6.0 - Sync Fixes & Cleanup

**New Features:**
- **Scan Intensity Slider** - New slider in Settings controls how many bookmarks are link/safety-checked at once (1-20, default 5). Each check is a live request that triggers a DNS lookup, so scanning a large library all at once could briefly overwhelm a local DNS resolver (AdGuard Home, Pi-hole) and knock out your internet. Lowering this keeps scans gentle on your network. Persists across sessions and applies live to an in-progress scan.
- **Request Jitter Slider** - New slider in Settings adds a small random delay (0-500ms) before each scan request, spreading DNS lookups across time instead of firing them as one burst. Raise it, alongside lowering Scan Intensity, if scans still disrupt your connection.

**Performance:**
- **DNS-Friendly Scanning** - Lowered the default cap on simultaneous scan requests so scanning a large library no longer risks overwhelming a local DNS resolver (AdGuard Home, Pi-hole) and dropping your connection.

**Bug Fixes:**
- **Stop Scan Reliability** - Hardened scan cancellation: the stop button reliably halts the scan, the worker-less fallback scan path now honors Stop, and overlapping scans triggered by expanding several folders no longer stomp each other's progress or flicker the stop button off.
- **Scan Status Returns to "Ready"** - After stopping a scan, the status bar settles back to "Ready" instead of sticking on "Scan stopped" (including the fallback scan path).
- **Settings Slider Handle** - Added proper slider-handle styling for Chromium browsers and the Android WebView so the handle renders centered on the track instead of missing or sitting too low.
- **Folder Count Position (Android app)** - The bookmark count inside a folder icon sat too high in the Android app because it was centered in the icon's square bounding box rather than the folder body (the folder shape's top-left tab pushes the body lower), an offset exaggerated by the WebView's font metrics. The number is now nudged into the folder body in the Android app only; desktop browsers and the extensions were already correct and are unchanged. Also added reliable Android-app detection (the app overrides its user agent, so the standard WebView check did not apply).
- **Manual sync now works when versions match** - "Sync from Cloud to Browser" and "Sync from Browser to Cloud" previously did nothing when the local and remote version numbers were equal but the bookmarks actually differed — the sync silently reported "up to date." Both buttons now force the operation: cloud-to-browser pulls and reconciles, browser-to-cloud pushes, regardless of version.
- **Header buttons no longer overlap the title** - On the Android app, with an enlarged device font the GitLab, sync, logout, and settings buttons could cover the right end of the title and subtitle. The buttons now occupy their own reserved space and the title and subtitle scale down to fit the remaining width on a single line, clear of the buttons at any width and after signing in. (Scaling uses a CSS transform because the WebView ignores small font sizes when the device font is enlarged.)

**Improvements:**
- **Divergence detection on auto-sync** - When versions match but the cloud and local bookmarks differ, auto-sync now surfaces a one-time notice ("Cloud differs from this device — open GitLab sync to reconcile") instead of falsely reporting everything is in sync.

**Changes:**
- **Removed per-sync "Merge" option** - The sync conflict dialog no longer offers a "Merge" button, and the unused bidirectional-merge code was removed. A union merge can't honor deletions — deleted bookmarks get re-added from the other side — so sync decisions are now explicit: Keep Local or Use Snippet. The one-time merge when first connecting a snippet is unchanged.

---

### V1.5 - Performance & URLhaus Fix

**Performance:**
- **Lazy-loaded Services** - Blocklist and Scanner services now initialize on first use, not at startup
- **Faster Startup** - Removed blocking init calls from showMainApp()

**URLhaus Fix:**
- **Direct GitHub Import** - URLhaus Active list now fetched from dedicated GitHub repo (AbsoluteXYZero/urlhaus-list) instead of CORS-proxied URLhaus API

---

### V1.4.1 - Mobile UX Improvements

**New Features:**
- **Pull-to-Refresh** - On mobile, drag down from above the search bar to reload the page. A pull indicator fades in showing progress and prompts to release when the threshold is reached.
- **Local Mode Default** - The first-time setup screen now defaults to Local Mode instead of GitLab Sync.

**Bug Fixes:**
- **Cache Busting** - Added `_headers` config for Cloudflare Pages to prevent browsers from serving stale JS files after updates.

---

### V1.4.0 - Multi-Select Bulk Open

**New Features:**
- **Long-Press to Multi-Select** - Click and hold any bookmark or folder for 750ms to enter multi-select mode. The held item is automatically added to the selection. Drag-and-drop is fully preserved — moving the mouse during the hold cancels the timer and initiates a drag as normal.
- **Open in New Tabs** - New bulk action button. Due to browser popup restrictions on web pages, shows a modal listing all selected bookmarks as individually clickable links. Use the Chrome or Firefox extension to open all at once automatically.
- **Open in New Windows** - New bulk action button. Shows an informational toast directing users to the Chrome or Firefox extension, where this feature is fully supported.

---

### V1.3.1 - Bug Fixes

**Bug Fixes:**
- **Android WebView Edge False Positive** - Fixed the "Browser Not Supported" Edge incompatibility warning incorrectly appearing inside the Android app. Devices with Microsoft Edge set as their system WebView provider caused the user agent to contain `EdgA`, triggering the block. The detection now correctly exempts Android WebViews.

---

### V1.3.0 - Context Menu Redesign

**New Features:**
- **Replace Remote Snippet with Local** - New option in the sync setup dialog when connecting a GitLab snippet. Overwrites the remote snippet with your current local bookmarks, in addition to the existing Keep Local, Merge, and Replace Local with Remote Snippet options.

**Improvements:**
- **Drag-and-Drop Reliability** - Overhauled drop zone logic. Each item now acts as a single unified drop target (top half = insert before, bottom half = insert after) replacing the previous three competing zones per gap. Folder headers additionally support drop-into on the bottom half. Fixed an index offset bug that caused items to land one position too far down when reordering within the same folder.
- **Context Menu Redesign** - Right-click and hamburger menus now open as a slide-in panel from the right edge of the sidebar instead of a fragile absolute-positioned popup. Eliminates clipping, size inconsistencies, and overlap issues. Click outside or press Escape to dismiss.

---

### V1.2.0 - Move To, Keyboard Shortcuts & Drag Improvements

**New Features:**
- **Move to... Context Menu** - Right-click any bookmark or folder and select "Move to..." to relocate it via a modal folder picker
  - Folder dropdown with optional alphabetical sorting
  - Prevents moving folders into themselves or their descendants
  - Protects built-in root folders
  - Full changelog integration with undo/restore support
- **Keyboard Shortcut: Ctrl+Click** - Open bookmarks in a new tab
- **Keyboard Shortcut: Shift+Click** - Open bookmarks in a new window
- **Multi-Select Click Anywhere** - In multi-select mode, clicking anywhere on a bookmark or folder toggles its selection (no longer requires clicking the small checkbox)

**Improvements:**
- **Drag-and-Drop Auto-Scroll** - Dragging a bookmark near the top or bottom edge of the list now auto-scrolls at a speed proportional to cursor proximity
- **Sync Success Visual Feedback** - Manual sync button now shows spinning arrows during sync and green arrows for 5 seconds on success, replacing success toasts. Error toasts are preserved.

**Bug Fixes**
- **Fixed "allBookmarks is not defined"** - Resolved error in bulk recheck and bulk move functions by properly fetching the bookmark tree before use

---

### V1.1.0

**Fixed**
- **Auto-Scan Timing Issue**: Fixed folder expansion auto-scan getting stuck at "Scanning 0/X" when folder is expanded before scanner worker is initialized. Now waits for worker initialization before starting scan.
- **Blocklist Download Status Bar**: Fixed status bar getting stuck on "Downloading blocklists..." if download fails. Now always dispatches completion event via `finally` block.
- **CORS Proxy Reliability**: URLVoid scraping now uses parallel proxy racing with Promise.any() - first successful response wins
- **CORS Proxy Timeout**: Increased timeout from 5s to 15s to allow slower proxies to respond
- **Clear Cache Button**: Fixed settings menu "Clear Cache" button not working - now properly clears IndexedDB cache store
- **Badge Updates**: Fixed status badge updates during folder expansion scans for both list and grid view modes
- **DOM Updates**: Fixed updateBookmarkStatusInDOM to correctly update both `.status-indicators` (list view) and `.bookmark-top-row` (grid view) containers

**Added**
- **Multiple CORS Proxy Fallbacks**: Added 3 parallel CORS proxies for URLVoid scraping:
  - corsproxy.io (primary)
  - api.allorigins.win (fallback)
  - api.codetabs.com (fallback)
- **Colored Detection Output**: URLVoid detection counts now display with color coding in console:
  - Blue (#4dabf7) for 0 detections (safe)
  - Red (#ff6b6b) for 1+ detections (warning/unsafe)

**Changed**
- **Console Logging Cleanup**: Removed extensive debug console.log statements throughout the codebase for cleaner production output. Retained only essential logs:
  - Error messages
  - URLVoid detection results (with colored output)
  - Blocklist matches for unsafe URLs
  - Cache load completion status

**Technical Details**
- URLVoid scraping uses AbortController for proper timeout handling
- Promise.any() ensures fastest proxy response is used while others are cancelled
- IndexedDB cache clearing now uses `dbManager.clear('cache')` directly instead of non-existent scanner service method

---

## V1.0.0 - Initial Release

**Features:**
- GitLab Snippet sync for cross-device bookmark synchronization
- Local mode for offline-only usage
- Link status checking (alive/dead detection)
- Safety checking via:
  - Local blocklist database (~1.35M domains)
  - URLVoid web scraping
  - Google Safe Browsing API (optional)
  - Yandex Safe Browsing API (optional)
  - VirusTotal API (optional)
- Grid and list view modes
- Dark/light theme support
- Folder-based organization
- Search and filter functionality
- Import/export capabilities
- QR code generation for bookmarks
- Keyboard navigation support
- Touch gesture support for mobile
