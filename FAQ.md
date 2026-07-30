# FAQ

## Can actinia notify me when a long-running process is finished?

actinia does not send a completion signal by default, but a webhook can be used to receive a notification when processing has finished.

- [Webhook server example](https://github.com/actinia-org/actinia-core/blob/main/scripts/webhook-server)
- [Related webhook test](https://github.com/actinia-org/actinia-core/blob/main/tests/test_webhook.py)

## How can a superadmin manage central, persistent data?

Creating or editing a shared data pool through the API is generally not recommended.

By design, the persistent database is not editable through the API and is often mounted as read-only to help prevent data loss. Depending on the deployment, there are several options:

- In a basic Docker deployment, the data storage may be mounted and edited directly with GRASS GIS.
- In a Kubernetes deployment or similar environment, the data pool can be created with an init container. An example is available in the [actinia Helm chart](https://github.com/actinia-org/helm-charts/blob/main/charts/actinia/templates/statefulset.yaml#L25-L44).
- Mapsets are shared among groups. If all relevant users belong to the same group, the API can be used to edit the user database.