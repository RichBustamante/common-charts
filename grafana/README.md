## grafana
Deploys Alloy, Loki, and Grafana

### Local Deployment
Run 

```bash 
helm install grafana . --create-namespace
```

This will deploy Alloy as a DaemonSet, Loki, and Grafana.
Then port-forward grafana to view Grafana dashboard:

```bash 
kubectl -n logging port-forward deployment/grafana 8080:3000
```
NOTE: Doesn't have to be port 8080, it's just what I had available.

Then go to "localhost:8080" (or whatver port you used) and login. 
Username and Password are defined in `templates/grafana-secret.yaml` file. 

Grafana has been setup to already connect to Loki database. 
Go to Explore in the menu on the left and put in your label filters to pick what apps logs to view

![Label Filters](images/label_filters.png)

Hit "Run Query" in the top right and Grafana will output logs 

![Output Logs](images/output_logs.png)

And voila, local log aggregator. 

### Add to your Chart

First add the repo with helm: 
```bash
helm repo add <your_desired_name> <project_url> --username <YOUR-GITLAB-USERNAME> --password <GITLAB_PERSONAL_ACCESS_TOKEN>
```

Then update the `Chart.yaml` file within your personal repo with this dependency: 
```yaml
dependencies:
  - name: grafana
    version: 0.1.0
    repository: <project_url> 
```

Then run: 
`helm dependency build` 