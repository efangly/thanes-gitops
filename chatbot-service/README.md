# lims-chatbot-service

NestJS + LangGraph.js chatbot (repo `lims-chatbot`). Not deployed yet: create
the Secret first, then apply `../platform/argocd/application-chatbot-service.yaml`.

Image `0.0.2` calls the Claude API. Secret `lims-chatbot-service-secrets`,
created by hand (this repo is public):

- `JWT_ACCESS_SECRET`, `MCP_SERVICE_API_KEY`: same values as `thanes-lims-secrets`
- `ANTHROPIC_API_KEY`

`04-ingress.yaml` serves `https://lims.siamatic.work/ai/chat` -> `POST /chat`.
It uses `use-regex`, which ingress-nginx applies to every path on that host, so
check the frontend and API still route correctly after the first sync.
