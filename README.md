# Cloud-Ops Copilot with Kiro CLI: fixing a broken serverless orders API

Lab 2 of the Cloudboosta **AI-Native Cloud** programme (Nov 2026). Starter template provided by Cloudboosta Academy. The fixes and write-up are my own.

## The scenario
Friday, 16:40. Customers of a small online shop can't track their orders: every request to `/orders/1001` returns *Internal Server Error*. The orders API is a Lambda function behind API Gateway, reading from DynamoDB, all defined in one CloudFormation template. The engineer who wrote it is on holiday and the team lead wants it fixed today.

## What I did
- Deployed the broken stack with CloudFormation.
- Set up **Kiro CLI** in AWS CloudShell with a custom agent that can **read** my AWS account but **never deploy or delete**. I tested the boundary by asking it to deploy. It couldn't.
- Told Kiro to check the logs and find the root cause, **without making changes**.
- Reviewed every proposed change, approved each one individually, and deployed it myself.

## Fault 1: missing permission
The Lambda function's role was missing `dynamodb:GetItem`. Fix: a policy limited to one action on one table.

```yaml
Policies:
  - PolicyName: OrdersTableRead
    PolicyDocument:
      Version: "2012-10-17"
      Statement:
        - Effect: Allow
          Action: dynamodb:GetItem
          Resource: !GetAtt OrdersTable.Arn
```

## Fault 2: Decimal error (hidden behind the first)
Once the permission was fixed, the API failed again. boto3 returns DynamoDB numbers as `Decimal` to keep exact values, but `json.dumps` can't serialise that type. Fix:

```python
from decimal import Decimal

def decimal_default(obj):
    if isinstance(obj, Decimal):
        return int(obj) if obj % 1 == 0 else float(obj)
    raise TypeError

return {"statusCode": 200, "body": json.dumps(item, default=decimal_default)}
```

## Why least privilege
`dynamodb:GetItem` on `OrdersTable` only. `dynamodb:*` on `*` would let a bug or a compromised function delete any table in the account.

## What I learned
- Always set boundaries when using AI, give context, be explicit with your instructions, and review every single output before implementing it.
- I wouldn't have found the second fault without fixing the first.
- Human review matters when working with AI. AI makes mistakes too, and I should be able to defend every decision made with it.

## Files
- `templates/01-orders-api-original.yaml`: starter template (Cloudboosta Academy)
- `templates/02-orders-api-fix1-getitem.yaml`: after fix 1
- `templates/03-orders-api-fix2-decimal.yaml`: after fix 2