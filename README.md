# Abby — ABA Session Note Tool

**For RBTs at D&D Behavior Solutions / Miami Behavior Center**

Abby is an interactive web application that helps you draft, review, and manage ABA session notes efficiently. The tool enforces compliance with agency rules and includes built-in templates for quick documentation.

## Features

✅ **Draft Mode** — Interactive form to build session notes from scratch
- Select clients, add behaviors & programs
- Auto-format using approved vocabulary
- Live compliance checking

✅ **Review Mode** — Paste existing notes for compliance checking
- Detects banned terms
- Checks for data statements
- Validates structure

✅ **Handoff Mode** — Generate context summaries
- Quick behavior/program recap
- Reinforcer status
- BCBA flags
- Perfect for starting new conversations

## Approved Clients

- Ethan R.
- Antoni H.
- Maria S.
- James T.
- (Or enter custom client name)

## Approved Vocabulary

**Teaching Techniques:**
- Discrete Trial Training (DTT)
- Natural Environment Teaching (NET)
- Functional Communication Training (FCT)
- Pivotal Response Training (PRT)

**Reinforcement Schedules:**
- CRF (Continuous)
- FR-2, FR-3 (Fixed Ratio)
- VR-2, VR-3 (Variable Ratio)

**Prompt Levels:**
- FP (Full Physical)
- PP (Partial Physical)
- GP (Gestural)
- VP (Verbal)
- I (Independent)

## Banned Terms

These will cause instant rejection:
- "Response blocking"
- "Dysregulated"
- "Calm"
- "Alert"
- TV, Video, Tablet, Phone as reinforcers

## Installation

1. Clone this repository
   ```bash
   git clone https://github.com/Yasie-us/abby-rbt-notes.git
   cd abby-rbt-notes
   ```

2. Open `index.html` in a web browser (no server required)

## Usage

### Draft a Session Note
1. Click **✏️ Draft Note**
2. Select client and session date
3. Enter location, participants, teaching techniques
4. Add 3+ maladaptive behaviors (Antecedent → Intervention → Outcome)
5. Add 3+ skill programs (Activity → Prompt Level → Reinforcer)
6. Click **Generate Session Note**
7. Review and copy

### Review an Existing Note
1. Click **🔍 Review Note**
2. Paste your session note
3. Abby checks for:
   - Banned terms
   - Missing data statements
   - Missing next session info
   - Compliance issues
4. View results and fix issues

### Generate a Handoff Summary
1. Click **📋 Handoff**
2. Fill in behavior data, programs, reinforcers
3. Add any BCBA flags
4. Click **Generate Handoff Summary**
5. Copy and paste at the start of your next conversation

## File Structure

```
abby-rbt-notes/
├── index.html                 # Main application (no dependencies)
├── README.md                  # This file
├── approved_vocabulary.md     # Reference for approved terms
├── note_structure.md          # How to organize a session note
├── prompt_hierarchy.md        # Prompt level definitions
├── reinforcer-menu.md         # Approved reinforcers & satiation rules
├── ethan-r-bip.md            # Ethan's BIP template
└── antoni-h-bip.md           # Antoni's BIP template
```

## Compliance Rules

1. **Minimum 3 maladaptive behaviors** per session
2. **Minimum 3 skill programs** per session
3. **All behaviors/programs must be from the client's BIP**
4. **No "Response blocking" or electronic reinforcers**
5. **Data collection statement required**
6. **Next session date/location required**
7. **All interventions must include "per the BSP"**

## How It Works

- **Client-side only** — No data is sent anywhere. Your notes stay private.
- **Works offline** — Just open in a browser, no internet required.
- **Approved vocabulary** — All templates use only agency-approved terms.
- **Real-time checking** — See compliance issues as you type.

## Troubleshooting

**Note isn't generating?**
- Make sure you've selected a client
- Add at least 3 behaviors and 3 programs
- Check that all required fields are filled

**Compliance warnings showing up?**
- Check the right sidebar for the banned terms list
- Use approved vocabulary from the reference docs
- Ensure you have "per the BSP" after each intervention

**Can't copy the note?**
- Try the "Copy" button next to the note output
- Or manually select all text and copy

## Updates

Version 2.1
- Added custom client name option
- Improved compliance checking
- Better handoff summary format
- Mobile-friendly layout improvements

## Support

For questions or feature requests, contact Yasiel Perez (RBT).

---

**Built for D&D Behavior Solutions**  
Miami Behavior Center
