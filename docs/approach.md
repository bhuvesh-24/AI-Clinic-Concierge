# Design notes

## Goals

- Answer common clinic questions from a knowledge base  
- Capture appointment intent as a Salesforce Lead  
- Treat first-time visitors and existing patients differently  
- Give sales context (Task + hot/warm/cold) without a long form  

## Decisions

1. **Branch early (new vs existing)** — education vs speed.  
2. **KB for FAQs, structured fields for bookings** — usable CRM data.  
3. **Temperature from behavior** — prioritize follow-ups without surveys.  
4. **Task on Lead** — conversation context before the first call.  

## Guardrails

No diagnosis, no invented prices/wait times, escalate clinical issues to staff.
