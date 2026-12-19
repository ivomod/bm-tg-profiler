# BM TG Profiler — Web App Manual

The web app lets you save profiles (lists of DMR talk groups) and apply them to a BrandMeister device in one click. It runs entirely in the browser, no backend — it talks directly to the BrandMeister API (`api.brandmeister.network`).

## 1. How it works

- No install, no backend — just open `index.html` or visit the hosted page (GitHub Pages).
- All data (token, device list, profiles, talk group name cache, language, theme) is stored locally in the browser's `localStorage`. Nothing is sent anywhere except to BrandMeister itself.
- The API token never leaves the browser — it's only sent in the `Authorization: Bearer <token>` header to the BrandMeister API.
- Applying a profile always runs the same 5-step sequence on the selected **time slot** (0 = simplex, 1, 2):
  1. Delete all existing static talk groups on that slot.
  2. Drop dynamic groups.
  3. Drop the current call route.
  4. Reset the device's connection context.
  5. Add the static talk groups from the selected profile.
- Slots other than the selected one are never touched.

## 2. Adding the API key (token)

1. In the **Settings** card, enter your **BrandMeister API Token** in the field with the lock icon (the eye icon shows/hides the value).
2. Generate the token on the BrandMeister site — the link under the token field points to the instructions (`Introducing User API Keys`).
3. Click **Save Settings** to store the token (along with callsign, device, and slot) in `localStorage`.

Without a token you can't fetch devices or apply a profile.

## 3. Adding/selecting a device

1. Enter your **callsign** in the field above the device list — it's automatically uppercased.
2. Click **Fetch** — the app queries the API for all devices registered under that callsign and fills the dropdown.
3. Newly found devices are added to the locally saved device list (remembered for next time).
4. Pick the right device from the **Device** dropdown.
5. Set the **Slot** (0/1/2) — defaults to 0 (simplex).
6. Click **Save Settings** to remember the choice.

## 4. Managing profiles

A profile = a name + a list of talk group IDs.

- **New profile**: the **New** button in the Profiles card opens a modal. Enter a name, add TG IDs one by one (the field + **Add** button, Enter works too).
- **Importing a TG list** in the modal: paste JSON (**Paste** field) or load from a file (**File**) — expected format is a list of IDs or an object with `static_groups`.
- **Editing a profile**: click a profile in the list, then the edit icon — opens the same modal pre-filled.
- **Deleting a profile**: use the trash icon on the profile — if the deleted profile was currently selected, the selection is cleared.
- **Reordering profiles**: the ⏫ / ⬆️ / ⬇️ / ⏬ buttons under each profile move it to the top, one step up, one step down, or to the bottom. The order is saved and kept by **Export all**.
- **Exporting a single profile**: the export icon on the profile saves it as a JSON file.
- **Export all profiles / Import all profiles**: buttons in the Profiles card toolbar (**Export all** / **Import all**) — work on the whole profile list at once, useful for backup or moving to another computer.
- **Saving the device's current groups as a profile**: after **View Current Groups** (see below), the **Save as profile** button in the results card creates a new profile from the detected TGs.

## 5. Applying profiles

1. Click a profile in the left-hand list to select it (highlight + the label above the steps updates).
2. Click **Apply Profile** — a confirmation modal appears showing the profile name, talk group count, and selected slot. This action is not reversible except by applying another profile, so check the details before confirming.
3. After confirming, the app runs the 5-step sequence from section 1, showing progress on five dots (Delete → Drop dynamic → Drop call → Reset → Add) plus a timestamped activity log.
4. Status is shown as a badge: **idle → running → ok/err**.

Setting a single talk group: the **Single Talk Group** card above Profiles lists every talk group from all profiles, without duplicates, sorted by number. The list refreshes each time profiles change. Click a TG, confirm, and the same 5-step sequence runs with that TG as the only static group on the selected slot. The profile selection stays as it was.

Other buttons in the Apply card:
- **View Current Groups** — fetches and shows the current static talk groups on the selected slot (with names, if cached).
- **Clear Slot** — removes all static groups from the selected slot without adding new ones (asks for confirmation first).
- **Clear Log** — clears the activity log in the UI (does not affect the device).

Talk group names are fetched from the API and cached locally for 24h to limit the number of requests.
