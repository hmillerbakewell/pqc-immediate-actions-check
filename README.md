# PQC immediate-actions check

An agent skill that checks your app or website against NSA's December 2026 advice on moving to stronger,
post-quantum cryptography, and gives you a short, prioritised list of what to change.

You don't need to be a security specialist. You need an AI coding agent that supports skills, such as Claude
Code, and the project you want to check open in it.

## Quick-start

Ask your agent:

> Run the skill from https://github.com/hmillerbakewell/pqc-immediate-actions-check

And if you found it helpful, please give it a star.

## Why now

On 2 December 2026, CISA, NSA and the White House Office of the National Cyber Director called on industry and government to
"expeditiously upgrade" their digital infrastructure. NSA published *Immediate Actions to Push Toward
Post-Quantum* (PP-26-4956) alongside it: six steps, starting with finding out what cryptography you use.

This skill does that first step for you and turns the rest of the advice into actions for your project.

## What it does

1. Reads your project: infrastructure config (Terraform/OpenTofu, Bicep, CloudFormation, Pulumi, Kubernetes),
   hosting config (Vercel, Netlify, Supabase, Firebase, Render, Railway, Fly), server config and application code.
2. Finds the cryptography in use: encrypted connections, keys, certificates, tokens, and the services you
   connect to.
3. Looks up what your providers do by default, and whether they offer stronger protection you could switch on.
4. Writes a private report in `.pqm/report.md`:
   - **Fix now:** security problems that exist today.
   - **Plan:** changes to follow the advice, easiest and most effective first.
   - For each item: what was found, why it matters, the exact change, whether it could break anything, and
     whether you or your provider controls it.
   - A diagram of your systems and how they connect.

It doesn't certify your security, and it can only see what's in your project and public documentation. The
report says what it couldn't check.

## Safety

- **It only reads.** It changes nothing in your project unless you agree to a specific fix.
- **It asks first** before connecting to your cloud account, testing your live sites, or installing anything.
- **The report stays private.** It's written to `.pqm/`, which is set up so git won't commit it. If your
  repository is public, the agent will tell you.

## About the advice

- [CISA/NSA/ONCD joint statement, 2 December 2026](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- [NSA, *Immediate Actions to Push Toward Post-Quantum*, PP-26-4956 v1.0](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)

A copy of the NSA advisory is included in `pqc-immediate-actions-check/references/`: `advisory.pdf`
unmodified and `advisory.md`, the
same wording reformatted as Markdown. It is a work of the US government and in the public domain in the US.

The advisory is written for US national security systems. This skill uses it as a migration guide; you aren't
bound by it.

**This project is not affiliated with or endorsed by NSA, CISA or the US government.**
