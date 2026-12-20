# Tech Challenge 1: DevOps Tech Challenge, Node.js Frontend And Backend On AWS ECS Fargate

A React frontend and an Express backend, containerized with Docker and deployed to AWS ECS Fargate. All infrastructure is built with Terraform. The app is delivered two ways: a Jenkins pipeline on the `main` branch and a GitHub Actions workflow on the `gitops` branch.

When the frontend can reach the backend, the page shows a GUID. The starter's `App.js` renders only the GUID (not the word "SUCCESS"), so seeing the GUID is the success signal. The backend creates the GUID once at startup, so a new GUID after a deploy means the backend container was replaced.

The frontend and backend application code comes from the challenge starter repository. What I built is everything around it: the Dockerfiles, the Terraform, both pipelines, the AWS setup, and this documentation.

## Status

The stack was deployed and verified, then torn down on October 14, 2026 (see Teardown). The URLs below were live during the project and no longer respond. The code, Terraform files and screenshots in this repository are the record of the work.

- Frontend (was live): http://devops-challenge-alb-2036244059.us-east-2.elb.amazonaws.com
- Jenkins (was live): http://3.18.36.222:8080
- `main` branch: Jenkins pipeline
- `gitops` branch: GitHub Actions workflow

## Architecture

```
Browser
  |
  v
Application Load Balancer (public subnets, port 80)
  |-- /api/*  --> backend target group  (port 8080) --> Fargate backend tasks  (private subnets)
  |-- default --> frontend target group (port 3000) --> Fargate frontend tasks (private subnets)

Push to main   --> GitHub webhook --> Jenkins (EC2) --> build --> ECR --> ECS new deployment
Push to gitops --> GitHub Actions (OIDC role) -------> build --> ECR --> ECS new deployment
```

- The containers run in private subnets with no public IP. The load balancer is the only way in.
- The NAT gateway lets the containers reach ECR and CloudWatch outbound.
- Both services run on Fargate, so there are no servers to manage for the app. The only server is the Jenkins EC2 instance.

## Tools And Environment

- AWS: ECS Fargate, ECR, Application Load Balancer, VPC, NAT gateway, IAM, CloudWatch, EC2 (Jenkins only)
- Terraform (AWS provider 6.x)
- Docker, Node 16, Express, React
- Jenkins (running in a container on EC2), GitHub Actions with OIDC
- macOS for local work, Amazon Linux 2023 on the Jenkins server

## Repository Layout

```
backend/                  Express app, Dockerfile, config.js (CORS origin)
frontend/                 React app, Dockerfile, src/config.js (backend URL)
terraform/                All infrastructure for the app and the Jenkins server
Jenkinsfile               Jenkins pipeline (main branch only)
.github/workflows/        GitHub Actions workflow (gitops branch only)
images/                   Screenshots used in this README
```

## Prerequisites

- Node 16 (the challenge was tested on it), Docker, Terraform, AWS CLI, Git
- An AWS account and an IAM user with admin access, configured with `aws configure`
- A GitHub account and a private repository

Placeholders used below: `<ACCOUNT_ID>`, `<ALB_DNS>`, `<JENKINS_IP>`, `<GITHUB_USER>`, `<REPO>`.

## Deployment Guide

### 0. Repository Setup

The starter code was cloned from the challenge repository, its `origin` was repointed to a new private repository, and the code was pushed. The reviewer was added as a collaborator.

![Collaborators page, captured while the repository was still private, with the reviewer invited (email covered)](images/01-github-private-repo-collaborator.png)

### 1. Run The App Locally

```bash
cd backend && npm ci && npm start        # http://localhost:8080
cd frontend && npm ci && npm start       # http://localhost:3000
```

The backend answers `GET` on port 8080 with a JSON id. The frontend calls it and shows the id. `frontend/src/config.js` holds the backend URL, and `backend/config.js` holds the allowed CORS origin.

![Backend answering on localhost:8080](images/02-backend-json-localhost-8080.png)

![Frontend on localhost:3000 showing the same GUID](images/03-frontend-guid-localhost-3000.png)

### 2. Containerize And Test Locally

Each app has its own Dockerfile.

- `backend/Dockerfile`: `node:16`, installs dependencies with `npm ci`, runs `npm start` on port 8080.
- `frontend/Dockerfile`: `node:16`, builds the React app with `npm run build`, serves the static files with `serve` on port 3000.

![Backend Dockerfile](images/04-backend-dockerfile.png)

![Backend image build](images/05-backend-docker-build.png)

![Frontend Dockerfile](images/06-frontend-dockerfile.png)

![Frontend image build](images/07-frontend-docker-build.png)

```bash
cd backend  && docker build -t backend-app .
cd frontend && docker build -t frontend-app .
docker run -d --name backend  -p 8080:8080 backend-app
docker run -d --name frontend -p 3000:3000 frontend-app
```

Opening `http://localhost:3000` shows the GUID created by the backend container. The browser makes the call to the backend, so `localhost:8080` works from the frontend's point of view as long as port 8080 is published.

![Frontend container showing the backend container's GUID](images/08-frontend-container-guid.png)

### 3. Create The Jenkins SSH Key Pair

Terraform expects a key pair named `1PU` to exist in `us-east-2`.

```bash
aws ec2 create-key-pair --key-name 1PU --region us-east-2 \
  --query 'KeyMaterial' --output text > ~/.ssh/1PU.pem
chmod 400 ~/.ssh/1PU.pem
```

The private key stays outside the repository. `*.pem` is in `.gitignore`.

### 4. Provision The Infrastructure With Terraform

```bash
cd terraform
terraform init
terraform validate
terraform plan
terraform apply
```

`terraform apply` creates 45 resources in about 5 to 10 minutes. The outputs include the load balancer DNS name, both ECR repository URLs, the ECS cluster name, and the Jenkins URL. The ECS tasks cannot start yet, because the ECR repositories are empty until the first pipeline run pushes images.

![Terraform apply complete](images/09-terraform-apply-complete.png)

Terraform state is stored locally in `terraform/terraform.tfstate` and is ignored by Git. Keep that file until `terraform destroy` is done.

### 5. Set Up The Jenkins Server

```bash
ssh -i ~/.ssh/1PU.pem ec2-user@<JENKINS_IP>

sudo dnf update -y
sudo dnf install docker -y
sudo systemctl start docker && sudo systemctl enable docker
getent group docker            # note the group id

sudo mkdir -p /var/jenkins_home && sudo chown 1000:1000 /var/jenkins_home
sudo docker run -d --name jenkins --restart unless-stopped \
  -p 8080:8080 \
  -v /var/jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --group-add <DOCKER_GROUP_ID> \
  jenkins/jenkins:lts

# Docker CLI and AWS CLI inside the Jenkins container
sudo docker exec -u root jenkins bash -c "apt-get update && apt-get install -y docker.io unzip curl"
sudo docker exec -u root jenkins bash -c "curl -s https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o /tmp/awscliv2.zip && unzip -q /tmp/awscliv2.zip -d /tmp && /tmp/aws/install"

# First-run unlock password
sudo docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Then open `http://<JENKINS_IP>:8080`, unlock Jenkins, install the suggested plugins, and create an admin user. Under Manage Jenkins, Plugins, install Docker, Amazon EC2, Amazon Elastic Container Service (ECS) / Fargate, and AWS Credentials.

![Jenkins dashboard on the public address](images/10-jenkins-dashboard-public-url.png)

### 6. Jenkins Credentials And The Pipeline Job

Jenkins gets its own limited IAM user instead of the admin keys:

```bash
aws iam create-user --user-name jenkins-deployer
aws iam attach-user-policy --user-name jenkins-deployer \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser
aws iam attach-user-policy --user-name jenkins-deployer \
  --policy-arn arn:aws:iam::aws:policy/AmazonECS_FullAccess
aws iam create-access-key --user-name jenkins-deployer
```

In Jenkins (Manage Jenkins, Credentials, Global):

- `aws-jenkins`: kind AWS Credentials, using the new user's access key.
- `github-pat`: kind Username with password. The password is a fine-grained GitHub token with read-only access to this one repository.

Create a Pipeline job named `devops-challenge-pipeline`:

- Definition: Pipeline script from SCM, Git, this repository, branch `*/main`, script path `Jenkinsfile`.
- Trigger: GitHub hook trigger for GITScm polling.

Add a GitHub webhook (Settings, Webhooks) with payload URL `http://<JENKINS_IP>:8080/github-webhook/`, content type `application/json`, push events only.

The `Jenkinsfile` has five stages: checkout, build both images, authenticate to ECR, tag and push both images, then force a new ECS deployment for both services. Edit its `environment` block to use your own account ID and repository URLs.

![Jenkins pipeline, all stages green](images/11-jenkins-pipeline-green.png)

### 7. Point The App At The Load Balancer

After the first build pushes images, ECS starts the tasks. Then change the two config files to the load balancer address and push to `main`. The webhook starts a new build on its own.

`frontend/src/config.js`:

```javascript
export const API_URL = 'http://<ALB_DNS>/api/'
export default API_URL
```

`backend/config.js`:

```javascript
module.exports = {
  CORS_ORIGIN: 'http://<ALB_DNS>'
}
```

The frontend address ends in `/api/` because the load balancer rule sends `/api/*` to the backend. The existing file shapes are kept because `App.js` imports `API_URL` as a plain string.

Opening the load balancer address now shows a GUID.

![Public frontend showing the GUID](images/12-frontend-public-guid.png)

![ECS services running](images/13-ecs-services-running.png)

### 8. Load Test And Scaling

```bash
brew install siege
siege -c 250 -t 8M http://<ALB_DNS>/
```

See "Fargate scaling and load testing" below for the results.

![Auto scaling policy at 50 percent CPU](images/14-aws-autoscaling-policy-50-cpu.png)

![Frontend scaled from 1 to 2 tasks under load](images/15-ecs-tasks-scaled-up.png)

Note: the summary box at the top of this screenshot had not refreshed yet and still says 1 running. The task table below it shows two running tasks, the original and one added by auto scaling.

### 9. GitOps Branch With GitHub Actions

```bash
git checkout -b gitops
git rm Jenkinsfile
mkdir -p .github/workflows         # add deploy.yml
```

GitHub Actions authenticates to AWS with OIDC, so no access keys are stored anywhere.

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1
```

Create a role `github-actions-gitops` with the same two managed policies as the Jenkins user. Its trust policy only allows `sts:AssumeRoleWithWebIdentity` from this repository's `gitops` branch:

```json
"Condition": {
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:<GITHUB_USER>@<USER_ID>/<REPO>@<REPO_ID>:ref:refs/heads/gitops"
  }
}
```

The `sub` value contains numeric account and repository IDs for this repository. If your first run says "Not authorized to perform sts:AssumeRoleWithWebIdentity", print the `sub` claim from a debug step and match it exactly (see Lessons Learned).

`.github/workflows/deploy.yml` triggers on a push to `gitops`, assumes the role, logs in to ECR, builds and pushes both images, and forces a new deployment of both ECS services.

![GitHub Actions run, started by a push](images/16-github-actions-green-run.png)

After this deploy the GUID on the public address changed, which shows the backend container was replaced by the GitOps run.

### 10. Teardown

Terraform cannot delete an ECR repository that still holds images, so empty both repositories first.

```bash
# 1. empty both ECR repositories
for repo in devops-challenge-frontend devops-challenge-backend; do
  ids=$(aws ecr list-images --repository-name $repo --region us-east-2 --query 'imageIds[*]' --output json)
  aws ecr batch-delete-image --repository-name $repo --region us-east-2 --image-ids "$ids"
done

# 2. destroy everything Terraform built
cd terraform && terraform destroy

# 3. delete what was created by hand
aws iam detach-role-policy --role-name github-actions-gitops --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser
aws iam detach-role-policy --role-name github-actions-gitops --policy-arn arn:aws:iam::aws:policy/AmazonECS_FullAccess
aws iam delete-role --role-name github-actions-gitops
aws iam delete-open-id-connect-provider --open-id-connect-provider-arn arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com

aws iam detach-user-policy --user-name jenkins-deployer --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser
aws iam detach-user-policy --user-name jenkins-deployer --policy-arn arn:aws:iam::aws:policy/AmazonECS_FullAccess
aws iam list-access-keys --user-name jenkins-deployer          # note the key id
aws iam delete-access-key --user-name jenkins-deployer --access-key-id <KEY_ID>
aws iam delete-user --user-name jenkins-deployer

aws ec2 delete-key-pair --key-name 1PU --region us-east-2
```

Delete the GitHub token used by Jenkins and its webhook as well.

Result: `terraform destroy` finished with `Destroy complete! Resources: 45 destroyed.`

After the destroy I swept ECS, load balancers, servers, NAT gateways, Elastic IPs, ECR, key pairs, log groups and IAM for leftovers. The only thing from this project that remained was one log group created by container metrics, which Terraform does not manage, and I deleted it by hand.

## Terraform: What Each File Creates

| File | Creates |
|---|---|
| `provider.tf` | AWS provider, pinned to the 6.x line |
| `variables.tf` | Region, ports, CPU and memory, task counts, CPU threshold |
| `vpc.tf` | VPC, 2 public and 2 private subnets, internet gateway, NAT gateway, route tables |
| `security.tf` | Security groups (ALB, frontend, backend, Jenkins) and the ECS IAM roles |
| `ecr.tf` | Two ECR repositories with scan on push and a lifecycle policy |
| `ecs.tf` | ECS cluster, CloudWatch log groups, task definitions, services |
| `alb.tf` | Load balancer, two target groups, listener, `/api/*` rule |
| `autoscaling.tf` | Target tracking scaling for both services |
| `jenkins.tf` | Jenkins EC2 instance and Elastic IP |
| `outputs.tf` | Load balancer DNS, repository URLs, cluster name, Jenkins URL |

## Jenkins Server Infrastructure

- Instance: EC2 `t3.small` (2 vCPU, 2 GB memory), Amazon Linux 2023, in a public subnet.
- Disk: 30 GB gp3, encrypted.
- Address: an Elastic IP, so the Jenkins URL survives restarts.
- Access: SSH key pair `1PU`.
- Security group: inbound ports 22, 80, 443 and 8080 from anywhere (this is the guide's setting, see Known limitations). All outbound allowed.
- Jenkins runs as the `jenkins/jenkins:lts` container with the Docker socket mounted, so it builds images with the host's Docker engine. The container joins the host's `docker` group by id, and the Docker CLI and AWS CLI are installed inside it. Restart policy is `unless-stopped`.
- Jenkins data lives on the host at `/var/jenkins_home`, so it survives a container restart.
- IAM: a dedicated user `jenkins-deployer` with `AmazonEC2ContainerRegistryPowerUser` and `AmazonECS_FullAccess`. Its keys are stored in Jenkins as the `aws-jenkins` credential and used only inside `withCredentials` blocks. The Jenkins server itself has no IAM role.
- Jenkins reads this private repository with a fine-grained, read-only GitHub token stored as `github-pat`.

## Fargate Scaling And Load Testing

Both ECS services use the same settings, defined by variables in Terraform:

- 0.5 vCPU (512 CPU units) and 1 GB memory per task
- Minimum 1, desired 1, maximum 4 tasks
- Target tracking on `ECSServiceAverageCPUUtilization` with a 50 percent target

I ran `siege -c 250 -t 8M` against the load balancer address over HTTP (the load balancer only listens on port 80). After a few minutes the frontend service went from 1 to 2 running tasks. Target tracking is designed to remove the extra task after the load drops, but I did not wait to watch that happen.

What this test does and does not show:

- Siege requests the home page, so it loads the frontend. The backend call happens in a real browser, which siege does not run. I only checked the frontend's task count, and I did not test backend scaling.
- I used 8 minutes instead of 2, because I expected scale-out to need CPU above the target for a few minutes plus task start-up time.

## Decisions That Differ From The Provided Guide

- The provider is pinned to `~> 6.0` (stable 6.x) instead of `6.0.0-beta2`.
- `depends_on = [aws_lb_listener_rule.backend]` added to the backend service so Terraform builds the load balancer attachment first.
- The AMI name filter is `al2023-ami-2023.*-x86_64`, which should avoid the minimal and ECS-optimized images that the looser pattern can match.
- The frontend Dockerfile uses `node:16` (the challenge says the app was last tested on Node 16) instead of `node:18`.
- Jenkins uses a limited IAM user, not admin keys, and a read-only GitHub token scoped to one repository.
- The Jenkinsfile logs in to the ECR registry once, since both repositories share a registry host.
- The config files keep their original shape (a plain string export for the frontend), and the frontend URL ends in `/api/` to match the load balancer rule.
- GitHub Actions uses `checkout@v4` and `configure-aws-credentials@v4`, and the role trust policy is limited to this repository and the `gitops` branch.
- `.gitignore` additions: Terraform state and plugin folders, `*.tfvars`, `.env`, `*.pem`.

## Known Limitations

- Jenkins and the app are served over plain HTTP, with no certificate.
- SSH to the Jenkins server is open to the whole internet, following the guide. In production I would limit it to my own IP.
- The GitHub webhook has no secret.
- Terraform state is local, not in a remote backend with locking.
- Giving the Jenkins container the Docker socket effectively gives it control of the host.
- Images are tagged `latest` only, so there is no way to roll back to a specific version.
- The starter app's npm dependencies are about five years old and report hundreds of known vulnerabilities. I did not run `npm audit fix --force`, because it can break the app. A real project would update them on a schedule.

## Key Skills Demonstrated

- Infrastructure as Code with Terraform: VPC, ECS Fargate, ALB, ECR, IAM, auto scaling
- Containerization with Docker
- CI/CD with Jenkins (pipeline from SCM, webhook trigger, credentials)
- GitOps style delivery with GitHub Actions and OIDC
- AWS ECS Fargate operations: services, task definitions, health checks, target tracking scaling
- Linux server setup (Amazon Linux 2023, systemd, Docker)
- Load testing and reading scaling behavior
- Troubleshooting and technical documentation

## Lessons Learned

- **File names are case sensitive on Linux.** My frontend file was saved as `dockerfile` on a Mac, which would have failed on the Linux build servers. I renamed it before the first commit.
- **Keep the Terraform state file.** It is local and ignored by Git, and `terraform destroy` depends on it.
- **OIDC trust has to match exactly.** The first GitHub Actions run failed with "Not authorized to perform sts:AssumeRoleWithWebIdentity". I added a debug step that printed the `sub` claim and found GitHub had sent the user and repository with numeric IDs. I updated the trust policy to match that value exactly, the re-run succeeded, and I removed the debug step.
- **Containers need a restart policy.** Installing Jenkins plugins restarted Jenkins and the container stopped, which took the server offline. I started it again and set `docker update --restart unless-stopped jenkins`.
- **Tools installed inside a container do not always survive.** The AWS CLI was missing inside the Jenkins container when the pipeline needed it, so I installed it again with `docker exec`. A custom image with the CLIs baked in would avoid this.
- **Read the real error before changing things.** Printing the actual token claim solved the OIDC problem faster than guessing at the trust policy.
