## kafka
Deploys kafka and zoo keeper

### Local Deployment
Run 

```bash 
helm install kafka . --create-namespace
```

This will deploy kafka and zookeeper. There is an optional Kafka UI as well to be deployed for testing. To deploy the Kafka UI set the flag `kafkaUI.enable` to true and you will be able to view all topics and streams in the UI. 

To port forward the UI run: 

```bash
kubectl port-forward svc/kafka-ui -n <your_namespace> 8080:8080
```

### Add to your Chart

First add the repo with helm: 
```bash
helm repo add <your_desired_name> <project_url> --username <YOUR-GITLAB-USERNAME> --password <GITLAB_PERSONAL_ACCESS_TOKEN>
```

Then update the `Chart.yaml` file within your personal repo with this dependency: 
```yaml
dependencies:
  - name: kafka
    version: 0.1.0
    repository: <project_url> 
```

Then run: 
`helm dependency build` 