# IT Leadership & Operations Notes

I have learned that keeping IT services running takes more than knowing the right command. Someone has to understand the impact, decide what needs attention first, keep people informed and make sure the work is handed over properly.

I have worked alongside technical teams, users and vendors on infrastructure and service issues. I am also working to grow further into IT leadership. These notes collect the habits I try to follow and a few templates that can be adapted to a team's actual process. They are not a record of a particular team structure, budget or KPI result.

## When something breaks

My first questions are usually simple: what stopped working, who is affected, when did it start and is there a safe workaround? I want to know the business impact before deciding how urgent the technical fix is.

A basic incident flow looks like this:

```mermaid
flowchart TD
  A[Issue reported or alert received] --> B[Understand impact and scope]
  B --> C[Record facts and assign an owner]
  C --> D[Investigate and keep people updated]
  D --> E{Service working again?}
  E -- No --> F[Try workaround or involve vendor/team]
  F --> D
  E -- Yes --> G[Check with the affected user or service owner]
  G --> H[Record outcome and remaining work]
  H --> I[Review what should change next time]
```

### Setting priority

The labels below are examples. Every organization should set its own response targets and severity rules.

| Priority | Example | What I would focus on |
|---|---|---|
| Critical | A core service or several sites are down | Get the right people involved, restore service and send regular updates |
| High | A key department or important function is badly affected | Give it a clear owner and keep the investigation moving |
| Medium | A smaller group is affected and has a workaround | Agree a restoration plan and keep users informed |
| Low | An individual request or non-urgent improvement | Schedule it and make sure it does not disappear from the queue |

In a small team, one person may handle several roles. I still want the responsibilities to be clear: who is coordinating, who is investigating, who can confirm business impact and who is speaking with the vendor.

## Working with people

I do not think coordination means watching every command someone runs. It means making sure the person doing the work understands why it matters, what the expected result is and when to ask for help.

For a shared task list, I would keep the information simple:

| Work item | Owner | Priority | Dependency | Next update | Status |
|---|---|---|---|---|---|
| Example: WAN fault follow-up | Assigned engineer | High | Provider NOC | 11:30 | In progress |
| Example: backup restore test | Assigned engineer | Medium | Test storage | Planned window | Scheduled |
| Example: access request | Service desk | Low | Approval | Next review | Waiting |

These are sample entries, not actual employee or incident records.

A few things I try to do:
- Give a task one clear owner and explain what “done” should look like.
- Check workload before assigning more work to someone who is already handling an incident.
- Pair a colleague with a reviewer when a change has a high risk.
- Share what I know, and ask when I do not know something.
- Give credit to the people who did the work.
- Discuss mistakes using facts. Hiding a problem or blaming someone does not help the next person fix it.

## Managing time when everything feels urgent

I start by looking at open incidents, alerts, planned changes and handover notes. If a critical issue comes in, the plan for the day may have to change. I try to make sure the work that gets displaced is recorded and rescheduled instead of being forgotten.

When several requests compete for attention, I consider:
1. Is a business-critical service unavailable?
2. Is there a security, safety or data-loss risk?
3. Is another team waiting on this task?
4. Is there an agreed SLA or deadline?
5. Can it wait without creating a bigger problem?

A simple handover at the end of a shift should say what happened, what has been checked, what is still open, who owns the next step and when someone should follow up.

## Notes that help the next engineer

I have seen how much time gets wasted when the next person has to repeat checks because nobody wrote down what had already been tried. A useful runbook or ticket should give the next engineer enough context to continue.

For a change or troubleshooting note, I would record:
- What service or device is involved
- What prompted the work and who is affected
- What was checked before making a change
- What was changed, in the order it happened
- What result was expected and what actually happened
- How the service was checked afterward
- Whether rollback was needed or remains possible
- What still needs attention and who owns it

Do not put passwords, private keys, recovery codes or confidential production details in public documentation.

## Working with vendors

When I contact a vendor or service provider, I try to send useful information rather than just saying that something is not working. That usually means the time the issue started, the affected service, the impact, checks already completed and the result of those checks.

I also keep track of who is handling the next action and when I should follow up. A vendor saying that a circuit or service is clear is not enough on its own; the service should be checked from the user or customer side as well.

Keep circuit references, customer details, screenshots and logs in the organization's approved private channels. Do not put them in this public repository.

## Example: setting up a monitoring process

This is an example of how I would approach a monitoring rollout. It is not a claim that a specific deployment or measured improvement took place.

1. List the devices and services that matter most to the business.
2. Confirm who owns each service and who should receive alerts.
3. Start with a small group of devices.
4. Add checks for availability, resource use, interfaces and important services.
5. Review thresholds so normal activity does not create constant alerts.
6. Test alert delivery and escalation.
7. Write down what the alert means and what the first checks should be.
8. Review missed alerts and false alarms before expanding.

I would consider the pilot useful when an alert reaches the right person, the first checks are documented and the service owner understands what the alert means. The monitoring dashboard alone is not the finish line.

## After an incident

Once the service is stable, I want to understand what happened without turning the review into a search for someone to blame.

- What was affected, and for how long?
- What did we know at the time?
- Which checks or actions helped?
- Did communication or handover cause a delay?
- What do we know about the cause, and what is still an assumption?
- What should be changed, who will do it and by when?

If the cause is not confirmed, I would rather say that than write a confident but unsupported explanation. An action without an owner and a due date is easy to forget.

## A practical IT service management model

The following is a lightweight reference model for organizing IT work. It draws on common IT service management concepts, including incident management, service request management, problem management, change enablement, monitoring and event management, service configuration management, service level management and continual improvement.

This is a learning and operating reference. It does not claim that a specific employer has adopted ITIL or formally implemented these practices. The exact process, roles and approval authority must follow the organization's policies.

### Keep work types distinct

| Work type | Purpose | Example |
|---|---|---|
| Incident | Restore a service disrupted by an unplanned event | Office connectivity is unavailable |
| Service request | Fulfil a standard, approved user request | Create an account or provide approved access |
| Problem | Investigate the underlying cause of one or more incidents | Repeated switch uplink failures |
| Change | Assess and authorize a change that may affect a service | Upgrade a firewall or modify a routing policy |
| Event | Detect and assess a meaningful change of state | Interface threshold alert or backup failure |

An alert is not automatically an incident, and a recurring incident should not be closed permanently without considering whether a problem investigation is needed.

### Service request and incident intake

A useful intake record should capture:
- Requester and affected user/team, stored in the approved service system.
- Service, location or asset affected, using approved identifiers.
- Clear description, time observed and business impact.
- Urgency, priority, owner and next update time.
- Related incident, problem, change or known workaround where applicable.
- Resolution summary, user/service-owner confirmation and closure category.

For access, procurement and security-sensitive requests, record the required approval before fulfilment. Do not treat a ticket as authorization by itself.

### Prioritization using impact and urgency

Priority should reflect business impact and urgency, not simply the seniority of the requester. The matrix below is illustrative; each organization should define its own categories and response targets.

| Impact / urgency | High urgency | Medium urgency | Low urgency |
|---|---|---|---|
| High impact | Critical | High | High |
| Medium impact | High | Medium | Medium |
| Low impact | Medium | Low | Low |

Consider the number of users affected, criticality of the service, workarounds, security/data-loss exposure, business deadlines and dependencies. Reassess priority when the impact changes.

### Change enablement and safe execution

Before a change, document:
1. Business reason, scope, affected services and change owner.
2. Risk, dependencies, expected impact and stakeholder communication.
3. Required approval under the organization's authority matrix.
4. Implementation steps, validation criteria and maintenance window.
5. Backup/baseline, rollback trigger, rollback owner and recovery method.

After the change, record what was actually done, observed validation results, any deviation, service-owner confirmation and remaining actions. An emergency change should still be recorded and reviewed according to the organization's emergency process.

### Problem investigation

For recurring or high-impact incidents, keep a problem record separate from the individual incident records. Capture the symptoms, related incidents, timeline, evidence, suspected and confirmed causes, workaround, corrective action owner and target date.

Use terms carefully:
- **Suspected cause:** a reasonable explanation that still needs evidence.
- **Root cause:** a cause supported by investigation evidence.
- **Known error:** a documented problem with a known cause and/or workaround.

Do not label an explanation as a root cause just because it is plausible.

## Roles and responsibility example

One person may hold more than one role in a small team. The table is a generic RACI example, not a statement about any employer's reporting structure.

- **R:** Responsible for doing the work.
- **A:** Accountable for the outcome or approval.
- **C:** Consulted before the action or decision.
- **I:** Informed of progress or outcome.

| Activity | Service owner / business | IT coordinator | Technical engineer | Approver |
|---|---|---|---|---|
| Confirm business impact | A/R | C | C | I |
| Triage and coordinate incident | C | A/R | R | I |
| Diagnose technical fault | I | C | A/R | I |
| Approve planned change | C | R | C | A |
| Execute approved change | I | A | R | I |
| Confirm service outcome | A/R | R | C | I |
| Review recurring problem | C | A | R | I |

The accountable role and approval authority must be explicitly assigned in the real process. Never infer approval from someone being copied on an email or ticket.

## Service levels and operational measures

Service level targets should be agreed with service owners and stakeholders. The following values are examples of how a service-level table can be structured; they are not recommended universal targets or commitments.

| Priority | Example response target | Example update rhythm | Notes |
|---|---:|---|---|
| Critical | 15 minutes | Every 30 minutes | Illustrative only; define coverage and escalation |
| High | 30 minutes | Every 60 minutes | Illustrative only |
| Medium | 4 business hours | Once per business day | Illustrative only |
| Low | 1 business day | At agreed milestone | Illustrative only |

Define the service hours, clock start/stop rules, exclusions, pause conditions, escalation path and reporting owner before publishing an SLA. An internal OLA should describe the support commitments between teams that help meet an external service target.

### KPI definitions

Choose a small set of measures that support service improvement. Agree the data source, reporting period, exclusions and owner before comparing results.

| Measure | Practical definition | Interpretation caution |
|---|---|---|
| Incident volume | Count of incidents in the reporting period | Segment by service and priority |
| SLA response compliance | Incidents responded to within target ÷ eligible incidents × 100 | Define eligible records and business hours |
| Mean time to acknowledge (MTTA) | Average time from recorded start to first meaningful acknowledgement | Acknowledgement is not restoration |
| Mean time to restore (MTTR) | Average time from service impact start to service restoration | Define restoration and partial-service rules |
| Change success rate | Successful changes ÷ completed changes × 100 | Define success, emergency changes and failed changes |
| Reopen rate | Reopened resolved tickets ÷ resolved tickets × 100 | Review reasons; do not discourage valid reopening |
| Backup success rate | Successful scheduled backup jobs ÷ scheduled jobs × 100 | Job success is not proof of recoverability |
| Restore test completion | Completed restore tests ÷ planned restore tests × 100 | Record scope and actual recovery validation |

Avoid using a single KPI to judge an individual. Measures can be distorted by ticket categorization, service complexity, external dependencies and reporting habits. Pair quantitative measures with service-owner feedback and evidence from reviews.

## Service configuration and asset records

A configuration management database (CMDB) or asset register should contain only information the organization can maintain accurately. Start with the minimum useful record and expand based on operational need.

Possible fields include:
- Unique asset or configuration-item ID and item type.
- Service supported, business owner and technical owner.
- Environment, status, lifecycle stage and criticality.
- Manufacturer/model and approved software or firmware version.
- Location or logical service relationship, restricted to authorized users.
- Support/warranty dates and supplier reference.
- Dependencies, related services and last verification date.
- Record source, last updated by and review date.

Do not put passwords, private keys, recovery codes or unrestricted network diagrams in a CMDB. Link to approved secret-management or documentation systems instead. A record is useful only if ownership, update responsibility and reconciliation frequency are clear.

## Continual improvement cycle

A small improvement should have a clear problem statement and a way to check whether the change helped.

1. Identify a recurring issue, service risk or avoidable manual task.
2. Record the baseline and the evidence source.
3. Agree the desired outcome with the service owner.
4. Assign an owner, due date and dependencies.
5. Implement the improvement through the appropriate change or work process.
6. Compare the result with the baseline and record unintended effects.
7. Keep, adjust or reverse the change; update the runbook and knowledge base.

An improvement is not complete just because a task was closed. Confirm the intended outcome and make the learning available to the next person.

## What I want to keep improving

I want to become better at planning work, supporting colleagues, handling difficult incidents and communicating with people who are not technical. I will not know every answer, and I do not expect anyone else to. What matters to me is being honest about the situation, taking responsibility for my part and making sure the team learns something useful from the work.

The templates here should be adjusted to the organization's real policies, authority, team size and service commitments.

---

**A note on this documentation:** The technical work and experience behind these notes are mine. Some wording and the way I have organized the material have had AI assistance, mainly to make the writing clearer and save time. The examples, decisions and work described are not AI-generated. I check what I publish and stand behind it.
