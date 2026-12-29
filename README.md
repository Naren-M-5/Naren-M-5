# Naren M

**Applied AI & Python backend development** · Chennai, India

I build Python APIs and AI tools that help people make decisions when the evidence is incomplete. In REWIND, for example, an AI agent can investigate a payment timeout, but only deterministic rules can authorize a refund.

I'm studying Computer Science and Business Systems at Panimalar Engineering College (B.Tech, 2028). **Open to applied AI and software engineering internships** in Chennai, Bengaluru, or remotely.

[LinkedIn](https://www.linkedin.com/in/naren007/) · [Devpost](https://devpost.com/nen638057) · [LeetCode](https://leetcode.com/u/Naren-M/) · [Codeforces](https://codeforces.com/profile/Naren_M)

## Selected projects

### [REWIND](https://github.com/Naren-M-5/rewind) · Payment recovery

What happens when a checkout times out after the customer has paid? REWIND checks PayPal, merchant records, and delivery status before choosing a refund, redelivery, or human review. Stable request IDs guard against duplicate actions.

- Verified three [PayPal Sandbox scenarios](https://github.com/Naren-M-5/rewind/tree/main/docs/sandbox-evidence), including a confirmed refund.
- Evaluated the investigator with Qwen3 8B through Ollama. It passed [all six local model cases](https://github.com/Naren-M-5/rewind/blob/main/docs/ai-evidence/ai-eval-qwen3-6-of-6.json).
- Compared [DistilBERT with logistic regression](https://github.com/Naren-M-5/rewind/blob/main/ml_experiment/results_comparison.md) in a separate experiment on 50 synthetic cases.

`Python` `FastAPI` `SQLite` `Pydantic` `Ollama` · [PayPal AI Hackathon submission](https://devpost.com/software/rewind-evidence-first-payment-recovery)

### [GuardianMesh](https://github.com/Naren-M-5/GuardianMesh) · Explainable home monitoring

GuardianMesh groups device events into a timeline and explains which signals raised the risk score. Homeowners can see how removing an event would change the assessment. Only patterns they confirm as benign influence the household baseline.

- Checked the engine against 7 synthetic scenarios and 42 automated tests.

`Python` `FastAPI` `Next.js` `SQLite` · [Amazon Developer Hackathon submission](https://devpost.com/software/guardianmesh)

### [PrepWise AI](https://github.com/Naren-M-5/PrepWise-AI) · Study assistant

Built nine Flask endpoints that turn lecture PDFs into summaries, quizzes, flashcards, and revision plans. Local fallbacks keep study tools available when the Gemini API fails.

`React` `TypeScript` `Flask` `Gemini API` · [Open the app](https://prep-wise-ai-roan.vercel.app/)

### [Support Triage Agent](https://github.com/Naren-M-5/support-triage-agent) · Offline ticket routing

Built a Python command-line tool that searches each company's documentation separately, drafts responses from matching passages, and escalates high-risk or unsupported requests for human review.

## More work

[AI Career Copilot](https://github.com/Naren-M-5/AI-Career-Copilot) · [ArenaFlow AI](https://github.com/Naren-M-5/arenaflow-ai) · [Mantis Labs](https://mantislabs.netlify.app)

![GitHub contribution activity](./assets/build-activity.svg)
