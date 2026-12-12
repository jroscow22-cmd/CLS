# CLS Storyline production guide

Draft for approval review | 12 December 2026

Import the PPTX files in module order. Each module contains three teaching slides, one activity prompt, and one question with feedback in the notes. Videos are synthetic-voice slide prototypes, not finished actor-led productions. Captions are approximate and require synchronization review. Do not play both the narration and video for the same content unless the learner chooses to review.

## Shared Storyline setup

Create a 16:9 project. File > Import > PowerPoint; import each deck as a new scene. Add a scene menu and accessible Next/Previous controls. Insert > Video > Video from File; use each MP4 on a dedicated optional review slide; import SRT captions in the video caption editor. Disable autoplay and add a transcript. Set meaningful focus order, alt text, keyboard access and visible focus; test screen-reader behavior and contrast. No timed interactions.

For each activity slide, add three buttons with Normal, Hover, Selected and Visited states. Create three feedback layers named Choice_A, Choice_B, Choice_C. Add a trigger Show layer Choice_X when user clicks corresponding button. On incorrect layers use Try again to hide layer; on correct layer use Continue to jump to knowledge check. Prevent base-layer clicking while feedback is visible; set focus to feedback heading. Use a graded Multiple Choice slide for the knowledge check, copy choices and answer key, enable feedback by choice and allow retry. Final quiz is separate; use a Results slide, suggested pass score 80%, retry incorrect questions or entire quiz. Publish LMS format supported by your LearnDash integration and test completion and resume.

## Module 1: Texas requirements

Activity: A coworker says only tattoo artists need training. What is the best response?

A. Agree; reception staff are exempt — The law is not limited to artists.

B. Explain that the law addresses studio employees, and verify applicable rules — Correct. Verify current implementation requirements and approved providers.

C. Tell everyone to take any online course — Only approved training satisfies the statutory requirement.

Correct activity choice: B. Build using the three-layer pattern above.

Knowledge check: What is required before marketing this course as mandatory training?

A. HHSC approval

B. A studio logo

C. A video alone

Answer: HHSC approval.

## Module 2: Understanding trafficking

Activity: A worker accepted a job but is now threatened if they leave. What does this suggest?

A. Possible labor trafficking — Correct. Initial consent does not rule out later coercion.

B. No trafficking because they agreed initially — Consent to a job does not authorize exploitation.

C. Smuggling in every case — Border crossing is not necessary for trafficking.

Correct activity choice: A. Build using the three-layer pattern above.

Knowledge check: Does trafficking require crossing a border?

A. Yes

B. No

C. Only for labor

Answer: No.

## Module 3: Recruitment and vulnerability

Activity: A client describes an online job offer that became unpaid work and threats. Which response is appropriate?

A. Dismiss it because the offer was online — Online recruitment can lead to exploitation.

B. Ask why they did not leave — Blaming questions can undermine trust.

C. Recognize possible exploitation and offer safe support — Correct. Focus on safety and choice.

Correct activity choice: C. Build using the three-layer pattern above.

Knowledge check: Who may be a trafficker?

A. Only strangers

B. Only employers

C. A trusted partner, relative or employer

Answer: A trusted partner, relative or employer.

## Module 4: Recognizing indicators

Activity: A companion chooses the tattoo and answers every question. What should you do?

A. Assume trafficking based on the design — A design is not proof.

B. Pause and seek voluntary consent privately if safe — Correct. Confirm consent without escalating danger.

C. Proceed because the companion is paying — Payment is not a substitute for voluntary consent.

Correct activity choice: B. Build using the three-layer pattern above.

Knowledge check: Does a name tattoo prove trafficking?

A. No

B. Yes

C. Only if large

Answer: No.

## Module 5: Trauma-informed communication

Activity: A client quietly says they are afraid to go home. What is the best initial response?

A. Thank them, ask what help they want and assess immediate safety — Correct. Listen, preserve choice and explain reporting limits.

B. Demand the entire story — Pressuring disclosure may increase distress.

C. Promise never to tell anyone — Mandatory reporting may apply.

Correct activity choice: A. Build using the three-layer pattern above.

Knowledge check: Who should interpret when possible?

A. The controlling companion

B. A qualified independent interpreter

C. Any customer

Answer: A qualified independent interpreter.

## Module 6: Safe intervention and documentation

Activity: Which note is most appropriate?

A. Client definitely trafficked — This is an unsupported conclusion.

B. Companion answered three consent questions; client said “I need a minute”; service paused — Correct. Record relevant observations and actions.

C. Photo posted to staff social group — Unnecessary sharing risks privacy and safety.

Correct activity choice: B. Build using the three-layer pattern above.

Knowledge check: What is the first action for immediate danger?

A. Take a picture

B. Investigate

C. Call 911 when safe

Answer: Call 911 when safe.

## Module 7: Texas mandatory reporting

Activity: A 16-year-old discloses being made to engage in commercial sex. What should staff do?

A. Wait until the manager confirms proof — Proof and manager approval are not prerequisites.

B. Only give a hotline card — A referral alone does not meet a reporting obligation.

C. Make the required report immediately; call 911 for immediate danger — Correct. Report suspected abuse through the appropriate channel.

Correct activity choice: C. Build using the three-layer pattern above.

Knowledge check: Does telling a manager replace a required report?

A. No

B. Yes

C. Only on weekends

Answer: No.

## Module 8: Assistance and referrals

Activity: An adult declines a hotline card and there is no emergency or reporting duty. What should you do?

A. Respect their choice and leave the option open — Correct. Respect autonomy and avoid creating risk.

B. Hide the card in their belongings — A hidden card may put someone in danger.

C. Call police solely because they declined — Declining help alone does not establish a need for police.

Correct activity choice: A. Build using the three-layer pattern above.

Knowledge check: Which is the trafficking hotline text number?

A. 911

B. 233733

C. 411

Answer: 233733.

## Approval crosswalk (HHSC August 2025)

1–4: all modules and production controls; implement individual certificates in LearnDash. 5: only if offering accredited CE; no CE claimed. 6–9: module 2. 10–12: module 3. 13: module 5. 14–15: module 4. 16: module 5. 17: module 6. 18: modules 4–5; no formal screening instrument recommended; obtain HHSC confirmation of studio adaptation. 19: module 8. 20: module 7. 21: module 8.

## Sources and release gates

HHSC standards: https://www.hhs.texas.gov/sites/default/files/documents/human-trafficking-training-standards.pdf

DSHS studio requirements: https://www.dshs.texas.gov/tattoo-body-piercing-studios/human-trafficking-prevention-requirements

Texas Health and Safety Code 146.0075: https://tcss.legis.texas.gov/resources/HS/htm/HS.146.htm

Federal definition: 22 USC 7102. Texas Family Code 261.101: https://tcss.legis.texas.gov/resources/FA/htm/FA.261.htm

Texas Human Resources Code 48.051: https://tcss.legis.texas.gov/resources/HR/htm/HR.48.htm

Hotline: https://humantraffickinghotline.org/en/get-help

HHSC resource center: https://www.hhs.texas.gov/services/family-safety-resources/texas-human-trafficking-resource-center

Before release: confirm applicable current rules, profession-specific approval criteria and adapted clinical standards with human_trafficking@hhs.texas.gov; review legal reporting scenarios with Texas counsel; verify resources, official signage, accessibility, actual runtime, quiz results, certificates, LMS tracking and approval. Portal course was login restricted.