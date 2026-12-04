# HW4 — Short Answers

Answer each question in 2–3 sentences.

## 1. Rolling-update safety
Why does the Deployment use `maxUnavailable: 0`, and what would change if it were `maxUnavailable: 1`?

maxUnavailable set to zero means that none of the three replicas are allowed to be out of service during an update. So, there will always be at least three copies ready. If that were changed to 1, then there might only be two copies ready. The less copies available, the higher the chance of the app going down. 

## 2. Health probes
Why do the liveness/readiness probes target `/health` instead of `/predict`?

/health does not read from redis which ensures the report is strictly related to the app itself. Liveness checks have a 2 second wait period, so if /predict was used but redis was lagging, the report would be misleading. The app would appear to be down when it is not causing Kubernetes to stop traffic, and continued failed checks would force a restart.  

## 3. Autoscaling under load
Your HPA scales at 40% CPU up to 8 pods. If request volume doubled, what would you expect to happen — and what happens once it reaches the maximum?

HPA tries to keep average CPU use at 40% of 100m, and if requests double, there are two situations. At low traffic, copies will be added to share the load if the 40% threshold is passed, but response times should remain constant. If volume continues to double, then the maximum of 8 pods will be reached. Once this happens average CPU use will rise above 40% which can lead to slower response times. If the CPU limit of 250m is reached, then response times will be significantly slower.  
