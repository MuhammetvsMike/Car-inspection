# Vehicle Inspection Checklist

A free, open-source, single-file web app for inspecting used and salvage cars before you buy or list them. It works on your phone, needs no account and runs on any free static host.

## What it does

- About 130 checks in 12 sections: title & VIN, exterior, lights, wheels/tires/brakes, interior, airbags/SRS, under hood, frame, undercarriage and road test
- **Salvage mode** adds two more sections: flood/water check and salvage damage assessment
- Each item can be marked **Pass / Fail / N/A**, and you can add a note, a repair cost and photos to it
- Tread depth (/32) and brake pad (mm) readings, with a warning at 4/32 or less and 3 mm or less. The A/C vent temperature is flagged at 50°F or above
- A "Mark the rest Pass" button in each section
- A live total of the repair estimate, price plus repairs, and estimated profit
- **Export PDF**: builds a clean report (failed items and photos first, then the full checklist and a signature line) and opens the print screen. Choose "Save as PDF"
- Saves every inspection in the browser (localStorage). Use **Back up all (JSON)** and **Restore backup** to move inspections between devices

## Host it for free (pick one)

### GitHub Pages
1. Create a new public repo, for example `car-inspection`.
2. Upload `index.html`, `README.md` and `LICENSE`.
3. Go to **Settings → Pages**, set Source to "Deploy from a branch", pick `main` and `/ (root)`, then save.
4. Your site will be live at `https://YOUR-USERNAME.github.io/car-inspection/` in about a minute.

### Netlify Drop (no account setup needed to try)
Drag the folder onto https://app.netlify.com/drop.

### Cloudflare Pages
Connect the GitHub repo and leave the build command empty.

On your phone, open the site and choose **Add to Home Screen** so it opens like an app.

## Customize the checklist

Every item is listed in the `S` array near the top of the `<script>` in `index.html`.

- To add an item, add a string to a section's `items` list.
- To add a measured item, use `['Name', 'unit', lowWarn, highWarn]`, for example `['LF tire tread','/32',4]`.
- `salv:1` on a section means it only shows in Salvage mode.

Item IDs come from the item names. If you rename an item, the results already saved for it under the old name won't show anymore.

## Notes

- Photos are shrunk to about 900 px before they're saved. Browser storage holds about 5 MB, so back up and delete old inspections now and then.
- Data stays on your device. Nothing is sent to a server.

## License

MIT. See `LICENSE`.
