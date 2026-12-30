# credpass — Claude Code plugin for CredPass

Add login and signing with [CredPass](https://credpass.eu), the digital ID people set up from their passport or national ID card. The API follows Swedish BankID, so a BankID integration ports in hours.

```sh
claude plugin marketplace add vanami/claude-plugins
claude plugin install credpass@vanami
```

Start `claude` in your repository, run `/mcp`, pick credpass and authenticate. The CredPass portal opens in your browser and you approve the connection by scanning a QR code with the CredPass app. There are no API keys. Then run `/credpass:setup`, or just ask Claude to add CredPass login.

| Skill | What it does |
| --- | --- |
| `/credpass:setup` | From nothing to a working login: organisation, domain, certificate, code, and a real login with your phone |
| `credpass` | The full integration contract for the agent: RP API, animated QR, hint codes, offline verification, porting from BankID, troubleshooting. Loads by itself when you work on a CredPass integration |

Claude acts as you in the CredPass portal, with your rights. You see the connection under **Developers → Connected apps** at [portal.credpass.eu](https://portal.credpass.eu), where you can disconnect it at once. The private key for your certificate is made on your machine and never sent anywhere.

Guide for people: [credpass.eu/developers](https://credpass.eu/developers).
