> [!WARNING]
> The API authentication will soon be revamped.

> [!WARNING]
> The API will soon be refactored, this will mostly change response statuses


This is a short guide on how to use the frii.site API. You can manage domains and account settings through the API.

## Domains

<details>
<summary><code>GET</code> Check if domain is available</summary>
<code>server.frii.site/domain-is-available</code>

### Parameters
> Domain: String
### Responses

| HTTP Code                                           | Reason | Notes |
| --------------------------------------------------- | ------ | ----- |
| 200 | Domain is available | N/A |
| 400 | Domain is not valid | The domain must follow standard Domain Naming Conventions |
| 409 | Domain already exists. | N/A |

### Examples:
<code>GET</code> <code>server.frii.site/domain-is-available?domain=<Domain:String></code>

</details>

<details>
<summary><code>POST</code> Register a new domain</summary>

### Parameters
> Domain: String

> TOKEN: String

> ip: String

> type: String [A, CNAME, NS, TXT]

### Responses
| HTTP Code                                           | Reason | Notes |
| --------------------------------------------------- | ------ | ----- |
| 200 | Succesfully registered | N/A |
| 400 | Token holder is not verified | N/A |
| 401, 404 | Token is invalid. | N/A |
| 405 | Domain limit exceeded | The maximum number of domains currently is 3. If you need more, feel free to request some at contact@frii.site |
| 409 | Domain is not valid | The domain must follow standard Domain Naming Conventions |
</details>

<details>
<summary><code>POST</code> Modify a domain</summary>

> This page is under construction

</details>

<details>
<summary><code>POST</code> Delete a domain</summary>
 
> This page is under construction

</details>