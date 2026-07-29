# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Engineering Development Hub (EDH)** (formerly Scale-Out Computing on AWS / SOCA) is an AWS-deployed platform for running HPC/CAE engineering workloads at scale. It provides a web portal, virtual desktops (DCV), job scheduling (OpenPBS/LSF/Slurm), LDAP/AD identity management, and cloud infrastructure as code via AWS CDK.

## Repository Layout

```
installer/              # CDK-based infrastructure deployment
  edh_installer.sh      # Main installer entry point (bash)
  default_config.yml    # Cluster deployment configuration
  resources/src/        # CDK Python constructs + installer Python scripts
    cdk_construct.py    # Monolithic CDK stack (~378 KB)
    install_soca.py     # Python installer logic
    requirements.txt    # Installer Python deps

source/soca/
  cluster_manager/      # All runtime application code
    web_interface/      # Flask web app + REST API
    orchestrator/       # Job dispatcher and node manager
    analytics/          # Job/node/desktop telemetry
    tools/edhctl/       # CLI management tool (Click)
    tools/socactl/      # Legacy wrapper → edhctl
    utils/              # Shared library (AWS clients, config, datamodels)
    logs_management/    # S3 log shipping
  cluster_node_bootstrap/  # EC2 user-data Jinja2 templates (.sh.j2 / .ps1.j2)
  cluster_hooks/           # OpenPBS scheduler hooks
```

## Commands

### Installer (run from `installer/`)

```bash
# Install Python deps for the installer
pip3 install -r resources/src/requirements.txt

# Run interactive installer
./edh_installer.sh

# Run installer in quiet mode
QUIET_MODE=true ./edh_installer.sh

# CDK deploy (called internally by installer, but can be run directly)
cd installer/resources/src
python3 cdk_construct.py
cdk deploy
```

### Web Interface (run from `source/soca/cluster_manager/web_interface/`)

```bash
# Install deps
pip3 install -r ../../requirements.txt   # core deps: boto3, requests, colored

# Run Flask dev server
python3 app.py

# WSGI entry point (used in production via Apache/gunicorn)
# wsgi.py
```

### edhctl CLI (run from `source/soca/cluster_manager/tools/edhctl/`)

```bash
python3 app.py --help
python3 app.py config ...
python3 app.py schedulers ...
python3 app.py nodes ...
python3 app.py ad ...
```

### No test suite exists in this repository.

## Architecture

### Runtime Configuration: SSM Parameter Store

All cluster runtime config is stored in AWS SSM Parameter Store under the path `/edh/<EDH_CLUSTER_ID>/`. The `SocaConfig` class (`utils/config.py`) wraps SSM reads with an optional cache layer (Valkey/Redis via `SocaCacheClient`). Nearly every component reads config through `SocaConfig(key="/some/param").get_value()`. The cluster ID comes from the `EDH_CLUSTER_ID` environment variable.

### Flask Web App (`web_interface/`)

- Entry: `app.py` — registers Flask-RESTful routes and Flask-Session
- Config: `config.py` — Flask `Config` class; session backend is Redis (if ElastiCache enabled) or SQLite via SQLAlchemy
- Auth secrets (`SOCA_FLASK_SECRET_KEY`, `SOCA_FLASK_API_ROOT_KEY`, `SOCA_FLASK_FERNET_KEY`) come from environment variables, populated from AWS Secrets Manager at boot
- Feature gating: `feature_flags.py` — `FEATURE_FLAGS` dict controls which portal features are visible/accessible per user

**API layout** (`api/v1/`): each resource has its own module:
- `scheduler/` — HPC job submission and listing
- `ldap/` — user/group/sudo LDAP management; also handles AD
- `dcv/` — Linux virtual desktop lifecycle
- `target_nodes/` — Windows virtual desktop lifecycle
- `containers/` — EKS and AWS Batch integration
- `cost_management/` — AWS Budgets and pricing
- `applications/` — Job application definitions
- `projects/` — Project/team groupings

### Job Orchestration (`orchestrator/dispatcher.py`)

The dispatcher is the core scheduling loop. It:
1. Fetches queued jobs from the scheduler via `SocaHpcJobFetcher` (wraps PBS/LSF/Slurm CLI)
2. Evaluates license availability via `SocaLicenseQuery` (FlexLM integration)
3. Builds EC2 launch configurations from job resource requests
4. Calls `SocaHpcJobController` to submit, hold, or delete jobs
5. Manages spot/on-demand instance selection and RI coverage checks

Scheduler abstraction: `utils/hpc/schedulers_managers/` contains per-scheduler implementations (pbs/, lsf/, slurm/). The `get_schedulers()` factory in `utils/datamodels/hpc/scheduler.py` selects the active backend.

### Shared Utilities (`utils/`)

| Module | Purpose |
|--------|---------|
| `config.py` | SSM-backed runtime config with cache |
| `aws/boto3_wrapper.py` | Centralized boto3 client factory |
| `aws/ec2_helper.py` | EC2 launch, spot, RI helpers |
| `aws/secretsmanager_client.py` | `SocaSecret` wrapper |
| `cache/client.py` | `SocaCacheClient` (Valkey/Redis) |
| `datamodels/hpc/` | Pydantic-style models: `SocaHpcJob`, `SocaHpcQueue`, `SocaHpcJobState` |
| `error.py` | `SocaError` — structured error responses |
| `response.py` | `SocaResponse` — uniform success/error envelope |
| `logger.py` | `SocaLogger` — timed-rotating and standard rotating handlers |
| `identity_provider_client.py` | LDAP/AD abstraction |
| `cast.py` | `SocaCastEngine` — safe type casting with success/message envelope |

### Node Bootstrap (`cluster_node_bootstrap/`)

EC2 instances run user-data rendered from Jinja2 templates (`.sh.j2` for Linux, `.ps1.j2` for Windows). There are four sequential scripts per node type:
- `01_user_data` — initial cloud-init entry, downloads and invokes remaining scripts
- `02_setup` — installs packages, mounts filesystems, joins AD/LDAP
- `03_setup_post_reboot` — post-reboot configuration
- `04_setup_user_customization` — user-supplied customization hook

Templates are rendered by `utils/jinjanizer.py` (`j2generator` tool) at job dispatch time with cluster-specific variables.

### Infrastructure (`installer/resources/src/cdk_construct.py`)

Single large CDK Python file that creates the entire cluster stack: VPC, security groups, IAM roles, EFS, FSx, ElastiCache (Valkey/Redis), OpenSearch, EC2 controller, NLB, Route53, Secrets Manager secrets, SSM parameters, AWS Backup, and CloudFormation outputs. Deployment is driven by `installer/default_config.yml`.

## Key Environment Variables (runtime)

| Variable | Used by |
|----------|---------|
| `EDH_CLUSTER_ID` | `SocaConfig` — SSM path prefix |
| `SOCA_FLASK_SECRET_KEY` | Flask session signing |
| `SOCA_FLASK_API_ROOT_KEY` | REST API root auth token |
| `SOCA_FLASK_FERNET_KEY` | Symmetric data encryption |
| `AWS_DEFAULT_REGION` | Enforced for EUSC partition compatibility |

## Naming Conventions

- Classes/modules still use the legacy `Soca*` prefix (e.g., `SocaConfig`, `SocaError`) even though the product is now branded EDH. Do not rename these — they are stable internal identifiers.
- SSM parameter paths use `/edh/<cluster_id>/` prefix (migrated from `/soca/`).
- The installer script is still named `soca_installer.sh` (legacy) alongside `edh_installer.sh` (current).
