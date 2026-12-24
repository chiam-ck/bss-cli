# Connect to the user's existing deployment

The Rust BSS-CLI reads local environment variables and can bootstrap a repository-local `.env` (existing environment values take precedence). The operator must install the CLI from their own trusted BSS-CLI deployment first; this skill does not install it or start services.

For a standard local Compose deployment, the CLI runtime recognizes these service URL settings. The sample below is **illustrative local configuration only**, not a shell script to run or an instruction to overwrite existing settings. The operator substitutes their own verified URLs; do not reach a remote or default endpoint until it is confirmed to be the intended deployment.

| Variable | Local Compose example |
|---|---|
| BSS_CATALOG_URL | http://localhost:8001 |
| BSS_CRM_URL | http://localhost:8002 |
| BSS_PAYMENT_URL | http://localhost:8003 |
| BSS_COM_URL | http://localhost:8004 |
| BSS_SOM_URL | http://localhost:8005 |
| BSS_SUBSCRIPTION_URL | http://localhost:8006 |
| BSS_MEDIATION_URL | http://localhost:8007 |
| BSS_PROVISIONING_URL | http://localhost:8010 |
| BSS_JAEGER_UI_URL | http://localhost:16686 (explicitly set for tracing) |
| BSS_API_TOKEN | Operator configures locally; no value in this package |

Inventory is part of CRM and shares its URL. The CLI authenticates through the deployment's perimeter token; the direct CLI ordinarily uses its configured default service identity. Do not confuse a valid token with permission to inspect every customer. Never ask a buyer to paste a credential into the agent conversation, nor print environment variables or open the credential file. Use the existing environment or ask the operator to configure it out of band. A remote deployment should use its approved private access or HTTPS routes, not public unauthenticated service ports.

Check `bss --help`, then `bss catalog list`. A successful catalog read confirms that service only; other services can fail independently. For traces, check `bss trace services` after the Jaeger URL has been explicitly verified. If the CLI is missing, stop and tell the operator to follow the project's deployment documentation independently. If it returns authentication errors, stop and ask the operator to verify local configuration (do not try keys). Connection failures do not authorize changing network settings or starting infrastructure.

Reference implementation: the public BSS-CLI repository, specifically `cli/src/main.rs`, `cli/src/runtime.rs` and `crates/bss-clients/src/jaeger.rs`. The package has no account, server or paid service of its own.
