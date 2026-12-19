#      Kandy central hospital X-Ray Department Patient Assistant

A bilingual (English/Sinhala), mobile-friendly patient information website with examination guides and an optional AI chat endpoint.

## Included
- Responsive patient-facing website
- English and Sinhala interface and pre-written patient guides
- General X-ray, CT, mammography, C-arm, radiation safety, pregnancy and report information
- Netlify Function for secure server-side OpenAI API calls
- Editable department contact configuration (`data/department.json`)
- Basic content-manager page that exports an updated JSON file

## Deploy to Netlify (recommended: Git)
1. Extract this ZIP file.
2. Create a new GitHub repository and upload all files/folders, preserving the folder structure.
3. In Netlify, choose **Add new site → Import an existing project** and connect that repository.
4. Keep the build command empty. Set the publish directory to `.` if Netlify asks; the included `netlify.toml` configures the functions directory.
5. In Netlify: **Site configuration → Environment variables**, add:
   - `OPENAI_API_KEY` = your private OpenAI API key
   - `OPENAI_MODEL` = `gpt-4.1-mini` (optional; change to a model available to your API account)
6. Trigger a new deploy after adding environment variables.

Alternatively, use Netlify CLI to deploy the site with its Functions. A simple drag-and-drop static deploy may not bundle the serverless AI function, so use Git integration or Netlify CLI for the complete AI version.

The pre-written guides work without an API key. The free-text AI chat requires a valid API key and API billing/usage access. Never put the API key in `app.js`, HTML, or any public file.

## Configure WhatsApp
1. Open `/admin.html` on your deployed site.
2. Enter the department's approved WhatsApp number in international format, digits only (for example, `9477XXXXXXX`).
3. Download `department.json`.
4. Replace `data/department.json` in your project with the downloaded file and redeploy.

The content manager is a local configuration editor, not a protected multi-user admin panel. Do not treat it as secure authentication.

## Before going live — hospital approval required
- Have the radiology consultant / department head and hospital administration review every patient instruction.
- Confirm actual hospital phone/WhatsApp details, opening hours, appointment process, fees, report collection process and CT-specific protocols. The project intentionally does not invent these.
- Confirm Sinhala wording and Tamil needs with fluent reviewers.
- Add the hospital's approved privacy notice and contact details.
- Do not collect NIC numbers, patient names, medical record numbers, images or other identifiable health information through this chatbot.
- Test on Android and iPhone, and test the AI endpoint after adding the API key.
- A QR code can be generated from the final live website URL using a trusted QR-code generator, then printed only after the hospital approves the site.

## Clinical safety
This is a patient education tool, not a clinical decision support system. It does not diagnose, interpret radiographs, determine whether an examination is indicated, or replace direct advice from hospital staff. AI answers are constrained but still require clinical review before public use.
