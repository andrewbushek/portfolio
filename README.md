# Andrew Bushek · Finance & product portfolio

I build the tools I use to run finance. These walkthroughs cover receivables, cash forecasting, acquisition economics, department budgets, and commission approvals. Two personal projects use the same approach for shared spending and training.

**All figures, accounts, organizations, and people shown are fictional demo data.** This repository contains screenshots and project summaries only.

[AR aging](#ar-aging) · [Cash reporting](#cash-reporting) · [LTV / CAC](#ltv--cac) · [Team planning](#team-planning) · [Household finance](#household-finance) · [Commissions](#commissions) · [Training Lab](#training-lab) · [Behind the dashboards](#behind-the-dashboards)

Select any screenshot to see it at full size.

## AR aging

[![AR aging dashboard showing invoice-age buckets and a stacked open-receivables trend, using fictional data.](screenshots/ar-aging.png)](screenshots/ar-aging.png)

**The question:** Where is cash tied up, and which invoices need attention first?

- Review receivables across current, 1–30, 31–60, 61–90, and 90+ day buckets
- Connect invoice exposure with collection behavior and payer priority
- Inspect bank-match candidates and billing cadence alongside supporting detail

**Walkthrough:** Start with the aging mix and balance trend. Move into an overdue invoice list, compare payment behavior, and inspect the evidence behind a possible bank match before making an allocation decision.

The trend is illustrative demo history. Match candidates support human review and do not post payments or accounting entries.

## Cash reporting

[![Cash reporting dashboard showing cash inflows, outflows, net change, and account balances, using fictional data.](screenshots/cash-report.png)](screenshots/cash-report.png)

**The question:** What is available now, and how could cash change over the next 13 weeks?

- Bring balances, inflows, outflows, and transactions into one review
- Connect a 13-week forecast to collection and payment timing
- Explore assumptions, payment scenarios, and forecast review trails

**Walkthrough:** Establish the current cash position, then follow the forecast into a week that needs attention. Trace a large receipt or payment to its assumptions and compare how a timing change affects the cash path.

Forecasts are assumption-driven illustrations. These visuals make no claim about realized forecast accuracy or business results.

## LTV / CAC

[![LTV and CAC working-papers dashboard showing acquisition cost, modeled lifetime value ratio, payback, and new-customer metrics, using fictional data.](screenshots/ltv-cac.png)](screenshots/ltv-cac.png)

**The question:** Why do plausible acquisition-economics calculations give different answers?

- Compare adjusted CAC, lead-cohort, and close-cohort views
- Trace costs through allocations and per-deal economics
- Make timing, cohort maturity, margin, and retention assumptions visible

**Walkthrough:** Begin with the headline metrics, compare the three calculation bases, and follow a highlighted amount into its supporting detail. Use the methodology view to explain which population, timing, and assumptions each answer represents.

Modeled lifetime value is sensitive to retention, margin, and horizon. It is not realized customer profit, and an immature cohort window is not a zero.

## Team planning

Finance can lock a version of the annual budget and publish actuals one month at a time. Department heads can see how much they have spent, what is left for the year, and which vendors explain the variance.

[![Product department tracking a locked budget through June, with monthly spending and vendor variances.](screenshots/planning-tracking.png)](screenshots/planning-tracking.png)

In this example, Product spent **$117,100 against a $115,200 budget** through June. Cloud services ran $3,600 over. Payroll and research tools came in under, bringing the net variance to $1,900. Opening a vendor line shows the transactions behind it. Finance controls which months department heads see, and later model imports preserve the locked baseline.

### Building and reviewing the plan

[![Illustrative planning reconstruction showing a compact monthly department-budget grid with fictional payroll, software, and operating-expense allocations, plus Tilde’s assistant icon.](screenshots/planning-departments.jpg)](screenshots/planning-departments.jpg)

**The question:** How can teams review a monthly operating plan while keeping draft changes and accepted values clear?

- Inspect compact monthly budgets in working, accepted, and what-if views
- Explore simplified operating scenarios and prepaid schedules
- Review requests and discussions in a separate, browser-local queue

**Walkthrough:** Choose a team, inspect its monthly allocations, make a local annual adjustment, and compare operating scenarios. Review requests separately from the operating plan, and distinguish calculated operating results from the fixed cash snapshot.

<img src="assets/tilde-avatar.png" alt="Tilde, a purple capybara with a black bow tie." width="40" height="40">

**Assistant workflow · Model Context Protocol (MCP)**

In the planning app, department owners can review vendors and prepaid schedules, compare working and accepted numbers, and submit a budget to Finance with a summary of what changed. Scout, the MCP assistant, can inspect source cells, reply in a discussion, and propose an edit within the owner’s department permissions.

- OAuth separates read, reply, and proposal permissions; retrieved context stays within the question’s authorized budget schedule
- Proposed edits require the requester’s explicit opt-in, preserve formulas, and remain drafts pending human finance review

Tilde’s icon marks the assistant entry point in this reconstruction. The demo guide is scripted and offline; it does not connect to the original MCP service.

The budget-grid image above is an **illustrative reconstruction** of a spreadsheet-first planning workflow, using independently invented data. It is not an exact production replica or a full-model recalculation engine. Cash is a cached synthetic forecast; local review decisions do not automatically change the plan.

## Household finance

**Daños y Gastos** tracks two different questions. What was my share of this month’s spending? And after all our payments and reimbursements, who owes whom?

[![Daños y Gastos monthly view showing a fictional household member’s share, personal expenses and amounts others owe.](screenshots/household-month.png)](screenshots/household-month.png)

In May, Jamie’s $649.40 total includes $572.40 of shared spending, $32 of personal purchases and $45 of family support. A $28 ticket bought for a friend appears under “Others owe me.” [See the phone view](screenshots/household-month-mobile.png).

### How we got here

[![Running household balance starting from the last payment, with May expanded to show individual expenses.](screenshots/household-history.png)](screenshots/household-history.png)

Jamie owed Alex $385.80 before a $350 payment. The balance dropped to $35.80. Expanding May shows which purchases moved it to $492.20 and how much each person paid versus their share.

### Currency and trips

[![Monthly conversion table with completed and pending exchanges and the weighted peso rate for May.](screenshots/household-fx.png)](screenshots/household-fx.png)

The app divides the pesos actually received by the dollars actually exchanged. In this example, two completed exchanges total 480,000 ARS for $400, giving May a rate of 1,200 ARS per dollar. Open-month expenses follow that rate unless they have a manual override. Closed months retain their saved values. A completed trip brings together its expenses across months and keeps estimates out of its actual total.

### Try the browser demo

The standalone demo lets you edit Alex and Jamie’s shared ledger, try an income split, record an exchange, and explore a weekend trip. The screens above show the current private app with fictional records. [Open the interactive demo](https://andrewbushek.github.io/household-finance-demo/).

## Commissions

[![Commission approval console with a fictional month, totals by status and representative, and the Finance queue.](screenshots/commissions-overview.png)](screenshots/commissions-overview.png)

The month overview shows where each payout stands and what Finance needs to act on. In this example, two deals await approval, one is ready to lock, and one is ready to mark paid. Finance can open the queue inside Claude, review a deal, and confirm an action. Overrides require a reason. Sales runs twice monthly and customer success is reviewed for the full month.

## Training Lab

[![Three phone screens showing a 2.8-mile easy run, the Coach options and the seven-day preview.](screenshots/training-index.png)](screenshots/training-index.png)

In this sample, Coach suggests a 2.8-mile easy run after a short night of sleep. I can keep the original 4-mile threshold session, lighten it, or move it. Before I decide, I can see that the easier run brings the next seven days from 33.6 to 32.4 miles and leaves the other six days alone.

[Compare a workout swap](screenshots/training-move.png) · [See the Training Lab walkthrough](https://bushek.ai/training-lab/).

## Behind the dashboards

The screens above sit on a set of automations that run every day. These are described rather than published, because the production code belongs to the companies it was built for.

[![Six automation visuals: cash matching, commissions approval chain, multi-entity consolidation, close curve, ARR bridge, and call signals, all with fictional data.](screenshots/behind-the-dashboards.png)](https://andrewbushek.github.io/#systems)

```
QuickBooks · Stripe · HubSpot · Mercury · Gong
                    │
                    ▼
          BigQuery + dbt + Python
                    │
   ┌──────────┬─────┴─────┬──────────┬──────────┐
   ▼          ▼           ▼          ▼          ▼
 Cash      Commis-    Multi-entity  Close    Revenue &
 matching  sions      consolidation          call signals
```

- **Cash matching:** bank receipts scored against open invoices by amount, payer, and timing. Confident matches queue for approval and exceptions go to review. Nothing posts without sign-off.
- **Commissions:** payouts calculated from CRM and billing data, with separate sales and customer success approval cycles. An earlier version across five comp plans cut processing from five days to same-day.
- **Multi-entity consolidation:** four source systems roll up across three legal entities into reconciled reporting packs.
- **Close automation:** recurring entries and reconciliations prepared from the warehouse. Median journal-entry posting went from 11–15 days to 2.
- **Revenue analytics:** ARR, retention, and cohort views that tie back to source transactions.
- **Call signals:** sales-call transcripts scored for sentiment and buying signals in dbt, then written back to the CRM. The outbound reporting pipeline also labels new replies by intent during its daily refresh.

---

These are visual case studies. Interface controls in the screenshots are not interactive in this repository.
