# TRECollect App - User Guide for Field Researchers

## What is TRECollect?

TRECollect is a mobile application designed for field researchers to collect and organize sampling metadata during field work. The app runs on Android tablets and phones, allowing you to:

- Create and manage sampling sites
- Fill out digital logsheets (forms) with your field observations
- Capture GPS coordinates for sampling locations
- Take photographs of sampling sites
- Work offline when you don't have internet connection
- Upload your data to a central storage system when you're back online

The app is specifically designed for two research teams:
- **LSI (Land-Sea Interface)**: Has three subteams (Soil, Sediment, Shoreline), each with specialized forms
- **AML (Advanced Mobile Lab)**: Has specialized forms for contaminated site assessment

---

## Getting Started: Initial Setup

Before you can start collecting data, you need to configure the app once. This is done through the **Settings** page.

### Step 1: Select Your Team
1. Open the app and tap the menu (☰) icon in the top right
2. Select **Settings**
3. Choose your team from the dropdown:
   - If you're **LSI**, also select your subteam (Soil, Sediment, or Shoreline)
   - If you're **AML**, no subteam selection is needed

### Step 2: Choose Where to Save Your Data
1. In Settings, tap **"Select Output Folder"**
2. Choose a location on your device
3. The app will automatically create a folder structure: `TREC_logsheets/[Your Team]/[Your Subteam]/`

**Note:** You must complete Steps 1 and 2 before you can create any sampling sites.

---

## Main Pages and How They Work

### 1. Home Page (Main Screen)

When you open the app, you see the **Home Page**. This is your main workspace showing all your sampling sites.

**What you see:**
- **"Create New Site"** section at the top with a text box and button
- **"Ongoing Sites"** list - sites you're currently working on
- **"Finished Sites"** list - sites you've completed and submitted
- **"Upload All"** button - uploads all finished sites to the cloud
- Menu icon (☰) in the top right - opens Settings

**What you can do:**
- Create a new sampling site by typing a name and tapping "Create Site"
- Tap on any site to open it and view or edit its forms
- Upload all finished sites at once or individually

---

### 2. Site Detail Page

When you tap on a site (either ongoing or finished), you see the **Site Detail Page**.

**What you see:**
- The site name at the top
- A list of **Forms** organized by sections (e.g., "Location & Site Setup", "Soil Core Sampling")
- Each form shows its status:
  - **Empty checkbox** = Not started
  - **Draft** badge = Partially filled, saved as draft
  - **Ticked checkbox** = Completed and submitted

**What you can do:**
- Tap any form to open and fill it out
- Use icons in the top right to:
  - **Submit Site** - Mark the site as finished (only available when all mandatory forms are submitted)
  - **Rename Site** - Change the site name
  - **Delete Site** - Remove the site (moves it to a deleted folder)

**Important:** You can only submit a site when all mandatory forms are completed. The app will tell you which forms are missing if you try to submit early.

---

### 3. Form Editing Page

When you tap on a form from the Site Detail Page, you open the **Form Editing Page** to fill out the logsheet.

**What you see:**
- The form name and description at the top
- All the fields you need to fill out, such as:
  - **Text fields** - Type in information (e.g., site identifier, notes)
  - **Number fields** - Enter measurements (e.g., temperature, depth)
  - **Date/Time pickers** - Select dates and times
  - **Dropdown menus** - Choose from predefined options (e.g., land use type, soil classification)
  - **Multi-select** - Choose multiple options from a list (e.g., soil texture types)
  - **GPS location** - Button to capture or select GPS coordinates
  - **Photo** - Button to take pictures
  - **Tables** - Fill in rows and columns of data (e.g., depth layers with measurements)
- **Save Draft** button - Saves your progress without submitting
- **Submit** button - Finalizes the form (you can't edit it after submitting, unless the site is still ongoing)

**What you can do:**
- Fill out all the required fields (marked with *)
- Tap **GPS** buttons to:
  - Get your current location automatically, or
  - Select a location on a map
- Tap **Photo** buttons to take pictures with your device camera
- Save your work as a draft and come back later
- Submit the form when complete

**Note:** Once a site is marked as "Finished", all forms become read-only (you can view but not edit them).

---

### 4. GPS Location Picker

When you tap a GPS field in a form, you open the **GPS Location Picker**.

**What you see:**
- An interactive map (OpenStreetMap)
- **"Get Current Location"** button - Uses your device's GPS to find where you are
- **"Use Selected Location"** button - Confirms the location you've selected

**What you can do:**
- Tap **"Get Current Location"** to automatically capture your GPS coordinates
- Tap anywhere on the map to manually select a location
- A marker shows your selected location
- Tap **"Use Selected Location"** to save the coordinates to the form

**Offline Use:** If you've downloaded offline maps (see Settings → Offline Maps), you can use GPS even without internet connection.

---

### 5. Settings Page

The **Settings Page** is where you configure the app.

**What you see:**
- **Team Selection** - Dropdown to choose LSI or AML (and subteam for LSI)
- **Output Folder** - Shows where your data is saved, with a button to change it
- **Offline Maps** button - Manage downloaded map regions for offline GPS use
- **View Logs** button - View app activity logs (for troubleshooting)
- **App UUID** - A unique identifier for your device (useful for technical support)

**What you can do:**
- Change your team/subteam (this affects which forms are available)
- Select or change the output folder for your data
- Download map regions for areas where you'll work offline
- View technical logs if you encounter problems

---

### 6. Offline Maps Page

Accessible from Settings, the **Offline Maps Page** helps you prepare for field work without internet.

**What you see:**
- A list of downloaded map regions
- Options to download new regions or delete old ones

**What you can do:**
- Download map tiles for specific areas where you'll be working
- Delete old map downloads to free up storage space
- The app automatically cleans up expired map regions

**Why this matters:** If you're working in remote areas without cell service, downloading maps beforehand lets you use GPS location features offline.

---

## Typical Workflow: How to Use the App

### Scenario: Collecting Soil Samples at a New Site

1. **Before Going to the Field:**
   - Open Settings and ensure your team/subteam is selected
   - (Optional) Download offline maps for your field area
   - Make sure your output folder is configured

2. **At the Field Site:**
   - Open the app and go to the Home Page
   - Type a name for your site (e.g., "Site_2024_001") and tap "Create Site"
   - The app opens the Site Detail Page automatically
   - You may see a prompt to download offline maps - you can do this now or later

3. **Filling Out Forms:**
   - Tap on any form 
   - Fill out the all fields
   - Tap **"Save Draft"** if you want to continue later, or **"Submit"** if complete
   - Return to the Site Detail Page and fill out other forms as needed

4. **Completing Additional Forms:**
   - Continue filling out other forms (e.g., "LSI Soil Core Collection")
   - Each form can be saved as a draft multiple times
   - Submit each form when you're satisfied with the data

5. **Submitting the Site:**
   - When all mandatory forms are submitted, you can **"Submit Site"**
   - Confirm that you want to finalize the site
   - The site moves from "Ongoing" to "Finished"

6. **Uploading Data:**
   - If you have internet connection, the site is automatically uploaded on submission
   - Tap **"Upload All"** to upload all finished sites, or tap upload button individually to upload just that site
   - The app shows upload status (success, failed, or in progress)
   - If upload fails, you can retry later

---

## Key Features Explained

### Team-Based Forms
Different teams see different forms. For example:
- **LSI Soil** researchers see forms for soil core collection, site location, etc.
- **LSI Sediment** researchers see forms specific to sediment sampling
- **AML** researchers see forms for contaminated site assessment

The app automatically shows you the right forms based on your team selection.

### Draft vs. Submitted Forms
- **Draft**: You've started filling out a form but haven't finalized it. You can edit it later.
- **Submitted**: The form is complete and locked. You can view it but not edit it (unless the site is still ongoing).

### Mandatory Forms
Some forms are marked as "mandatory" - you must complete and submit these before you can finalize a site. The app will tell you which mandatory forms are missing.

### Offline Capability
The app works without internet connection:
- You can create sites, fill out forms, take photos, and capture GPS coordinates
- Forms are saved locally on your device
- When you get internet connection, you can upload your data

### Data Organization
Your data is automatically organized in folders:
- **Local storage**: `TREC_logsheets/[Team]/[Subteam]/ongoing/` or `finished/`
- **Cloud storage** (if configured): Organized by your device's unique ID and team structure

### Photo Management
- Photos taken through the app are saved to your device's photo gallery
- The app keeps track of which photos belong to which form
- Photos are included when you upload a site

---

## Tips for Field Work

1. **Save drafts frequently** - If you're interrupted, your work is saved
2. **Download offline maps** before going to remote areas
3. **Check GPS accuracy** - Make sure you have a good GPS signal before capturing coordinates
4. **Take multiple photos** - You can add several photos to photo fields
5. **Review before submitting** - Once a form is submitted, you can't edit it (unless the site is still ongoing)
6. **Upload regularly** - Don't wait until you have many finished sites; upload periodically to avoid data loss

---

## Troubleshooting

**"Please configure team and output folder"**
- Go to Settings and complete the initial setup (select team and choose output folder)

**"Cannot finalize: Missing mandatory forms"**
- Check which forms show as "Not started" or "Draft" on the Site Detail Page
- Complete and submit all mandatory forms first

**GPS not working**
- Check that location permissions are enabled in your device settings
- If offline, make sure you've downloaded offline maps for your area

**Upload failed**
- Check your internet connection
- You can retry the upload later - your data is safe on your device

**Can't find my site**
- Check both "Ongoing Sites" and "Finished Sites" lists
- Deleted sites are moved to a "deleted" folder (ask admin)

---

## Data Safety

- All your data is stored locally on your device
- Forms are saved as you work (drafts are preserved)
- Even if upload fails, your data remains on your device
- You can always retry uploads later
- Deleted sites are moved to a "deleted" folder, not permanently erased immediately

---

## Support

If you encounter problems or have questions:
- Check the app logs (Settings → View Logs)
- Note your App UUID (shown in Settings) for technical support
- Contact your research coordinator or IT support
