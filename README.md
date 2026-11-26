# SOA-C03 Drill

Interactive practice for the **AWS Certified CloudOps Engineer – Associate (SOA-C03)** exam, written for engineers
who already know Azure.

**Open it:** https://charalampos12.github.io/soa-c03-drill/

- **Practice:** exam-style questions. After each answer, every option explains why it is right or wrong, plus the
  giveaway keyword, the Azure equivalent and an official source with a confidence level.
- **Flashcards:** Azure → AWS mappings.
- **Concepts:** diagrams of the mechanisms behind many questions (policy evaluation, VPC routing, SG vs NACL, DR
  strategies, automated remediation).
- **Progress:** by exam domain and by module, saved in your browser only.

Content lives in `data/questions.json` and `data/flashcards.json`. Sources are official AWS documentation (and
Microsoft Learn for the Azure side). This is personal study material, not affiliated with or endorsed by AWS or
Microsoft. Always check the current exam guide and service documentation.

Run locally: `python3 -m http.server 8765` in this folder, then open http://localhost:8765.
