# GitHub Actions Self-Hosted Runner Helm Chart

A Helm chart for deploying GitHub Actions self-hosted runners in Kubernetes. This chart creates a runner pod that connects to your GitHub repository and executes CI/CD workflows.

## Installation

### Prerequisites

1. A Kubernetes cluster
2. Helm 3.x+ installed
3. A GitHub repository with Actions enabled

### Obtaining a Registration Token

1. Go to your repository on GitHub
2. Navigate to **Settings** → **Actions** → **Runners**
3. Click **New self-hosted runner**
4. Copy the registration token from the configuration section

### Create a Kubernetes Secret
Create a secret containing your GitHub runner registration token:

```bash
kubectl create secret generic github-runner-secret \
  --from-literal=reg-token=YOUR_REGISTRATION_TOKEN \
  -n YOUR_NAMESPACE
```

### Configuration

The following table lists the key configuration options. For a complete list of all available options, see `values.yaml`.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `github.repo` | GitHub repository in format `<owner>/<repo>` | `""` |
| `github.runnerName` | Name of the GitHub runner | `"github-runner"` |
| `github.regTokenSecret.name` | Kubernetes secret name containing the registration token | `"github-runner-secret"` |
| `github.regTokenSecret.key` | Key within the secret that holds the token | `"reg-token"` |
| `extraEnv` | Additional environment variables for the runner container | `[]` |

### Example custom-values.yaml

```yaml
# GitHub Actions Runner Configuration
github:
  # Repository in format <owner>/<repo>
  repo: "OWNER/REPO"
  # Name of the runner
  runnerName: "my-github-runner"
  # Secret containing the registration token
  regTokenSecret:
    name: "github-runner-secret"
    key: "reg-token"

# Additional environment variables for the runner container
extraEnv:
  - name: CUSTOM_VAR1
    value: "custom-value1"
  - name: CUSTOM_VAR2
    value: "custom-value2"
```

The environment variables specified in `extraEnv` will be accessible within your GitHub Actions workflows:
```yaml
jobs:
  echo:
    runs-on: [self-hosted]
    steps:
      - name: Echo Custom Vars
        run: echo ${CUSTOM_VAR1} ${CUSTOM_VAR2}
```

### Installing the Chart
Install the chart with your custom values:

```bash
helm install github-runner ./chart \
  -f custom-values.yaml \
  -n YOUR_NAMESPACE
```

### Upgrade an Existing Release

```bash
helm upgrade github-runner ./chart \
  -f custom-values.yaml \
  -n YOUR_NAMESPACE
```

### Uninstall the Chart

```bash
helm uninstall github-runner -n YOUR_NAMESPACE
```