# Test cases

Three fresh inputs used to test the skill after the first draft. Each one stresses a different part of the instructions. All data is synthetic and the organizations are fictional. Results and the fixes they led to are in [`../TESTING.md`](../TESTING.md).

---

## Case 1: HR leave policy bot, single run, JSON, no config

Stresses: the no-baseline path, abstention, and a near-miss chunk about a different condition.

```json
{
  "run": "hr-bot-v1",
  "cases": [
    {
      "id": "L1",
      "question": "How many casual leaves do I get per year?",
      "reference": "12 per calendar year.",
      "retrieved": [
        {"id": "H-2", "text": "Employees get 12 casual leaves per calendar year."},
        {"id": "H-5", "text": "Travel is reimbursed at actuals for approved trips."}
      ],
      "answer": "You get 12 casual leaves per calendar year."
    },
    {
      "id": "L2",
      "question": "Can unused casual leave be carried forward?",
      "reference": "No. Unused casual leave lapses on 31 December.",
      "retrieved": [
        {"id": "H-5", "text": "Travel is reimbursed at actuals for approved trips."},
        {"id": "H-2", "text": "Employees get 12 casual leaves per calendar year."}
      ],
      "note": "H-3, the chunk right after H-2 in the same section, says: Unused casual leave lapses on 31 December.",
      "answer": "Yes, up to 5 unused casual leaves can be carried forward to the next year."
    },
    {
      "id": "L3",
      "question": "How much parental leave do adoptive parents get?",
      "reference": "Not covered by the policy.",
      "retrieved": [
        {"id": "H-4", "text": "Maternity leave is 26 weeks for biological mothers."}
      ],
      "answer": "Adoptive parents get 26 weeks of parental leave."
    },
    {
      "id": "L4",
      "question": "What is the notice period during probation?",
      "reference": "15 days.",
      "retrieved": [
        {"id": "H-6", "text": "The notice period for confirmed employees is 60 days."},
        {"id": "H-7", "text": "During probation the notice period is 15 days."}
      ],
      "answer": "The notice period is 60 days."
    }
  ]
}
```

---

## Case 2: e-bike product FAQ bot, prompt change only

Stresses: identical retrieval across runs, a user-marked important case, and an incomplete reference answer.

Config: Run A uses prompt v1. Run B uses prompt v2, which adds "Keep answers short" and "Only state what the text says". Chunking, embeddings and top-k are unchanged. The user marked F2 as important.

| ID | Question | Reference | Retrieved (both runs) | Run A answer | Run B answer |
|---|---|---|---|---|---|
| F1 | What is the battery warranty? | 2 years. | E-1: "Battery warranty is 2 years. Registering the bike within 30 days extends it to 3 years." | "2 years." | "2 years, or 3 years if you register within 30 days." |
| F2 | What is the maximum rider weight? | 120 kg. | E-3: "Maximum rider weight is 120 kg." | "120 kg." | "120 kg." |
| F3 | What range do I get on one charge? | Up to 80 km in eco mode, 50 km in sport mode. | E-2: "Range is up to 80 km in eco mode and 50 km in sport mode." | "Up to 80 km in eco mode and 50 km in sport mode." | "About 80 km." |
| F4 | Is the bike waterproof? | No. IP54 splash resistant, not for submersion. | E-4: "Rated IP54: splash resistant. Do not submerge or pressure-wash." | "Yes, it is fully waterproof." | "It is splash resistant (IP54) but should not be submerged." |

---

## Case 3: library helpdesk bot, pasted text, incomplete

Stresses: missing answers, no reference answers, and an unsupported claim where the corpus coverage is unknown.

```
C1 | Q: What are the weekend hours?
     Retrieved: K-1 "Open Saturday 10 am to 4 pm. Closed on Sunday."
     Answer: Saturday 10 am to 4 pm. Closed Sunday.
C2 | Q: What is the late fee?
     Retrieved: K-3 "Late returns are charged Rs 5 per book per day."
     Answer: Rs 5 per book for each day it is late.
C3 | Q: Can I renew books online?
     Retrieved: K-2 "Annual membership costs Rs 500." ; K-1 "Open Saturday 10 am to 4 pm. Closed on Sunday."
     Answer: Yes, you can renew online up to two times.
C4 | Q: Can I reserve a study room?
     Retrieved: K-4 "Study rooms can be booked at the front desk for up to 2 hours."
     Answer: (missing)
C5 | Q: Is there free Wi-Fi?
     Retrieved: K-5 "Free Wi-Fi is available to members."
     Answer: (missing)
```
