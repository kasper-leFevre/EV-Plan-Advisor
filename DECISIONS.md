Architecture Decision Records

ADR-001

Decision:

Use Cloudflare Workers as the primary runtime.

Status:

Accepted

Reason:

* Generous free tier
* Global edge deployment
* Easy API hosting
* Good GitHub integration

⸻

ADR-002

Decision:

Keep calculation logic separate from Home Assistant.

Status:

Accepted

Reason:

Multiple consumers may need access to reimbursement estimates.

The calculation engine should not depend on Home Assistant.

⸻

ADR-003

Decision:

Use a public API as the primary integration surface.

Status:

Accepted

Reason:

Allows multiple consumers while keeping business logic centralized.

⸻

ADR-004

Decision:

Manage infrastructure using Terraform.

Status:

Accepted

Reason:

Infrastructure should be reproducible and version controlled.

⸻

ADR-005

Decision:

Use a dedicated infrastructure repository.

Status:

Accepted

Reason:

Separates application code from deployment concerns.

⸻

ADR-006

Decision:

The reimbursement estimate is based on a national average.

Status:

Accepted

Reason:

Clever publishes a single reimbursement rate for all customers.

The project must not calculate separate reimbursement rates for:

* DK1
* DK2
* Individual customers

Any customer-specific calculations must be layered on top of the national estimate.

⸻

ADR-007

Decision:

Avoid databases unless a clear need emerges.

Status:

Accepted

Reason:

Cloudflare KV is expected to be sufficient for early project phases.

Lower complexity and lower operating cost.