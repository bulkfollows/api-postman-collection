# BulkFollows API — Postman Collection

Importable Postman collection for the [BulkFollows API](https://bulkfollows.com/api). Pre-configured requests for every endpoint — balance, services, add order (standard, custom comments, drip feed), order status, bulk status, cancel, refill, refill status.

Full API reference: https://github.com/BulkFollows/api-docs

## Quick start

1. **Import** `BulkFollows.postman_collection.json` into Postman
   - Postman → File → Import → upload the JSON file
2. **Set your API key**
   - Open the collection → Variables tab
   - Replace `YOUR_API_KEY_HERE` in the `api_key` row with your actual key
   - Click **Save**
3. **Test it** — run the **Balance** request (free, confirms your key works)

## What's included

| Folder | Request | Description |
|---|---|---|
| Account | Balance | Check your account balance |
| Services | List Services | Get the full service catalogue |
| Orders | Add Order (Default) | Standard quantity-based order |
| Orders | Add Order (Custom Comments) | Order with a list of comments |
| Orders | Add Order (Drip Feed) | Order delivered in intervals |
| Orders | Order Status | Check status of one order |
| Orders | Multiple Orders Status | Check up to 100 orders at once |
| Orders | Cancel Orders | Cancel orders (where supported) |
| Refills | Create Refill | Request a refill for one order |
| Refills | Create Multiple Refills | Refill up to 100 orders |
| Refills | Refill Status | Check status of one refill |
| Refills | Multiple Refill Status | Check up to 100 refills |

## Variables

The collection defines two variables:

| Variable | Default | What it's for |
|---|---|---|
| `base_url` | `https://bulkfollows.com/api/v2` | API endpoint (shouldn't need to change) |
| `api_key` | `YOUR_API_KEY_HERE` | **Set this to your real key** |

## Safe-use notes

- **Balance** and **List Services** are free to call — use them to confirm the collection works.
- **Add Order** creates paid orders — double-check `service`, `link`, and `quantity` before sending.
- If an Add Order request times out, **do not retry blindly**. Check the recent orders in your dashboard first — you may have created a duplicate paid order.
- Use the **bulk** forms (Multiple Orders Status, Create Multiple Refills) whenever processing more than one item. They cap at 100 IDs per call.

## Response format

All responses are JSON. On success, you get the data; on error, you get `{"error": "..."}`.

See the [full API docs](https://github.com/BulkFollows/api-docs) for the response shape of each endpoint.

## License

MIT — see [LICENSE](LICENSE).
