# Body Signals of Smoking

**A Random Forest model served through a Streamlit app, deployed on AWS with Terraform.**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-5835CC?style=for-the-badge&logo=terraform&logoColor=white)

> **Status:** paused after day 10 of the AWS build (July 2025). The core was finished and live at smoking-signals.wiki until November 2025: HTTPS, load balancer, auto scaling and tests.
> **Live demo:** offline. I tore the stack down with a Terraform Cloud destroy run on 22 November 2025 to avoid AWS costs. The [screenshots below](#screenshots) show it running.

## Overview

The app predicts whether a person smokes from routine health-check biomarkers (hemoglobin, triglycerides, GTP, cholesterol, blood pressure and others). The model is trained on the public Kaggle dataset [Body Signal of Smoking](https://www.kaggle.com/datasets/kukuroo3/body-signal-of-smoking) (55,692 rows, 27 columns).

The project has two parts:

1. **Data science and app** – exploratory analysis, model training and the Streamlit interface. Built as a bootcamp project (4Geeks) with Paola Reyna.
2. **Cloud deployment** – rebuilt and extended by me in July 2025: infrastructure as code with Terraform, HTTPS behind a load balancer, auto scaling, a custom domain and an automated test suite.

| Metric (Random Forest, test set) | Value |
|---|---|
| Accuracy | 83.22 % |
| Sensitivity (smokers correctly found) | 79.76 % |
| Specificity (non-smokers correctly found) | 85.36 % |

## Screenshots

Taken on 22 November 2025, while the stack was still running. Account identifiers were cropped out.

### The app (served over HTTPS at smoking-signals.wiki)

| Home | Relevant data |
|---|---|
| ![Home page](screenshots/app-home.png) | ![Charts about smoking, gender, hemoglobin and triglycerides](screenshots/app-relevant-data.png) |

| Prediction form | Prediction result |
|---|---|
| ![Prediction form with sliders for each biomarker](screenshots/app-prediction-form.png) | ![Prediction result](screenshots/app-prediction-result.png) |

### AWS console (eu-central-1)

![EC2 resources: one running instance, one Auto Scaling group, one load balancer](screenshots/aws-ec2-resources.png)

![Auto Scaling group smoking-asg: min 1, max 2, two availability zones](screenshots/aws-autoscaling-group.png)

![Application Load Balancer smoking-alb, internet-facing and active](screenshots/aws-load-balancer.png)

![S3 bucket with the model, scaler, app code and tests](screenshots/aws-s3-bucket.png)

Free Tier usage that month: the load balancer, public IPv4 address and EC2 instance were all on track to stay under the 750-hour limit.

![Free Tier usage: load balancer, VPC public IPv4 and EC2 hours below 93 % of the monthly limit](screenshots/aws-free-tier-usage.png)

### Terraform Cloud

The workspace is connected to this repository (working directory `terraform`) and manages 38 resources.

![Terraform Cloud workspace: 38 resources, VCS-driven runs, remote execution, auto-apply on](screenshots/terraform-cloud-workspace.png)

124 runs in total: 108 successful and 13 errored. The failed ones are where most of the learning happened.

![Run list: 124 runs, 108 successful, 13 errored](screenshots/terraform-cloud-runs.png)

AWS keys and the EC2 public key are stored as sensitive workspace variables, never in the repository.

![Workspace variables: AWS credentials and EC2 public key marked as sensitive](screenshots/terraform-cloud-variables.png)

Tearing the stack down with a destroy run:

![Terraform Cloud destroy run being planned](screenshots/terraform-cloud-destroy-run.png)

## Architecture

```mermaid
flowchart LR
    U(["User"]) -->|HTTPS| R53["Route 53<br/>smoking-signals.wiki"]
    subgraph VPC["VPC 10.0.0.0/16 (eu-central-1, two availability zones)"]
        ALB["Application Load Balancer<br/>ACM certificate, HTTP to HTTPS redirect"]
        subgraph ASG["Auto Scaling Group (min 1, max 2)"]
            EC2["EC2 t2.micro<br/>Streamlit on port 8501"]
        end
        ALB --> EC2
    end
    R53 --> ALB
    EC2 -->|"IAM role, read-only"| S3[("S3<br/>model, scaler, app code")]
    TFC["Terraform Cloud<br/>remote state"] -.->|provisions| VPC
```

Everything is created with Terraform:

- **Network:** VPC from the `terraform-aws-modules/vpc/aws` module (v5.8.0) with public and private subnets in two availability zones. NAT and VPN gateways are disabled to stay inside the Free Tier.
- **Compute:** a launch template (Ubuntu 22.04, t2.micro) and an Auto Scaling Group (`smoking-asg`, 1 to 2 instances) with CPU-based scale-out and scale-in policies. Instances configure themselves at boot with a `user_data` script that syncs the app from S3.
- **Load balancing and HTTPS:** an Application Load Balancer redirects HTTP to HTTPS and forwards traffic to a target group on port 8501. The certificate is issued by AWS Certificate Manager and validated through DNS.
- **DNS:** a Route 53 public hosted zone for `smoking-signals.wiki` with an A record pointing to the load balancer.
- **Storage and access:** an S3 bucket holds the trained model, the scaler, images and app code. Instances read it through an IAM role limited to `s3:Get*` and `s3:List*`.
- **State and workflow:** remote state in a Terraform Cloud workspace (`body-signals-of-smoking`, Terraform 1.12.2) connected to this repository. Every push to `main` triggers a plan and an auto-apply.
- **Dev environment:** GitHub Codespaces with a devcontainer that installs the AWS CLI and Terraform.

## Model and notebook

The notebook (`Project_Smoking_Body_Signals.ipynb`) covers:

1. Exploratory analysis: no missing values, categorical and numerical features identified, plots by gender, hemoglobin, GTP and triglycerides.
2. Preprocessing: `gender` and `tartar` encoded to 0/1, numerical features scaled with `StandardScaler`, train/test split.
3. Model comparison with scikit-learn and PyCaret (Logistic Regression, SVM, Random Forest and others). Random Forest gave the best balance between sensitivity and specificity.
4. Evaluation with a confusion matrix and the metrics above.

The app has four pages: **Home**, **Relevant data** (charts from the analysis), **Prediction** (sliders and dropdowns for each biomarker) and **Limitations**.

## Testing

- `pytest` and `pytest-cov`. **9 tests passing, 82 % coverage.**
- **Unit tests** for `data_utils.py`, `db_utils.py` and `prediction.py`. The model, the scaler, the S3 client and the Streamlit widgets are mocked, so no AWS calls are needed.
- **Integration tests** (`src/tests/integration/`) for the S3 sync with the IAM role, the full flow (input, prediction, saved to the database) and a basic stress test with many predictions.

## Running locally

```bash
git clone https://github.com/LuisPenafiel/Body_Signals_of_Smoking---AWS-Terraform-testing.git
cd Body_Signals_of_Smoking---AWS-Terraform-testing
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r src/requirements.txt
streamlit run src/app.py
```

The app opens at `http://localhost:8501`. Run the tests from the `src` folder:

```bash
cd src
python -m pytest
```

## Deploying on AWS

Prerequisites: an AWS account, Terraform, and a Terraform Cloud workspace connected to this repository (working directory `terraform`) with these workspace variables:

| Variable | Notes |
|---|---|
| `AWS_ACCESS_KEY_ID` | sensitive |
| `AWS_SECRET_ACCESS_KEY` | sensitive |
| `AWS_REGION` | `eu-central-1` |
| `ec2_public_key` | sensitive, public half of the SSH key pair for the instances |

Then push to `main`, or run it by hand from the `terraform` folder:

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

Upload the model, scaler and app code to the bucket so new instances can sync them at boot:

```bash
aws s3 cp src/ s3://smoking-body-signals-data-dev/src/ --recursive
```

To remove everything and stop the costs, run a destroy (`terraform destroy`, or a destroy run in Terraform Cloud). The load balancer, public IPv4 addresses and instances are not free once the 12-month Free Tier ends.

## Repository layout

```
.
├── .devcontainer/          # Codespaces configuration
├── .vscode/
├── data/                   # raw and processed datasets
├── docs/                   # day-by-day AWS build log
├── models/                 # trained Random Forest and scaler
├── screenshots/            # images used in this README
├── scripts/                # helper scripts
├── src/                    # Streamlit app, tests, notebook and requirements.txt
│   ├── app.py              # navigation and page orchestration
│   ├── data_utils.py       # file paths, model and scaler loading, S3 sync
│   ├── db_utils.py         # prediction history (SQLite synced with S3)
│   ├── prediction.py       # input form and prediction logic
│   ├── pytest.ini
│   └── tests/              # unit tests and integration/
├── terraform/              # Terraform configuration
├── Dockerfile
└── .gitignore
```

## What went wrong and how I fixed it

| Problem | Fix |
|---|---|
| ACM certificate validation timed out (`context canceled`) | Raised the Terraform Cloud timeout to 90 minutes and waited for DNS propagation |
| `BucketAlreadyExists` after a half-applied run | Imported the existing resources with `terraform import` and cleaned duplicates with `terraform state rm` |
| S3 permission errors from the instance | Created an IAM role and instance profile for read access to the bucket |
| Spot instances kept restarting and auto-shutdown broke the site | Went back to on-demand t2.micro instances for stability |
| Streamlit widgets broke the unit tests | Mocked `st.slider`, `st.selectbox` and `st.success` and asserted on the calls |

The full day-by-day notes are in [docs/AWS_BUILD_LOG.md](docs/AWS_BUILD_LOG.md).

## Known limitations and next steps

**Security (learning project, not production-ready):**
- SSH is open to `0.0.0.0/0`. Next step: restrict it to my IP or use SSM Session Manager.
- The S3 bucket policy is broader than needed. Next step: keep the bucket private and use the IAM role only.
- I deployed with a broad IAM user. Next step: a dedicated deploy role with least privilege.

**Engineering:**
- Prediction history lives in a small SQLite database synced through S3. Moving it to RDS is planned but not done.
- A scikit-learn version warning in the tests is suppressed, not fixed. Next step: pin the library versions used for training.
- Tests are run by hand. Next step: run them in GitHub Actions on every push.
- A `Dockerfile` was added at the end, but the AWS deployment still runs directly on EC2 (the Terraform run after that commit changed no resources). Not started: a serverless version with Lambda and API Gateway.

**Model and data:**
- The dataset has no time or geographic context and only a limited set of variables. Smoking status is the only label.
- This is a learning project. It is **not a medical tool** and must not be used to diagnose anything.

## Contributors

- **Paola Reyna** – data science and Streamlit app (bootcamp project)
- **Luis Peñafiel** – AWS and Terraform deployment, test suite and documentation

## License

Unlicensed and open for educational use. Please credit the contributors if you reuse it. The dataset belongs to its original authors on Kaggle.
