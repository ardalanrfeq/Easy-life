# Easy-life

A privacy-first routine assistant that learns from the habits you choose to share, then helps you make a more realistic weekly plan.

## Product idea

For an initial learning period, Easy-life records user-approved routine information and looks for patterns such as recurring activities, preferred times, and routines that often get skipped. After seven days, it presents a weekly review and suggests small schedule adjustments. The user decides which suggestions to accept.

Easy-life should help people feel more in control of their time—not monitor them or make decisions on their behalf.

## MVP experience

1. **Choose what to track.** The user adds activities manually and may opt into specific integrations later. No silent or background tracking.
2. **Build a baseline for seven days.** Record the activity, optional time or duration, and optional note. Let the user correct or remove entries.
3. **Review patterns.** Summarize recurring routines, time preferences, and user-marked friction points. Clearly distinguish recorded facts from inferred patterns.
4. **Suggest a gentler plan.** Offer a few explainable changes, such as moving a task to a time that has worked before or leaving more buffer between activities.
5. **Ask before acting.** Suggestions remain drafts until the user approves them. Calendar changes, reminders, and other integrations require explicit permission.

## Privacy and safety principles

- Collect only the routine data needed for features the user enables.
- Make tracking visible, optional, and easy to pause.
- Do not infer or diagnose health conditions, emotions, or other sensitive traits from routine data.
- Explain why each suggestion was made and let the user dismiss or edit it.
- Provide clear controls to export and permanently delete personal data.
- Protect stored data and avoid sending it to third parties without clear consent.
- Do not describe the product as tracking “everything”; the user chooses what to share.

## Initial scope

The first release can focus on manual activity logging, a seven-day baseline, a simple weekly summary, and editable suggestions. Automated sensing, broad device permissions, and automatic schedule changes are out of scope until there is a clear user need and a consent-first design.

## Open implementation choices

The repository does not yet specify a platform or technology stack. Before implementation, decide whether the first version should be a web app, a mobile app, or a chat-based assistant, and whether routine data should be stored locally or synced to an account.
