# AI Clinic Concierge

**AI front-desk for a multi-location dental clinic.**

A conversational agent that answers patient FAQs from a knowledge base, captures appointment requests as Salesforce leads, and routes **new visitors** vs **existing patients** differently.

Built with [Tars](https://hellotars.com).

---

## Try it live

### **[Open AI Clinic Concierge →](https://neoagent.hellotars.com/chat/mrwOz1rn)**

**Live URL:** https://neoagent.hellotars.com/chat/mrwOz1rn

| Try this… | What to expect |
|-----------|----------------|
| Say you’re **new** and ask about services / locations | KB answers + soft path to book |
| Say you’re an **existing patient** and want an appointment | Faster capture of details |
| Ask only FAQs (hours, insurance, first visit) | Answers without forcing a booking |

---

## Features

| Feature | Detail |
|---------|--------|
| Knowledge-base FAQs | Services, locations, hours, first-visit info |
| Appointment requests | Name, contact, preferred location & time → **Salesforce Lead** |
| New vs returning patients | Early branch; different tone and next steps |
| Conversation context | Summary stored as a Salesforce **Task** on the lead |
| Lead temperature | **Hot / Warm / Cold** so sales knows who to call first |

---

## How the flow works

```
Greet
  → New visitor or existing patient?
       ├─ New  → Explore (KB) → optional book → Lead + Task + temperature
       └─ Existing → Quick need → book or FAQ → Lead + Task when relevant
```

**Temperature (examples):**
- **Hot** — wants a specific slot + left contact  
- **Warm** — interested in booking, flexible or partial details  
- **Cold** — FAQ only / no contact  

---

## Guardrails

- No diagnosis or treatment advice  
- Don’t invent prices or wait times not in the knowledge base  
- Clinical concerns → human staff  

---

## Repo layout

| File | Role |
|------|------|
| `README.md` | Overview + live link |
| `clinic-concierge-flow.json` | High-level node map of the agent |
| `docs/approach.md` | Design notes |

The live agent runs on Tars; this repo documents the product design and flow.

---

## Links

| | |
|---|---|
| **Live agent** | [neoagent.hellotars.com/chat/mrwOz1rn](https://neoagent.hellotars.com/chat/mrwOz1rn) |
| **Platform** | [hellotars.com](https://hellotars.com) |
