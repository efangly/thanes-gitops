# thanes-lims k8s manifests

Plain Kubernetes manifests (ไม่ใช้ Kustomize/Helm) สำหรับ deploy ระบบ
**thanes-lims** บน RKE2 โดยใช้ ingress-nginx, cert-manager และ ArgoCD

Postgres และ RustFS เป็น external services นอกคลัสเตอร์ ส่วน Secret สร้างด้วย
`kubectl` (repo นี้เป็น public ห้าม commit ค่า secret)

## โครงสร้างโปรเจค

```
.
├── backend/           # thanes-lims-backend API (namespace: thanes-lims)
├── frontend/          # thanes-lims frontend (namespace: thanes-lims)
├── mcp-server/        # Go MCP server (cmd/mcp-server, internal-only, namespace: thanes-lims)
├── chatbot-service/   # NestJS + LangGraph.js AI chatbot (namespace: thanes-lims)
└── platform/          # cluster-level resources ที่ทั้งระบบใช้ร่วมกัน
    └── argocd/        # ArgoCD server (namespace: argocd)
```

### `platform/`

`cluster-issuer.yaml` (`lims-issuer`) และ `argocd/` (AppProject + Applications)

### `frontend/`

Deployment, Service, และ HTTPRoute (+ HTTPS redirect) ของหน้าเว็บ thanes-lims
เสิร์ฟบน path `/` ของ `lims.siamatic.work`

### `backend/`

Namespace, Secret (template), ConfigMap, Deployment, Service และ
Gateway HTTPRoute ของ API เสิร์ฟบน path prefix `/api/v1` ของโดเมนเดียวกัน
(ใช้ TLS cert ร่วมกับ frontend) ดูรายละเอียดการ deploy และ placeholder
ที่ต้องแก้ก่อน apply ได้ใน [`backend/README.md`](backend/README.md)

### `mcp-server/`

Deployment + Service + NetworkPolicy ของ Go MCP server (`cmd/mcp-server`
ใน repo `backend` เดียวกัน คนละ binary/entrypoint จาก API) เปิด tool
อ่านข้อมูล LIMS แบบ read-only ให้ `chatbot-service/` เรียกผ่าน MCP
Streamable HTTP — **internal-only ไม่มี HTTPRoute** ใช้ ConfigMap/Secret
ร่วมกับ `backend/` (ดู [`mcp-server/README.md`](mcp-server/README.md))
เป็นส่วนหนึ่งของแผนย้าย AI chatbot ออกจาก Go backend ไปเป็น service แยก
(`/Users/tng-mac-01/.claude/plans/ai-chatbot-groovy-spindle.md`)

### `chatbot-service/`

ConfigMap, Secret, Deployment, Service และ Gateway HTTPRoute ของ AI
chatbot microservice ใหม่ (NestJS + LangGraph.js, repo แยกต่างหาก
`lims-chatbot-service`) เสิร์ฟบน path prefix `/ai` ของโดเมนเดียวกัน
(rewrite `/ai/chat` → `/chat` ก่อนส่งเข้า pod) ดูรายละเอียดได้ใน
[`chatbot-service/README.md`](chatbot-service/README.md)

## ลำดับการ Apply

```sh
kubectl apply -f backend/00-namespace.yaml
kubectl apply -f platform/cluster-issuer.yaml
# สร้าง Secret ตาม backend/README.md
kubectl apply -f platform/argocd/appproject-lims.yaml
kubectl apply -f platform/argocd/application-backend.yaml
kubectl apply -f platform/argocd/application-frontend.yaml
kubectl apply -f platform/argocd/application-mcp-server.yaml
kubectl apply -f platform/argocd/application-chatbot-service.yaml
```

## Verify

```sh
kubectl get applications -n argocd
kubectl get pods,ingress,certificate -n thanes-lims
curl https://lims.siamatic.work/api/v1/health
```
