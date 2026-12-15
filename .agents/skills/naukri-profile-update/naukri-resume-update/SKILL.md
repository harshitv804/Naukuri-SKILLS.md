---
name: Naukri Resume Update
description: Replace the resume on a logged-in Naukri.com profile with a new PDF (or doc/docx/rtf) file using the browse browser MCP. Use when the user asks to update, replace, or upload their Naukri resume.
---

# Naukri Resume Update

Replaces the user's Naukri resume with a new file. Needs the shared prerequisites from the `naukri-profile-update` root skill: browse MCP connected, user logged in, profile page open in a tab.

## Constraints

- Naukri accepts doc, docx, rtf and pdf files up to 2 MB. Check the file size before uploading.
- The upload input is `input#attachCV` (`aria-label="Upload resume"`). The visible "Update resume" button (`input.dummyUpload`) opens a native file chooser the agent cannot drive, so do not click it. Target the input directly with the upload tool.
- The "Update" quick link next to "Resume Update" does not open a usable dialog. Ignore it and upload straight to `#attachCV`.

## Steps

1. Locate and stage the file. Find the resume in the workspace, with `glob` for example. The upload tool accepts an absolute path inside the relay's file root, or inline `{ name, data }` base64 for files that are not on this machine. If a path is rejected, the error message reveals the file root; on this machine it is `C:\Users\TADASHI\AppData\Local\Temp`. Copy the file there with a plain absolute path:

   ```powershell
   Copy-Item '<source.pdf>' 'C:\Users\TADASHI\AppData\Local\Temp\<name>.pdf' -Force
   ```

2. Upload. Set the file on the input. Naukri's change handler uploads it automatically, without opening a chooser:

   ```js
   await tools.browse.upload({
     tab: <tabId>,
     selector: "#attachCV",
     files: "C:\\Users\\TADASHI\\AppData\\Local\\Temp\\<name>.pdf",
     timeout: 60000,
   })
   ```

   A successful upload returns `{ target: "button \"Upload resume\" (#attachCV)", files: [...], via: "copy" }`.

3. Verify. Pause with `tools.browse.wait_for({ tab, ms: 4000 })`, then check `document.body.innerText` through `tools.browse.eval`:
   - Success banner: `Resume has been successfully uploaded.`
   - The Resume section shows the new filename and `Uploaded on <date>`.
   If neither appears, re-check the file size and format, and retry the upload once before reporting failure.
   When you re-upload a file with the same filename that is already on the profile (a repeat run, for example), the banner may not appear. The Resume section's filename and `Uploaded on <date>` are then the reliable check.

4. Clean up. Delete the staged copy from the temp root (`Remove-Item '<temp path>' -Force`).

## Notes

- Naukri re-parses the resume after upload. The resume headline and key skills may only refresh after review, and the profile can show "Approval Pending" in the meantime.
- Do not click "Delete resume" or download the resume unless the user asks.
- Report the old and new resume (filename and upload date) back to the user.

## Self-improvement

- If this procedure fails or works differently than documented (Naukri changes the upload input, the success banner, or the accepted formats and size limit), fix the run and then update this file in the same session. Correct the steps, selectors, constraints and notes so the next run works on the first try.
