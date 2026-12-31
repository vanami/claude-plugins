---
name: setup
description: Take this repository from nothing to a working CredPass login or signing integration. Creates or picks the organisation in the CredPass portal, verifies the domain, issues the mTLS certificate from a CSR made here, and writes the auth/collect code with the animated QR. Use when the user says "add CredPass", "lägg till CredPass", "log in with CredPass", or wants to port a BankID integration to CredPass.
---

# Set up CredPass in this repository

Follow the `credpass` skill in this plugin for every detail of the API. This skill is the order of work.

If there are no CredPass tools, ask the user to run `/mcp`, pick credpass and authenticate. The portal opens in the browser, and they approve with the CredPass app. Then stop until they say it is done.

1. **Look first.** Read the repository: language, web framework, where secrets and config live, and whether it already has a BankID integration. If it has, port it (the `credpass` skill has a section on porting) instead of writing a new one.
2. **Organisation.** Call `list_organisations`. Use the one the user names, or the only one there is. If there is none, propose a name from the repository and call `create_organisation`. Send its id in every later call.
3. **Domain.** Find the service's public domain in the repository's config, or ask. Call `add_domain`, give the user the TXT record it returns to publish, and call `verify_domain` once they say it is published. Ask once, with everything they need to do in one message.
4. **Certificate.** Make a P-256 key and a CSR on this machine with `openssl`, in the place the repository keeps secrets, and make sure that place is in `.gitignore`. Call `issue_certificate` with the CSR. The private key never leaves this machine and never goes into a tool call, a commit or the chat.
5. **Code.** On React, Next.js or Express, install the finished components (section 7.0 of the `credpass` skill), connect `onComplete` to the app's own session and put the button on the login page. On other stacks, write `auth` and `collect` (and `sign` if they want signing), the animated QR computed on the server, the same-device link, and a verification of `completionData` against the JWKS. Start against the test environment.
6. **Prove it.** Run the repository's tests and start the service. Show the user the QR, and let them log in with the CredPass app. Done means a real `complete` from `collect`, not code that compiles.

Never put real identity data in code, fixtures or logs. Use the synthetic person in the `credpass` skill.
