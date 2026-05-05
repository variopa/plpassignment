Savannah Tracker Report: AI Strategy for AfyaTech
Date: May 5, 2026
To: AfyaTech Stakeholders
Subject: Precision Prompting for Rural Maternal Health

Introduction
In rural Kenya and Uganda, precision in maternal health is a matter of life and death. Generic advice fails when it ignores the reality of 5km treks and M-Pesa dependencies. Precision prompting ensures that life-saving information is culturally resonant, logistically feasible, and actionable within the specific constraints of local infrastructure.

Prompt A: Hyper-Localized Nutrition Advice
The Challenge: Current advice ignores local staples and economic reality.

Rewritten Prompt:

"Act as a supportive local health officer (Persona). Your mission (Mission) is to provide dietary guidance to an expectant mother in rural Uganda (Audience).

Suggest (Action) how to fortify a meal primarily consisting of matooke, acknowledging it provides 60% of daily calories but lacks essential protein and iron (Information). Encourage the addition of groundnuts or silverfish (mukene). Provide this in a short, non-judgmental SMS format (Manner)."

Framework Labels:

MAP: Mission (Dietary guidance), Audience (Rural Ugandan mother), Persona (Local health officer).

AIM: Action (Suggesting fortifications), Information (Nutritional profile of matooke), Manner (Short/SMS/Encouraging).

Key Improvement: Better Cultural Alignment. By focusing on matooke rather than "lean meats" or "imported fruits," the advice becomes physically and financially accessible to the user.

Prompt B: Context-Aware Appointment Reminders
The Challenge: Users often miss visits due to travel distance and payment logistics.

Rewritten Prompt:

"Act as a logistics-focused Community Health Worker (Persona). Your mission (Mission) is to ensure mothers living >5km from a clinic (Audience) attend their next ANC visit.

Draft a reminder (Action) that tells the user to verify their M-Pesa balance for boda-boda fare tonight (Information). Remind them the clinic operates on a first-come, first-served basis starting at 8:00 AM (Information). Use a direct, helpful, and urgent tone (Manner)."

Framework Labels:

MAP: Mission (Attendance), Audience (Mothers >5km away), Persona (CHW).

AIM: Action (Drafting reminder), Information (M-Pesa/Transport/Hours), Manner (Direct/Urgent).

Key Improvement: Reduced "No-Show" Risk. This prompt addresses the specific friction points—transport funds and clinic timing—that actually cause missed appointments in rural settings.

Prompt C: Emergency Triage (CoT + Verifier)
The Challenge: Standard responses can lead to panic or dangerous delays.

Rewritten Prompt:

"Persona: You are an Emergency Triage Specialist for AfyaTech.
Mission: Assess symptoms and provide a safe path to care.
Audience: A pregnant woman feeling unwell.

Chain-of-Thought:

Identify if the user is reporting 'Red Flag' symptoms (heavy bleeding, blurred vision, or severe headache).

Assess proximity: Check if a Community Health Worker (CHW) is within walking distance for immediate assessment.

Determine transport: Calculate if travel to the district hospital is feasible via boda-boda before nightfall.

Action: Provide a 3-step instruction list.

Verifier Pattern: Before sending, verify that the response (1) prioritizes clinical intervention over home remedies, (2) does not use medical jargon, and (3) includes a specific instruction to contact the local CHW first if travel is not immediately possible."

Key Improvement: Enhanced Safety & Risk Mitigation. Using the Verifier Pattern prevents the AI from suggesting "rest" when a "Red Flag" symptom is present, ensuring high-stakes decisions are grounded in clinical safety.

Reflection
This challenge highlights that AI "intelligence" is useless if it is not "contextual." In healthcare, AI shouldn't act as a generic encyclopedia; it must be a localized navigator. By moving from urban-centric models to precision prompting, we treat the mother’s environment—distance, currency, and local diet—as primary data points rather than afterthoughts. This shifts AI’s role from a simple chatbot to a virtual Community Health Worker that understands the specific friction points of rural life, ultimately building trust and improving maternal outcomes.
