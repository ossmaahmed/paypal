<div align="center">

# PayPal Login Page · Kubernetes Lab

**An intentionally built phishing page, deployed on Kubernetes to study how easily credentials are captured and how to contain a workload that does it.**

![Flask](https://img.shields.io/badge/Flask-2.3.3-000000?logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-images-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Deployment%20%7C%20Ingress%20%7C%20NetworkPolicy-326CE5?logo=kubernetes&logoColor=white)

</div>

## What this is

A lab exercise, not a product. The page imitates the PayPal sign-in screen in Arabic, and the backend stores whatever email and password are typed into a MySQL table. It exists to show, from the inside, how a credential-phishing page is put together, and how Kubernetes can be used to place, expose and restrict such a workload.

Run it on a local cluster only, never on the public internet, and never type a real credential into it. The database it writes to is a throwaway container.

Built during the NTI DevOps track.

## How it works

Two steps in the browser: the page asks for the email, then swaps to a password field and posts both to `/submit`. The Flask backend opens a MySQL connection, creates the `credentials` table if it is missing, inserts the pair and returns a short Arabic confirmation.

```mermaid
flowchart LR
    U["Browser<br/>index.html · Arabic, RTL"]
    IN["Ingress<br/>paypal.login · phishing.local"]
    F["frontend pod<br/>nginx :80"]
    B["backend pod<br/>Flask :5000"]
    D[("MySQL :3306<br/>PVC 700Mi")]

    U -->|"GET /"| IN
    IN --> F
    U -->|"POST /submit"| IN
    IN --> B
    B --> D
```

The page is not baked into the nginx image. An init container copies it out of the page image into a PersistentVolume, and nginx serves that volume, so the HTML can be changed by replacing the volume content instead of rebuilding nginx.

## Stack

| Layer | Choice | Version |
| --- | --- | --- |
| API | Flask | 2.3.3 |
| Database driver | `mysql-connector-python` | 8.0.33 |
| Database | MySQL | `mysql:latest` |
| Page | one HTML file, Arabic, right to left | no build step |
| Web server | nginx | `nginx:alpine` |
| Images | `osamaahmed123456/paypal-backend`, `osamaahmed123456/login-page` | `latest`, `v1` |
| Orchestration | Kubernetes Deployments, Services, Ingress, PV/PVC, NetworkPolicy | `apps/v1`, `networking.k8s.io/v1` |

## Repository layout

```
backend/            Flask app, requirements, Dockerfile (port 5000)
frontend/           index.html and the Dockerfile for the page image
k83/                Kubernetes manifests, grouped by workload
├── backendapp/     Deployment and Service for the API
├── database/       MySQL Deployment, Service, PV and PVC
├── frontendapp/    nginx Deployment with the copy init container, Service, PV and PVC
├── networkpolicy/  default deny plus per-pod allow rules
└── ingress.yaml    two hosts: the page and the submit endpoint
```

The manifests folder is named `k83`, not `k8s`, so every command below uses that path.

## Kubernetes pieces used

| Piece | Where | What it does |
| --- | --- | --- |
| Deployment, ReplicaSet | `backendapp`, `database`, `frontendapp` | one replica each |
| Service, ClusterIP | `svc-back`, `svc-database`, `svc-front` | stable names inside the cluster |
| Ingress, nginx class | `ingress.yaml` | `paypal.login` serves the page, `phishing.local` routes to the API |
| PersistentVolume and Claim, hostPath | `pv-database`, `pvc-database`, `pv-frontend`, `pvc-front` | 1Gi volume, 700Mi claim for each |
| initContainer | `deployment-front.yaml` | copies the login page into the frontend volume before nginx starts |
| nodeAffinity and tolerations | all three Deployments | pins the pods to a node labelled `project=phishing` and tolerates the matching taint |
| NetworkPolicy | `networkpolicy/` | `deny-all-traffic` first, then explicit allows: frontend to backend on 5000, backend to MySQL on 3306, DNS to `kube-system`, and ingress-nginx to both pods |

## Configuration

| Where | Variable | Value in the manifests |
| --- | --- | --- |
| backend | `DB_HOST` | `svc-database` |
| backend | `DB_USER`, `DB_PASSWORD` | `osama`, `123` |
| backend | `DB_NAME` | `paypal` |
| MySQL | `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` | `paypal`, `osama`, `123` |
| MySQL | `MYSQL_ROOT_PASSWORD` | `123` |

The Flask app falls back to `mysql-0.mysql-service`, `demo` / `demo` and `phishing_database` when a variable is missing, which is why every value is set explicitly in the Deployment.

## Running it

You need a Kubernetes cluster with an nginx ingress controller, `kubectl`, and the two images on Docker Hub.

1. Label and taint the node the lab should run on:

   ```bash
   kubectl label node <node> project=phishing
   kubectl taint node <node> project=phishing:NoSchedule
   ```

2. Apply the manifests, subfolders included:

   ```bash
   kubectl apply -R -f k83/
   ```

3. Point the two hostnames at the ingress address:

   ```bash
   kubectl get ingress myingress
   # then add: <ADDRESS> paypal.login phishing.local   to /etc/hosts
   ```

4. Open `http://paypal.login`.

5. Rebuild the images after a change:

   ```bash
   docker build -t osamaahmed123456/paypal-backend:latest backend/
   docker build -t osamaahmed123456/login-page:v1 frontend/
   docker push osamaahmed123456/paypal-backend:latest
   docker push osamaahmed123456/login-page:v1
   ```

## Notes

- `deny-all-traffic` selects every pod in the namespace. Apply it together with the allow rules, not before them, or DNS lookups fail for everything in that namespace.
- The page posts to `http://phishing.local/submit` over plain HTTP, so the browser warns about an insecure form. That is expected in the lab.
- Credentials land in MySQL as plain text, with no hashing, because the exercise is to show what a captured credential looks like on the other side.
- Nothing here is PayPal. The logo is the word "Paypal" set in an `<h1>`, and the code makes no call to any PayPal service.

## Ethics and scope

This is a teaching artifact for security awareness: it is the page a phishing attack would use, built so the mechanics are visible and can be defended against. Do not deploy it publicly, do not point it at a domain you do not own, and do not use it to collect anyone's real credentials. An isolated local cluster and test data are the intended use.

## Acknowledgment

Special thanks to Eng. Khaled and NTI (National Telecommunication Institute) for the mentorship during the DevOps track.

## Author

**Osama Ahmed** ([@ossmaahmed](https://github.com/ossmaahmed))

## License

Academic project. The source is published for reference; contact the author before reuse.
