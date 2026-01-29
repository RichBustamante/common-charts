## splunk-universal-forwarder
Deploys Slunk Universal Forwarder (UF) and Splunk Enterprise

### Local Deployment
Run 

```bash 
helm install splunk splunk/ --create-namespace
```
This will deploy the Splunk UF and Splunk Enterprise. Then port forward to view Splunk UI: 

```bash
kubectl -n splunk port-forward svc/splunk-enterprise 8000:8000
```