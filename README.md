# Vanami plugins for Claude Code

A [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugins) with Vanami's plugins.

Add the marketplace once:

```sh
claude plugin marketplace add vanami/claude-plugins
```

Then install the plugins you want:

| Plugin | Install | What it does |
| --- | --- | --- |
| [isms](plugins/isms) | `claude plugin install isms@vanami` | Answers the ISO 27001 auditor's questions in your ISMS at [isms.vanami.com](https://isms.vanami.com) from your code and infrastructure |
| [invoice](plugins/invoice) | `claude plugin install invoice@vanami` | Sends e-invoices over Peppol, reminds customers of what is overdue and pays suppliers with a payment file, in your portal at [invoice.vanami.com](https://invoice.vanami.com) |
| [stepflag](plugins/stepflag) | `claude plugin install stepflag@vanami` | Works from a board in [StepFlag](https://stepflag.com): you add wishes as cards, Claude reviews them and builds the ones you approve |
| [credpass](plugins/credpass) | `claude plugin install credpass@vanami` | Adds login and signing with [CredPass](https://credpass.eu) to your service: organisation, domain and certificate in the portal, then the code |
| [saas-connect](plugins/saas-connect) | `claude plugin install saas-connect@vanami` | From a name and its plans to a running Vanami SaaS on the Vanami kit (for Vanami's own services) |

Update with `claude plugin marketplace update vanami`.

## Adding a plugin

1. Put it in `plugins/<name>/` with `.claude-plugin/plugin.json` (its `name` is `<name>`), and skills, agents and `.mcp.json` at the plugin's root.
2. Add an entry to `.claude-plugin/marketplace.json` with `"source": "./plugins/<name>"`.
3. Check with `claude plugin validate .` and `claude plugin validate plugins/<name>`, and add a row to the table above.
