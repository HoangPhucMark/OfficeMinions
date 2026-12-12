# Office Minion: user guide

**English** · [Tiếng Việt](HUONG_DAN.md)

Office Minion is a small app for office work. Its first tool, **Mail**, helps you find, open, copy and rename saved emails.
From a file name you can then see the date, whether you received or sent the email, and its subject.

The app runs entirely on your computer and **never connects to the internet**.

---

## 1. Install or update

1. Download **`OfficeMinion-Setup.exe`** with the **Download** button on the [home page](README.md), or use the file your IT team sent you.
2. Double-click it.
   - If Windows or your antivirus shows a warning (for example **"Windows protected your PC"**), **do not run the file**. Contact your IT team.
3. Click the blue button:
   - **Install** if the app is not on this computer yet.
   - **Update to …** if an older version is installed. Your settings are kept.
4. Wait until **"Office Minion … is installed"** appears. Then click **Open Office Minion**.

Notes:
- You don't need admin rights or internet.
- If you see **"Office Minion is open"**, close Office Minion and click **Retry**.
- From then on, start the app from **Start menu → Office Minion** or the **Office Minion** icon on the desktop.

## 2. Save emails from Outlook into a folder

1. Create a folder for your emails, for example `Documents\Saved mail`.
2. In Outlook, select one or more emails. Hold **Ctrl** to select several, or press **Ctrl + A** to select all.
3. **Drag** them into the folder.

## 3. Rename emails

1. Open **Office Minion** and click **Mail** in the left bar.
2. Click **Choose folder...** and pick the folder with your emails.
3. Look at the list:
   - **Date**.
   - **Type**: **↓ IN** (received) or **↑ OUT** (sent). If the app guessed wrong, **click the cell** to switch it.
   - **From**: the sender's email.
   - **To**: the recipient's email. `+2` means two more people.
   - **File name**: the current name.
   - Click a row to see its new name and the people below the list.
   - **☑** marks the selected emails. Click the box to leave an email out.
   - The newest emails are on top. Click a column title to sort differently.
4. Click the blue **Rename … emails** button.
5. Changed your mind? Click **Undo** in the green message to get the old names back.

> Only the emails **shown in the list** (after searching or filtering) are renamed.

New names look like this:

```
2026-12-05_IN_Quote December.msg
2026-12-05_OUT_your.name@company.com_Quote December.msg
```

- **Date**: the day the email was sent.
- **IN**: an email you received. **OUT**: an email you sent (also the copy you get when you CC yourself); its name also has the sender's address.
- The emails themselves are **not changed**, only their file names.
- If two emails would get the same name, the second one gets `(2)`, `(3)`… No file is ever overwritten.

### Choose how names look

Click **⚙ Name format...** at the bottom, next to the Rename button.
- Tick the parts you want: **Date**, **Received / Sent (IN, OUT)**, **From**, **To**, **Name**.
- Use **▲ ▼** to change their order.
- You can also choose:
  - the date style (`2026-12-05`, `20261205`, `05-12-2026`, or with the time);
  - whether From and To appear on sent emails, received emails or both;
  - the character between parts;
  - whether people are shown by email address or by name.
- **Name** comes from the current file name by default, so a name you gave the file is kept and the other parts are added to it. You can choose the email's subject instead.
- Tick **Remove "RE:" and "FW:"** for shorter names.
- Check the **Example** line, then click **Save**. **Reset to default** brings back the standard format.

The app never repeats a part (no `2026-12-05_2026-12-05_...`), even when the subject already contains the date.

To give one email its own name: select it, click **Edit name...** (or press F2), type the name and click **Save**.

### Copy emails to another folder

1. Search or filter, and tick the emails you want (for example filter **From** by one customer).
2. Click **Copy … emails to...** (top right of the list) and choose the folder.
3. Click **Open that folder** to see them.

- The emails are **copied**, not moved: the originals stay where they are.
- If the target folder already has a file with the same name, the copy gets `(2)`, `(3)`… Nothing is overwritten.

## 4. Find emails

A search box and filters sit right above the list. The list updates as you type.

The app searches **what is inside each email** (subject, sender, recipients, date), not only the file name.
You can find emails that are not renamed yet, or search by someone who is not in the file name.

- **Search box** 🔍: type words from the subject, a person's name or email address, a date or a file name.
  You don't need accents: `bao gia` finds "Báo giá".
- **Date** has three boxes, `yyyy / mm / dd`. Type digits and the cursor moves on by itself.
  - Year only (`2026`): the whole year. Year and month (`2026 / 12`): the whole month. All three: one day.
  - A mistake (a letter, month 13, February 31…) turns the box red and explains why.
  - Click **✕** in the box to clear it.
  - For a range of dates, type in the search box: `date:2026/12/01..2026/12/31`.
- **From** / **To** filter by **email address**. After 3 letters, matching addresses drop down to pick from. **To** also covers people in Cc.
- **Type**: **IN** (received) or **OUT** (sent).
- **Status**: **Not renamed yet**, **Already named** or **Skipped**.
- **Clear filters** removes all filters.
- **Open an email**: double-click it, or select it and click **Open mail**.

You can also type everything in the search box: `from:lan to:minh date:12/2026 type:out`.

### New emails

Save more emails into the folder and switch back to Office Minion. The app notices them without Refresh and says
**"… new emails … not renamed yet"**. Click **Show them**, then **Rename**.

To rename the **whole folder**, click **Clear filters** and then **Rename … emails**. Emails that already have the right name are skipped.

**Open folder** opens the folder in File Explorer.

## 5. Uninstall

Use either of these:
- **Settings → Apps → Installed apps** → **Office Minion** → **⋯ → Uninstall**.
- Or open `OfficeMinion-Setup.exe` again and click **Uninstall**.

Uninstalling **does not delete** your saved emails.

## 6. Messages and what to do

| Message | What to do |
|---|---|
| Skipped: not an email | The file is a meeting, task… not an email. It is left as it is. |
| Skipped: can't be read | The file is damaged or not an Outlook email. It is left as it is. |
| No emails match the search | Type less, check the Date/From/To/Type boxes, or click **Clear filters**. |
| Red text under Date | Read the explanation: usually the year has fewer than 4 digits, the month is not 01–12, or that day doesn't exist. |
| Windows has no program to open this kind of file | No program for email files is installed. Ask your IT team. |
| Folder path is too long | Move the emails to a folder with a shorter path, for example `D:\Mail`. |
| … it is open in another program | Close that email in Outlook and click **Rename** again. |
| Something went wrong… error code … | Send the error code to your IT team. |
