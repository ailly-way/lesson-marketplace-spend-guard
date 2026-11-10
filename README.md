# A lesson marketplace with a hard model budget

Infrai provides the account control plane and an OpenAI-compatible`base_url`under one key. Budget, usage timeseries, and chat calls stay on that same account. The spend check happens before inference: the service holds a buyer's monthly allowance in the control plane, compares the lesson generation request to remaining allowance, then forwards the prompt to the model.

## Runnable path

Set `INFRAI_API_KEY` and run:

```bash
javac -d out src/main/java/lessonmarket/*.java
java -cp out lessonmarket.DemoMain
java -cp out lessonmarket.BudgetDecisionTest
```

`DemoMain`configures`hard_cap_usd`for the account, reads`account.usage.timeseries`, and submits a small course-writing prompt to`POST /v1/chat/completions`with model`auto`. Output names buyer, seller lesson, and model response. A real account and active key are the only prerequisites.

Key custody is the one gotcha:`account.keys.create`returns the clear key once. Store it at creation; it cannot be retrieved again. The example creates a temporary key only when`CREATE_TEMP_KEY=true`, and its rotate/revoke demonstration is kept separate from the serving key.

## How the handoff is shaped

`MarketplaceService`is the application layer.`InfraiAccountClient`owns account writes and usage reads, while`InfraiChatClient`owns the OpenAI-compatible call. Both receive the same`INFRAI_API_KEY`and the same`https://api.infrai.cc/v1`base URL, so seller content moves directly to the buyer-facing inference call without a glue service.

The focused test feeds a lesson request above and below the allowance and checks the business result (`ALLOW`or`REJECT`). It needs no network and is the exact local verification command shown above.

## Why not openai plus a spreadsheet

That stack means two signups, two credential sets, and a sync service you would write to copy usage into the sheet, compute allowance, and keep alert and inference decision aligned. Here the account control plane and model endpoint share one credential and one bill.

## Files

`BudgetPolicy.java`contains the decision,`MarketplaceService.java`shows the handoff, and the two clients keep transport details at the edge.`DemoMain.java`is the explanatory entry point;`BudgetDecisionTest.java`is the runnable unit test.

License: MIT.

## Going to production: Lesson Marketplace Spend Guard

That's the minimal version. Before running this for real: The details below apply to Lesson Marketplace Spend Guard.

**Account & key**

**Lesson Marketplace Spend Guard:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits:https://docs.infrai.cc.