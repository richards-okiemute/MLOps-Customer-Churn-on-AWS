# From git push to Prediction: MLOps on AWS EKS

One `git push` trains a customer churn model, publishes it to Amazon S3, deploys it to Amazon EKS and serves predictions, with no stored AWS access keys.

**Full walkthrough:** [Read the article](https://www.linkedin.com/pulse/from-git-push-prediction-mlops-aws-eks-using-github-actions-okiemute-cq42e)

## Architecture

![Architecture: from git push to prediction on AWS EKS](docs/architecture.png)

## Stack

| Area | Tool |
|---|---|
| Cluster | Amazon EKS 1.37 |
| CI | GitHub Actions |
| GitOps | Argo CD |
| Model serving | KServe 0.21.0, Standard mode |
| Model | scikit-learn 1.5.2 random forest |
| Storage and data versioning | Amazon S3, DVC |
| Access | GitHub OIDC (pipeline), IRSA (pods) |
| Ingress | AWS Load Balancer Controller |

## Repository layout

```text
.github/workflows/   training and publishing pipeline
argocd/              Argo CD application
data/                DVC pointer for the dataset
iam/                 IAM policy templates for GitHub Actions
ingress/             ALB Ingress
k8s/                 ServiceAccount and InferenceService
generate_data.py     creates the synthetic data
train.py             trains the model
s3-read.json         S3 read policy for the model pod
```

`api.py` and `Dockerfile` come from the original project and are not used by the KServe deployment.

## Train locally

The commands are written for Linux. On Windows, use WSL.

```bash
python3 -m venv .mlops-churn
source .mlops-churn/bin/activate
pip install -r requirements.txt
mkdir -p data models
python generate_data.py
python train.py
```

## Deploy

1. Create the EKS cluster with `--with-oidc` and `--disable-pod-imds`.
2. Create the S3 read role for the model pod (IRSA).
3. Install cert-manager, KServe and the serving runtimes.
4. Create the GitHub OIDC role and set the repository variable `AWS_ROLE_ARN`.
5. Run the GitHub Actions workflow.
6. Install Argo CD and apply `argocd/application.yaml`.
7. Install the AWS Load Balancer Controller and apply the Ingress.

Replace the account ID, bucket name and repository details with your own. The article gives the commands for each step.

## Prediction request

Features, in order: `age`, `tenure_months`, `monthly_charges`, `total_charges`, `num_support_calls`.

```bash
curl -s -w '\n' -H "Content-Type: application/json" \
  -d '{"instances": [[56, 15, 55.16, 2465.23, 5], [69, 64, 30.14, 2933.85, 7]]}' \
  http://<ALB_ADDRESS>/v1/models/churn-predictor:predict
```

Response from the project run: `{"predictions":[1,0]}`, where `1` means churn.

## Troubleshooting

| Problem | Fix |
|---|---|
| `InferenceService` stays `Unknown` in the wrong namespace | Use the namespace named in the IAM trust policy |
| `NoSupportingRuntime` | Apply `kserve-cluster-resources.yaml` |
| `unknown field "spec.predictor.sklearn.runtime"` | Use the `model:` form |
| `AssumeRoleWithWebIdentity ... Unknown` | Remove the `s3-endpoint` and `s3-usehttps` annotations |
| `__cinit__() takes exactly 3 positional arguments` | Train with the scikit-learn version of the runtime |
| `git push` rejected | Run `git pull --rebase`, because the pipeline also commits |

## Limitations

This is a reference implementation, not a production system. The data is synthetic, the model scores are modest (accuracy 0.625, AUC-ROC 0.66), the endpoint uses HTTP with an IP restriction and much of the infrastructure is created from the command line.

**Next:** a model quality gate, Terraform, monitoring, HTTPS and authentication.

## Clean up

```bash
kubectl delete application mlops-churn-model -n argocd
kubectl delete ingress churn-alb -n churn-model
# Confirm that the load balancer is gone, then:
eksctl delete cluster --name <CLUSTER_NAME> --region us-east-1
```

## Credit

Based on [Realtime-MLOps-Project](https://github.com/iam-veeramalla/Realtime-MLOps-Project), with my own changes to security, CI/CD, serving configuration and ingress.

## Author

Richards Okiemute
