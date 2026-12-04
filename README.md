# Updates to repo for DATA 789 HW4
I deployed the TrustBank fraud API on Minikube with Redis, health probes, autoscaling, 
rolling and blue-green updates, and also deployed the API to Azure Container Apps. 
In order to finish this assignment I utilized Claude AI to help identify syntax issues 
and certain structural components of the repo. It aided in clarifiying definitions related 
to Kubernetes like "pods" and "repicas".  

To run: `bash scripts/local_up.sh`, then `kubectl port-forward svc/trustbank-fraud 8080:80`, and in a second terminal `bash scripts/smoke_test.sh http://localhost:8080`.
Evidence is in the `screenshots/` folder, and short answers are in `ANSWERS.md`.
