> **Fictional example.** The domain, accounts, invoice, request, and response below are invented to show the report format. They are not evidence of a real finding.

### Description

`GET /api/invoices/{id}` returned an invoice belonging to account B when I sent the request with account A's session. Account A had no access to account B's billing workspace.

### Proof of Concept (PoC)

Preconditions: two ordinary test accounts, A and B, that you control. Create an invoice in B and copy its ID. The bearer token below is for A; the invoice ID belongs to B.

```http
GET /api/invoices/inv-demo-204 HTTP/1.1
Host: billing.example.test
Authorization: Bearer [REDACTED: account A token]
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "inv-demo-204",
  "owner_account_id": "acct-demo-b",
  "amount": "42.00",
  "currency": "EUR"
}
```

Account A sent the request for B's invoice. The `200 OK` response contains B's account ID and invoice data. I expected the endpoint to deny an account A request for an account B invoice.

### Curl command

Replace the token and invoice ID with values from two test accounts you control.

```sh
curl -i 'https://billing.example.test/api/invoices/INVOICE_B_ID' \
  -H 'Authorization: Bearer TOKEN_A' \
  -H 'Accept: application/json'
```

### Impact

In this test, account A read one invoice owned by account B, including its amount and currency. I did not test whether other invoice IDs can be found or whether invoice data can be changed.

### Remediation

Check that the requested invoice belongs to the authenticated account before returning its data. Deny requests for invoices owned by another account.
