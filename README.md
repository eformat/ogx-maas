# ogx-maas

Deploy OGX with Cloud Native Postgres (EDB) persistence.

Expose MaaS hosted models.

## 1. Enable the OGX Operator (once per cluster)

```bash
oc patch datasciencecluster default-dsc --type=merge \
  -p '{"spec":{"components":{"ogx":{"managementState":"Managed"}}}}'
```

## 2. Install CNPG operator (once per cluster, via OperatorHub or CLI)

```bash
oc apply -f - <<EOF
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: cloudnative-pg
  namespace: openshift-operators
spec:
  channel: stable-v1
  name: cloudnative-pg
  source: community-operators
  sourceNamespace: openshift-marketplace
EOF
```

### Wait for both operators to be ready

```bash
oc -n redhat-ods-applications wait pod -l app.kubernetes.io/name=ogx-k8s-operator --for=condition=Ready --timeout=120s
oc -n openshift-operators wait pod -l app.kubernetes.io/name=cloudnative-pg --for=condition=Ready --timeout=120s
```

## 3. Install the chart (auth.type defaults to kubernetes — no extra flags needed)

```bash
export OPENAI_API_KEY=sk-...

helm upgrade --install ogx-maas . -n ogx --create-namespace \
  --set maas.apiKey=${OPENAI_API_KEY}
```

After deploy, users authenticate with their existing OpenShift token:

## Use OGX

```bash
curl -s -H "Authorization: Bearer $(oc whoami -t)" \
  http://ogx-maas.ogx.svc:8321/v1/models | jq '.data[].id'
```

```bash
OGX_URL="$(oc get route ogx-maas -n ogx -o jsonpath='{.spec.host}')"

echo "=== Models ==="
curl -s "$OGX_URL/v1/models" \
  -H "Authorization: Bearer $(oc whoami -t)" | jq '{total: (.data|length), ids: [.data[].id]}'

echo ""
echo "=== Chat ==="
curl -s "$OGX_URL/v1/chat/completions" \
  -H "Authorization: Bearer $(oc whoami -t)" \
  -H "Content-Type: application/json" \
  -d '{"model":"llama-4-scout-17b-16e-w4a16/llama-4-scout-17b-16e-w4a16","messages":[{"role":"user","content":"Reply with one word: working"}],"max_tokens":5}' \
  | jq '{model:.model, reply:.choices[0].message.content}'
```
