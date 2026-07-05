# AshpanOS Compliance Notes
## working doc — not the official record, that's in the binder on Reza's desk

last meaningful update: sometime in April, maybe May. I'll fix the date later.
TODO: fix the date

---

## EPA Stack Testing

### Schedule (as of Q1 2026, assuming nothing blows up)

Boiler Unit 3 and Unit 5 are due for Method 19 testing before end of Q3. Unit 2 got a variance extension through December because of the flue damper replacement that we never actually finished — Yusuf said the actuator was backordered, I'm putting that in writing here.

Stack test vendor: currently using Environ Analytics. The contact is a guy named "Phil" who only responds to faxes. Actual faxes. I am not making this up.

| Unit | Last Tested | Next Due | Method | Notes |
|------|-------------|----------|--------|-------|
| Unit 2 | 2024-08-12 | 2026-12-01 | M-19 | variance ext., see file #44-B |
| Unit 3 | 2023-11-03 | **2026-09-30** | M-19, M-26 | overdue if we miss this |
| Unit 5 | 2024-02-27 | **2026-09-30** | M-19 | NOx limits tightened in March, re-check permit |
| Unit 7 | 2025-01-15 | 2027-01-15 | M-19 | fine, don't touch |

Unit 3's last test had a "conditional pass" on particulates because the opacity meter was reading 3% high and Phil's team used the uncorrected numbers. The state accepted it. I don't know why and I'm not going to ask. File is in `/docs/archive/unit3_stack_2023_CONDITIONAL.pdf` — do not delete.

### Permit Limits to Remember

- NOx: 0.10 lb/MMBtu (Unit 5 permit was 0.12 before March amendment — the dashboard still shows 0.12, that's #JIRA-3341, Priya owns it, it's been open since March 8)
- SO₂: 0.50 lb/MMBtu, we're never close to this, natural gas
- CO: 400 ppm corrected to 3% O₂
- Opacity: 20% (6-minute average), 27% instantaneous

> **nota bene**: the opacity threshold is often misread as 20% instantaneous by ops staff. it is NOT. put this in the UI somewhere prominent. filed as #JIRA-3508.

---

## ASME Boiler and Pressure Vessel Code

### Which section actually applies to us

Section I — Power Boilers. That's us. Not Section IV (heating boilers), not Section VIII. I've had this argument with three different contractors. We are a power plant that happens to be inside a hospital. High pressure steam. Section I.

Unit 3 and 5 are operating at 175 psig. Unit 2 runs at 150 psig since the PRV rebuild in February (Reza dropped it as a temporary measure and then it just... stayed there).

### Inspection calendar

State jurisdiction, annual certificate inspection. Our inspector is Gareth from the state office — he's actually pretty reasonable as long as you have the logbooks organized before he walks in. One time Nikolai forgot to have the low-water cutoff test logs and Gareth stood there for 45 minutes while Nikolai printed them. Don't be Nikolai.

Next certificate inspections:
- Unit 2: **2026-10-14** (scheduled with Gareth's office)
- Unit 3: **2026-11-03**
- Unit 5: **2026-08-19** — this one is soon, someone needs to audit the blowdown logs

### PRV testing

Quarterly manual testing, annual lift testing by a certified shop. We use Apex Valve in Bridgeport. Lead time is 6 weeks minimum, Reza learned this the hard way in 2023.

Annual PRV cert records should be in the system but honestly half of them are still paper in the binder. Someone needs to scan those. Not me. I'm doing this at 2am.

// TODO: ask Fatima if she has the 2024 PRV certs already digitized somewhere

### Code editions in use

Our boilers were stamped to ASME Section I, 2013 edition. The state grandfathers this. We do not need to re-stamp to 2021 edition unless we do major repairs. Do not do major repairs if you can avoid it. Everything costs more than you think and takes longer.

There's a grey area on Unit 3 — the superheater replacement in 2021 was technically a major repair but it was classified as "like-for-like replacement" by the contractor. Gareth accepted it. I'm not opening that can of worms. Neither should you.

---

## CR-2291

### Background (the short version)

CR-2291 was opened on September 14, 2021. It has been open for — let me count — four and a half years. The issue is a dispute about whether our continuous blowdown conductivity setpoints need to be documented as a "safety limit" in the formal safety limit log under the hospital's Joint Commission requirements, or whether they're just an "operational parameter" under the ops manual.

This sounds boring. It is boring. But it matters because:

1. If it's a "safety limit," it goes in the official log which is reviewed by The Joint, and any deviation needs a formal deviation report
2. If it's an "operational parameter," Yusuf can just change it during his shift and write it in the paper log which nobody reads until something breaks

### Why it hasn't been closed

Dave (full name: Dave Kowalczyk, Chief Plant Engineer, 34 years, counts the days until retirement out loud every Monday morning) has a position on this. His position is that conductivity setpoints are operational parameters, have always been operational parameters, and the reason they're being asked about now is because someone in Facilities administration read a PDF about "best practices" and decided to make it his problem.

Dave is not wrong that the setpoints are operational. He's not exactly right either, because the 2019 Joint Commission survey did flag "documentation gaps" in our chemistry control limits, which is what started this whole thing. But Dave was there in 2019 and his read is that the surveyor was just having a bad day.

The Facilities VP (Margaret, who has since left for a health system in Phoenix) originally sided with The Joint Commission interpretation. She wrote a memo. Dave wrote a longer memo in response. Margaret wrote another memo. Dave attached a copy of the 1988 edition of ASME PTC 12.1 to his memo, which is the wrong document, but it was 52 pages and nobody argued with him.

Then Margaret left.

### Current status

Pending. The new Facilities VP (Sandra, still figuring out where the plant is) hasn't been briefed on this. We could brief her and risk her reopening the whole thing with fresh energy, or we can let it sit.

The current conductivity setpoint is 2500 µS/cm on continuous blowdown, with a manual blowdown triggered at 3200. These numbers are reasonable. Nothing is exploding. The water chemistry reports from the treatment vendor look fine.

Reza's opinion: "leave it."
Yusuf's opinion: "whatever Dave says."
My opinion: CR-2291 should remain open until Dave retires (projected: 14 months, assuming his knee replacement goes okay), at which point we bring in a fresh set of eyes, call the setpoints operational parameters, update the ops manual to make it explicit, and close the ticket.

There is no technical reason this ticket is open. It is open because the political cost of forcing a resolution is higher than the cost of leaving it open. This is healthcare facilities management.

// CR-2291 wird nicht geschlossen. Das ist die Regel. Frag nicht.

### What the code actually says (for reference, if Sandra asks)

ASME PTC 12.2 (Steam Surface Condensers) and ASME PTC 12.1 (closed feedwater heaters) don't directly address boiler water chemistry setpoints. The relevant guidance is in ABMA (American Boiler Manufacturers Association) recommendations and the water treatment vendor's program. Neither of these are "codes" in the regulatory sense.

Joint Commission EC.02.05.07 covers utility management and requires that "the hospital maintains the operational components of the utility systems." The EP language about "ranges of acceptable parameters" is what got us here. It says "ranges." Dave says conductivity has a range in the ops manual. He's right. But it's not labeled as a formal "limit."

This is genuinely ambiguous. I have read this EP four times. It is ambiguous.

If someone from The Joint is reading this: we have excellent water chemistry. The hospital has not experienced a single scale-related incident since 2017 (and that was Unit 2's fault, before the new treatment program). Please close CR-2291 on our behalf, from the outside. Thank you.

### Files related to CR-2291

- `docs/archive/cr2291_dave_memo_v1.pdf`
- `docs/archive/cr2291_dave_memo_v2_with_attachment.pdf` (the 1988 PTC one)
- `docs/archive/cr2291_margaret_response_final_FINAL.pdf`
- `docs/archive/cr2291_margaret_response_final_FINAL_v2.pdf` (yes there are two FINALs)
- `docs/archive/cr2291_vendor_chemistry_summary_2023.pdf` — this one is actually useful
- somewhere there's a spreadsheet Nikolai made comparing our setpoints to "industry benchmarks" he found on a forum. I don't know where it is. It showed we're normal.

---

## Other Stuff (miscellaneous compliance that doesn't fit above)

### NFPA 85 (Boiler and Combustion Systems Hazards Code)

We're required to have functional burner management systems with manual and automatic interlocks tested quarterly. This is in the ops procedure already. Just making sure it's here too because the state fire marshal asked about it during the 2024 inspection and Yusuf blanked.

### NFPA 99 (Healthcare Facilities)

Chapter 6 applies to us specifically because we're classified as supporting a healthcare facility. Reza has a copy. It's annotated in three colors, which is a system only Reza understands.

### Water treatment logs

We're supposed to be logging pH, hardness, conductivity, sulfite residual, and inhibitor concentration weekly. In practice it's every 8-12 days because the treatment vendor only comes by when they feel like it. This is fine until it isn't. Someone should probably make the vendor hold to the contract schedule. Not tonight.

---

*these are running notes, not the official compliance record. if you're using this document for a regulatory response you've made a mistake. the official records are: (1) Reza's binder, (2) the vendor portal for water treatment, (3) the state boiler bureau online system.*

*— written between 1:47am and 3:22am because the CI pipeline was down and I had nothing else to do*