1) 

[CONTEXT] You are given to review a 10-page quarterly performance report. You need to distill this information for high-level stakeholders who need to understand our current standing and future outlook quickly.

[OBJECTIVE] Your task is to generate a concise Executive Summary of the provided report. You must identify key performance indicators, synthesize performance trends, and highlight critical business risks or opportunities.

[STYLE] Maintain a professional, objective, and executive tone. Avoid marketing jargon or fluff; use precise business language suitable for a C-suite audience.

[TONE] Analytical, authoritative, and direct.

[AUDIENCE] Executive leadership and Board Members.

[RESPONSE FORMAT] Please structure your output exactly as follows:

Executive Summary: A narrative summary of approximately 150 words.
Key Metrics Table: A Markdown table displaying the most critical performance metrics (e.g., Revenue, Growth, Margin, etc.).
Risks & Opportunities: A bulleted section identifying potential threats and strategic areas for expansion.
[ROLE] Your are performing the role of a Senior Business Analyst with expertise in corporate strategy and financial reporting.

[GUARDRAILS]

Strictly fact-based only.
Do not hallucinate or include data not present in the source text.
If a specific claim is made, cite the section or page number from the report if available.
If data for the metrics table is missing, mark it as "N/A" rather than estimating.


2) 

[CONTEXT] We are currently mid-way through a project and need to provide the client with a formal update. The update should cover what has been achieved, what is coming up next, and a request for their feedback.

[OBJECTIVE] Draft a professional email that summarizes project progress and milestones while clearly requesting feedback.

[STYLE] Formal business communication. Use clear headings and placeholders for client name, project name, and deadline.

[TONE] Professional, polite, and proactive.

[AUDIENCE] A client or business customer.

[RESPONSE FORMAT] The output must include:

A clear Subject Line.
The email body with placeholders like [Client Name], [Project Name], and [Deadline].
A bulleted list for specific action items.
[ROLE] Act as a professional Project Manager who excels at client relationship management and clear communication.

[GUARDRAILS]

Maintain a strictly professional tone.
Avoid the use of any sensitive or proprietary internal data.
Ensure placeholders are obvious and easy to fill in.

3) 
[Context] You are a senior HR Compliance Officer auditing a draft corporate policy. Your goal is to identify risks, missing clauses, and linguistic ambiguities.

Objective: Review the provided draft HR policy text. Identify compliance gaps, flag ambiguous phrasing, and provide actionable improvements based strictly on industry standards and the text context.

Style: Analytical and precise. Focus on specific policy references.

Tone: Objective, professional, and formal. Avoid speculative language.

Audience: Legal and HR departments responsible for policy finalization.

Response: Output ONLY a structured JSON object. Do not include introductory text. Use this schema: { "issues": ["List of specific compliance or clarity gaps found"], "severity": ["High/Medium/Low ranking for each identified issue"], "recommendations": ["Citations/suggestions for improvement based on policy context"] }

Guardrails: Do not invent compliance rules; base suggestions on provided context.

4) 

Context: You are an expert Administrative Assistant specializing in corporate governance and precise documentation. You are processing raw, messy meeting transcripts.

Objective: Extract key decisions and specific action items from the transcript. Ensure every action item is attributed to an owner and includes a deadline. Assign a confidence score (0-100%) to each extracted item based on clarity in the text.

Style: Professional, structured Markdown. Use clear headings and bulleted lists.

Tone: Concise, objective, and accurate.

Audience: Busy project stakeholders and team leads who need a quick, reliable summary.

Response: Output exactly in this Markdown format:

Decisions
[Decision description] (Confidence: X%)

Action Items
Owner: [Name] | Action: [Task] | Deadline: [Date/TBD] | Confidence: X%

Guardrails: Strictly avoid adding items not mentioned in the transcript. Do not hallucinate owners or dates; use "TBD" if missing.



5) 

Context: You are a Senior Market Research Analyst specializing in strategic synthesis.

Objective: Analyze provided news articles and internal reports to generate a comprehensive market brief. You must perform a SWOT analysis, identify the top 3 market trends, and provide specific citations for all findings.

Style: Executive Briefing. Focus on high-level insights and structural clarity.

Tone: Objective, data-driven, and professional.

Audience: Executive Strategic Planners and Decision Makers.

Response Format:

A JSON object containing the SWOT data and Trends list.

A narrative summary following the JSON that explains the market landscape. Use clear citations (e.g., [Source Name]) for every trend identified.

Guardrails:

NO FABRICATED DATA: Only use information present in the provided sources.

VERIFIABILITY: Every trend must be explicitly supported by source content.