# Bill Su

**AI-Assisted Systems Builder**  
FinTech risk controls · Trading infrastructure · B2B workflow tools

I convert complex, ambiguous business rules into runnable systems. Architecture, rule
design, and edge-case specification are mine; implementation is accelerated with Claude
Code and GPT.

10+ years in FX / CFD / BTC markets. Working knowledge of retail broker operating models,
trader behavioral failure modes, and ASIC / FCA / CySEC-style compliance considerations.

Currently focusing on FinTech risk product, trading infrastructure, broker tooling, and
AI-assisted B2B workflow systems.

---

## Featured Projects

**SLA Execution Quality Audit** — *Broker-side compliance case study*  
Execution quality audit system for a retail FX broker. Dynamic PPM + ATR scoring model.
Profit-Neutral Principle: detection based on behavioral fingerprint, not P&L. Three-tier
governance: NORMAL / WARNING / CRITICAL with 14-day downgrade, 7-day appeal, and review
committee scoring. Tested against anonymized real-world account samples from an MT4
broker-side review context.  
→ *Case study and methodology whitepaper available upon request. Source code not public.*

---

**[MT5-DisciplineGuard](https://github.com/arrowv14340878su-beep/MT5-DisciplineGuard)**
— *Execution-layer risk enforcement for manual traders*  
L1–L4 trade classification with label-based risk policies. Dual-pool isolation: standard
pool vs. L4 isolated bucket (fully separated risk logic). No-SL state machine: grace
period → NO_VALID_SL → AUTO_SL_500 → auto-execute / retry. 17 independent state fields
per position. Designed for VPS-based MT5 runtime environments.  
→ *Architecture docs and state machine diagram in repo. Source code not public.*

---

**[MT4-RiskGuard](https://github.com/arrowv14340878su-beep/MT4-RiskGuard)**
— *External MT4 account monitoring and notification layer*  
Account-level risk monitoring, threshold-based notifications, periodic trade activity
reports, commission estimation, and VPS runtime health checks. Complements in-EA
enforcement with an outbound visibility layer.  
→ *Architecture docs and sample notification templates in repo.*

---

**[Speak Coach](https://github.com/arrowv14340878su-beep/speak-coach)**
— *AI-assisted English homework workflow prototype*  
End-to-end reading assignment system: teacher creates assignment (text / OCR / PDF input),
student submits recording, system returns word-level scoring and error highlighting. Built
to demonstrate AI service integration and product decision-making in a domain outside
finance. Not a production SaaS.  
→ *README, architecture docs, sanitized source code, 8 workflow screenshots in repo.*

---

**[TINA Booking MVP](https://github.com/arrowv14340878su-beep/teacher-booking-mvp)**
— *AI-assisted scheduling MVP for independent teachers*  
Delivered a usable v1 within 3 hours from verbal requirements. 4 functional versions in
12 hours. Delivered: weekly/monthly schedule, course category booking (KET/PET/FCE),
self-service cancellation, repeat scheduling, analytics dashboard, WeChat notification
integration. Deployed as an MVP using Railway.  
→ *Full source code and README in repo.*

---

## How I Work with AI

- **Requirement structuring:** GPT for breaking ambiguous business rules into testable specs
- **Implementation:** Claude Code for code generation, iteration, and edge-case coverage
- **Cross-validation:** Google AI Studio for independent logic review
- **Documentation:** AI-assisted whitepapers, SOPs, client notification templates,
  appeal workflows

Architecture, rule design, and judgment stay with me. AI compresses the implementation
timeline.

---

## Domain & Tech

**Trading / FinTech:** MT4 · MT5 · MQL5 · Expert Advisors · Retail FX broker operations ·
A-Book / B-Book economics · Market microstructure · Execution quality audit ·
ASIC / FCA / CySEC regulatory context · Risk state machines

**Engineering:** Python · Node.js · SQL · REST APIs · CSV processing ·
Railway / VPS deployment

**AI Workflow:** Claude Code · GPT · Google AI Studio · Prompt engineering

**Product / Docs:** State machine design · Rule engine specification ·
Compliance-oriented whitepapers · SOPs · B2B client documentation

---

## Contact

Email: arrowv14340878su@gmail.com  
Location: Guangdong, China — open to remote

---

*Project repos contain architecture documentation, methodology notes, and sanitized
code where applicable. Source code availability varies by project — see individual
repo READMEs for details.*
