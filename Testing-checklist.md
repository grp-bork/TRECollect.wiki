# TRECollect – Testing checklist for testers

Use this list when testing the app. Focus on edge cases and scenarios that often break.

---

## Configuration & first run

- **First launch – no folder / no team**  
  Fresh install or cleared data. Open app.  
  **Expect:** Prompt or guidance to set folder and team/subteam; no crash when opening main screen.

- **Change team or subteam**  
  Change team or subteam in Settings, then return to the main screen.  
  **Expect:** List refreshes for the new team/subteam; no sites from the previous team shown as current.

---

## Site

- **Finalize then watch main list**  
  Finalize a site from site detail → you are sent to main page. While staying on the main list, wait for the upload to finish.  
  **Expect:** The upload checkbox for that site ticks automatically, indicating it was completed.

- **Finalize without network**  
  Turn off Wi-Fi connection, then finalize a site.  
  **Expect:** Upload fails with a clear message and the checkbox is not ticked.

- **Upload a site manually**  
  Turn on Wi-Fi connection, then manually upload a site by pressing the respective upload button.  
  **Expect:** Toasts show “Upload successful” and the checkbox is ticked.

- **Finalize then leave immediately**  
  Finalize a site, get sent to main page, then immediately press Back or switch app before upload finishes.  
  **Expect:** After returning to the app, the list shows the correct upload state (e.g. checkbox ticked if upload succeeded).

- **Upload all**  
  Have several finished sites (mix of uploaded and not). Tap “Upload All”.  
  **Expect:** All non-uploaded sites are uploaded; checkboxes update as each finishes (or list refreshes); final toast reflects success/failure counts.

- **Manual upload when already uploaded**  
  Tap upload on a site that is already uploaded.  
  **Expect:** Re-upload warning/confirmation; after confirming, upload runs and checkbox stays ticked.

- **Dynamic forms**  
  Create multiple instances a dynamic form, try combinations of drafts and submitted forms, delete them in various order.  
  **Expect:** Smooth removal of selected instance, option to add instance only when all are saved.

---

## Forms

- **Save draft, then submit later**  
  Open a form, fill some fields, tap “Save draft”, leave and come back. Fill in the rest of the form, then tap “Submit”.  
  **Expect:** Draft is loaded; after submit, form is marked completed.

- **Submit without saving draft**  
  Fill a form completely and tap “Submit” (no draft save).  
  **Expect:** Form submits; form shows as completed.

- **Edit an already submitted form**  
  Open a form that was previously submitted.  
  **Expect:** “Save draft” is disabled; only “Save” (or "Submit") is available; saving does not create a draft that overwrites the submitted state.

- **Clear form on submitted form**  
  On an already submitted form, use “Clear” (if available).  
  **Expect:** Behaviour is consistent (e.g. warning that data will be lost); no corrupt state between draft/submitted.

- **Dynamic widget fields**  
  Create multiple instances a dynamic widget, delete them in various order, test mandatory fields behaviour.  
  **Expect:** Smooth removal of selected instance, submission allowed when at least one instance has all mandatory fields filled.

---

## Site lifecycle

- **Create site with empty name**  
  Try to create a site with no name (or only spaces).  
  **Expect:** Creation is rejected with a clear message; no broken state.

- **Create site with duplicate name**  
  Create a site with the same name as an existing ongoing site.  
  **Expect:** Error or warning; no duplicated site created.

- **Rename site**  
  Rename an ongoing site.  
  **Expect:** Name updates in list; folder is renamed if applicable; opening the site opens the right data.

- **Finalize site with same name as existing finished site**  
  Have a finished site “A”, then try to finalize an ongoing site also named “A” (if the app allows).  
  **Expect:** Error like “A site with this name already exists in the finished sites” (or equivalent).

- **Delete site**  
  Delete an ongoing site.  
  **Expect:** Site disappears from the list of ongoing sites.

---

## Navigation & lifecycle

- **Rotate device on main list**  
  Rotate while on main page with a mix of ongoing and finished sites.  
  **Expect:** List and scroll position are preserved; checkboxes and upload state correct.

- **Rotate during form edit**  
  Rotate while editing a form (draft or before submit).  
  **Expect:** Form data is preserved (saved/restored or re-loaded); no data loss.

- **Back from Site detail / Form edit**  
  Open a site, then open a form, then press Back repeatedly.  
  **Expect:** Returns to previous screen each time; no duplicate activities or wrong screen.

- **Finalize then Back**  
  Finalize a site (get sent to main page). Press Back.  
  **Expect:** App exits or goes to previous task; no return to Site detail for the already finalized site in a broken state.

---

## Offline & sync

- **Use app fully offline**  
  Turn off network. Create site, fill forms, finalize.  
  **Expect:** All local actions work; upload fails with clear message; data is stored locally.

- **Offline maps**  
  Download several offline regions, delete some of them, try to use a GPS widget offline, compare areas with and without downloaded region.  
  **Expect:** Can fully access downloaded areas, the rest should be pixelated when zooming in.

- **Go online and upload after offline finalize**  
  After finalizing offline, turn network on and use “Upload” for that site (or Upload all).  
  **Expect:** Upload succeeds; checkbox updates; no duplicate or corrupt uploads.

---

## Many sites & performance

- **Many ongoing sites**  
  Create or have 10+ ongoing sites. Open main list and scroll.  
  **Expect:** List scrolls smoothly; no obvious lag.

- **Many finished sites + Upload all**  
  Have 5+ finished sites, tap “Upload all”.  
  **Expect:** All upload; progress or toasts indicate progress; final state (checkboxes) correct; no crash or hang.

---

## Quick smoke (minimal pass)

If time is short, at least run:

1. Finalize a site → confirm redirect to main page and checkbox ticks when upload completes.
2. Save draft → leave → return → submit form.
3. Create site with empty name → expect error.
4. Change team in Settings → return to main list → list matches new team.