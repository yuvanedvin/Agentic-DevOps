This Readme file gives brief introduction about the project's features and functionalities.

- The initial repository structure is organized as below:

Repo/
│
├── terraform/
│   ├── backend.tf
│   ├── provider.tf
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── modules/
│   │   ├── vpc/
│   │   └── iam/
│   └── environments/
│       └── dev/
│
├── application/
│   ├── src/
│   └── pom.xml
│
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── hpa.yaml
│
├── .github/
│   └── workflows/
│       ├── terraform.yml
│       └── application-deploy.yml
│
├── monitoring/
│   ├── cloudwatch-alarms.tf
│   └── runbooks/
│
└── README.md

## AWS infrastructure

The Terraform configuration provisions:

- A highly available VPC with public and private subnets across three availability zones
- NAT gateways, VPC DNS, and VPC flow logs
- Least-privilege IAM roles for the EKS control plane and worker nodes
- Immutable, vulnerability-scanning ECR repositories
- An encrypted EKS cluster with managed nodes, private API access, control-plane logging, and an OIDC provider

### Initial setup

1. Configure AWS credentials and the target account.
2. Create the S3 bucket referenced by `terraform/backend.tf` for remote state.
3. From the `terraform/` directory, initialize and validate:

   ```bash
   terraform init
   terraform fmt -check -recursive
   terraform validate
   terraform plan
   ```

4. Review the plan before applying. Environments can override the defaults with a tfvars file.

The baseline is intentionally private-first: EKS API public access is disabled by default. Override `cluster_endpoint_public` and
`cluster_endpoint_public_cidrs` only after defining the approved network boundaries.

## Spring Boot application

The sample service is in `application/`. It exposes `GET /api/hello` and Spring Boot Actuator liveness/readiness endpoints.

Run locally with Java 21 and Maven:

```bash
cd application
mvn spring-boot:run
curl 'http://localhost:8080/api/hello?name=AWS'
```

Build a container image from the repository root:

```bash
docker build -t agentic-devops-app:local ./application
docker run --rm -p 8080:8080 agentic-devops-app:local
```

## GitHub Actions CI/CD

Both workflows start manually from **Actions → select a workflow → Run workflow**. Select a branch and a stage before starting the run.

| Workflow | Stage | What runs |
| --- | --- | --- |
| Application CI/CD | `verify` (default) | Maven verification, container build, and smoke tests |
| Application CI/CD | `publish` | Verification and publishing the verified image to ECR. Requires `main`. |
| Application CI/CD | `deploy` | Verification, publishing, and deploying the image digest to EKS. Requires `main`. |
| Terraform CI | `all` (default) | Formatting and configuration validation |
| Terraform CI | `format` | Formatting only |
| Terraform CI | `validate` | Provider initialization with the backend disabled, then configuration validation |
| Terraform CI | `plan` | Preview dev changes on `main`. |
| Terraform CI | `apply` | Plan on `main`, then apply after `infra-dev` approval. |
| Terraform CI | `destroy` | Plan deletion of all dev resources on `main`, then execute after `infra-dev` approval. |

### Destroy dev infrastructure

In **Terraform CI → Run workflow**, select `main` and `destroy`, then enter `DESTROY dev` in the confirmation field. Leave it blank for other stages. Review the deletion list before approving. Reject the deployment to stop after planning. The approved job runs `terraform apply` on the verified saved `terraform plan -destroy` output using the apply role, which needs delete permissions.

This targets resources tracked in `dev/terraform.tfstate`. The separately managed state bucket and GitHub IAM roles remain. Destroy permanently deletes ECR images and detaches managed policies from the stack’s IAM roles. These settings also apply when Terraform replaces those resources. EKS deletion protection is disabled. AWS schedules KMS key deletion with the configured 30-day window.

**Existing deployments:** Run and review a normal `apply` once before the first destroy so Terraform records the new deletion settings in state. A destroy plan alone does not apply configuration updates. Check for unrelated changes before approving. AWS dependencies outside this state, such as load balancers using the VPC, can still block deletion.

### Terraform approval setup

Run **Terraform CI** on `main` with `plan` for a preview or `apply` for a new plan followed by approval. Both run format and validation first. The default `all` still runs checks only. The workflow uses the Terraform defaults and the dev backend in us-east-1. Confirm these match the intended deployment before approving.

1. Under Settings → Environments, configure required reviewers on **infra-dev** and restrict deployments to the `main` branch. Disable administrator bypass and enable prevention of self-review if a second reviewer is available. Configure this before enabling AWS access. An environment name alone does not enforce approval.
2. Set the repository Actions variable `AWS_TERRAFORM_PLAN_ROLE_ARN`. Give this role infrastructure read access, bucket listing, state read and lock file access (get, put, delete on `dev/terraform.tfstate.tflock`), plus PutObject under `dev/plans/*`. Limit AWS OIDC trust to `repo:yuvanedvin@87174764/Agentic-DevOps@1468949488:ref:refs/heads/main`.
3. Set `AWS_TERRAFORM_APPLY_ROLE_ARN` on **infra-dev**. Grant the required infrastructure changes, state read/write, bucket listing, lock access and GetObject under `dev/plans/*`. Limit OIDC trust to `repo:yuvanedvin@87174764/Agentic-DevOps@1468949488:environment:infra-dev`. Both roles should require audience `sts.amazonaws.com`.
4. Keep the state bucket private and encrypted. Configure lifecycle expiration for **only** `dev/plans/` including noncurrent versions, for example after one day. Saved plans can contain sensitive values. Restrict workflow log access appropriately.
5. For an apply or destroy run, open the run summary and inspect **Generate dev plan** before choosing **Review deployments** → **infra-dev** → **Approve and deploy** or rejecting. No changes skips approval. The job checks the archive checksum and applies the saved plan. Start a fresh run for expired or stale plans.

### Connect the existing AWS environment

1. In GitHub, create an environment named `dev` and allow deployments from the `main` branch only. Configure these Actions variables using names from the live infrastructure. Terraform outputs `eks_cluster_name` and `ecr_repository_urls` identify the cluster and repositories if the original Terraform state is available.

   | Scope | Variable | Value |
   | --- | --- | --- |
   | Repository | `AWS_REGION` | AWS region for ECR and EKS, such as `us-east-1` |
   | Repository | `ECR_REPOSITORY` | ECR repository name, such as `agentic-devops/application` |
   | Repository | `AWS_ECR_ROLE_ARN` | IAM role ARN for publishing images |
   | `dev` environment | `AWS_EKS_ROLE_ARN` | IAM role ARN for deployment |
   | `dev` environment | `EKS_CLUSTER_NAME` | Existing EKS cluster name |
   | `dev` environment | `KUBE_NAMESPACE` | Existing namespace for the application. Use its current namespace if already deployed. |

2. In AWS IAM, reuse or create the [GitHub Actions OIDC provider](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) at `https://token.actions.githubusercontent.com` with audience `sts.amazonaws.com`. For both roles, allow `sts:AssumeRoleWithWebIdentity` from that provider and check the audience and subject using `StringEquals`. For GitHub's standard repository subject format, use these subjects (match repository capitalization and adapt to any custom or immutable subject format configured on GitHub).

   | IAM role | OIDC subject | IAM permissions |
   | --- | --- | --- |
   | ECR publisher | `repo:yuvanedvin@87174764/Agentic-DevOps@1468949488:ref:refs/heads/main` | `ecr:GetAuthorizationToken` on `*`. On the ECR repository ARN grant `ecr:DescribeRepositories`, `ecr:DescribeImages`, `ecr:BatchCheckLayerAvailability`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload`, and `ecr:PutImage`. |
   | EKS deployer | `repo:yuvanedvin@87174764/Agentic-DevOps@1468949488:environment:dev` | `eks:DescribeCluster` on the target cluster ARN. |

3. Create the application namespace if needed. Give the deployer an EKS access entry scoped to the application namespace with `AmazonEKSEditPolicy`. The cluster must use `API` or `API_AND_CONFIG_MAP` authentication. Run these commands with administrator credentials, substituting your configured values.

   ```bash
   aws eks create-access-entry --region "$AWS_REGION" --cluster-name "$EKS_CLUSTER_NAME" \
     --principal-arn "$AWS_EKS_ROLE_ARN" --type STANDARD
   aws eks associate-access-policy --region "$AWS_REGION" --cluster-name "$EKS_CLUSTER_NAME" \
     --principal-arn "$AWS_EKS_ROLE_ARN" \
     --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSEditPolicy \
     --access-scope "type=namespace,namespaces=$KUBE_NAMESPACE"
   ```

   If the role already has an access entry, reuse it. See [EKS namespace access](https://docs.aws.amazon.com/eks/latest/userguide/access-policies.html).

4. Register a dedicated, preferably ephemeral, Linux self-hosted runner with the `eks-deploy` label. Give it AWS CLI v2, a `kubectl` version compatible with the cluster, outbound HTTPS to GitHub and AWS APIs, and TCP 443 access to the [private EKS API endpoint](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html). Use a runner isolated from untrusted jobs. For a public repository, use a runner group restricted to the trusted deployment workflow on `main` if available, or an isolated, ephemeral runner provisioned for trusted deployment jobs only.

5. In **Actions → Application CI/CD**, select **Run workflow**, choose `main` and the `deploy` stage, then start the run. Confirm the rollout completes. The service is internal (`ClusterIP`). From a machine with cluster access, verify the endpoint with:

   ```bash
   kubectl -n "$KUBE_NAMESPACE" port-forward service/agentic-devops-app 8080:80
   # In a second terminal:
   curl --fail 'http://localhost:8080/api/hello?name=AWS'
   ```

### AWS DevOps Agent in this setup

AWS DevOps Agent is an operational and release-readiness assistant, not a component that runs inside the Spring Boot application.
Connect it to the AWS environment and the team's source repository, CI/CD system, and observability tools. It can use deployment
context and telemetry (for example, CloudWatch logs, metrics, and alarms) to investigate incidents, correlate failures with releases,
and recommend mitigations or resilience improvements. Its release-management capabilities can review changes and test them in a
configured verification environment. GitHub Actions builds, publishes, and deploys the application once the AWS connection is configured. AWS DevOps Agent can use those releases as operational context.
