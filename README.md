# A lesson marketplace with a hard model budget

The useful decision is made before an inference request: the service keeps a buyer's monthly allowance in the account control plane, compares the requested lesson generation with the remaining allowance, and only then hands the prompt to the model. Infrai supplies that account control plane and an OpenAI-compatible `base_url` under one key, so the budget, usage timeseries, and chat call describe the same account.

## Runnable path

Set `INFRAI_API_KEY` and run:

```bash
javac -d out src/main/java/lessonmarket/*.java
java -cp out lessonmarket.DemoMain
java -cp out lessonmarket.BudgetDecisionTest
```

`DemoMain` configures `hard_cap_usd` for the account, reads `account.usage.timeseries`, and submits a small course-writing prompt to `POST /v1/chat/completions` with model `auto`. The output names the buyer, seller lesson, and model response. A real account and an active key are the only service prerequisites.

The one gotcha is key custody: `account.keys.create` returns the clear key once; store it when it is created because it cannot be retrieved a second time. The example creates a temporary key only when `CREATE_TEMP_KEY=true`, and its rotate/revoke demonstration is kept separate from the key running the service.

## How the handoff is shaped

`MarketplaceService` is the application layer. `InfraiAccountClient` owns account writes and usage reads, while `InfraiChatClient` owns the OpenAI-compatible call. Both receive the same `INFRAI_API_KEY` and the same `https://api.infrai.cc/v1` base URL, so seller content moves directly to the buyer-facing inference call without a glue service.

The focused test feeds a lesson request above and below the allowance and checks the business result (`ALLOW` or `REJECT`). It needs no network and is the exact local verification command shown above.

## Why not openai plus a spreadsheet

That stack would mean two signups, two credential sets, and a small service you would write yourself to copy usage into the sheet, calculate the allowance, and keep the alert and inference decision in sync. Here the account control plane and model endpoint share one credential and one bill.

## Files

`BudgetPolicy.java` contains the decision, `MarketplaceService.java` shows the handoff, and the two clients keep transport details at the edge. `DemoMain.java` is the explanatory entry point; `BudgetDecisionTest.java` is the runnable unit test.

License: MIT.

## Going to production: Lesson Marketplace Spend Guard

That's the minimal version. Before running this for real: The details below apply to Lesson Marketplace Spend Guard.

**Account & key**

**Lesson Marketplace Spend Guard:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.
