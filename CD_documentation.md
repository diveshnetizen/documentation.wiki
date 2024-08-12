---

## Continuous Deployment (CD) Documentation

This section covers the setup and usage of the Continuous Deployment (CD) pipeline for deploying the FastAPI application using Jenkins and Terraform. Follow these instructions to configure your environment, Jenkins, and GitHub settings.

### Prerequisites

1. **Terraform Installation**: Ensure Terraform is installed. Follow the [Terraform installation guide](https://learn.hashicorp.com/tutorials/terraform/install-cli) if necessary.
2. **Jenkins Installation**: Jenkins should be set up. Refer to the [Jenkins installation guide](https://www.jenkins.io/doc/book/installing/) if needed.
3. **AWS CLI**: Install and configure the AWS CLI for authentication.

### Installing Jenkins

1. **Update the Package List**:
   ```sh
   sudo apt update
   ```
2. **Install OpenJDK 11**:
   ```sh
   sudo apt install openjdk-11-jdk -y
   ```
   *If you encounter issues, run the following command to fix broken dependencies and then retry the installation*:
   ```sh
   sudo apt --fix-broken install
   ```
3. **Add Jenkins Repository Key**:
   ```sh
   wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
   ```
4. **Add Jenkins Repository**:
   ```sh
   sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
   ```
5. **Update the Package List Again**:
   ```sh
   sudo apt update
   ```
6. **Install Jenkins**:
   ```sh
   sudo apt install jenkins -y
   ```
7. **Start Jenkins Service**:
   ```sh
   sudo systemctl start jenkins
   ```
8. **Enable Jenkins to Start on Boot**:
   ```sh
   sudo systemctl enable jenkins
   ```
9. **Access Jenkins**: Open your web browser and go to `http://localhost:8080`.
10. **Retrieve Jenkins Initial Admin Password**:
    ```sh
    sudo cat /var/lib/jenkins/secrets/initialAdminPassword
    ```

### Terraform Installation

1. **Download Terraform**:
   ```sh
   wget https://releases.hashicorp.com/terraform/1.0.0/terraform_1.0.0_linux_amd64.zip
   ```
2. **Unzip the Downloaded File**:
   ```sh
   unzip terraform_1.0.0_linux_amd64.zip
   ```
3. **Move Terraform Binary to `/usr/local/bin`**:
   ```sh
   sudo mv terraform /usr/local/bin/
   ```
4. **Verify Terraform Installation**:
   ```sh
   terraform -version
   ```

### Terraform Configuration

Terraform is used to manage the infrastructure. The following modules are used in the Terraform configuration:

- **VPC**: Defines the Virtual Private Cloud, subnets, and internet gateway.
- **IAM**: Creates IAM roles and policies for ECS tasks and instances.
- **Security Groups**: Configures security groups for the ECS instances.
- **ECS**: Sets up the ECS cluster, task definition, and service.
- **ECR**: Defines the Elastic Container Registry.
- **EC2**: Configures the EC2 instances used by ECS.

**Terraform Directory Structure:**

- `main.tf`: Main Terraform configuration that includes all modules.
- `vpc/main.tf`: VPC and associated resources.
- `iam/main.tf`: IAM roles and policies.
- `security_groups/main.tf`: Security groups configuration.
- `ecs/main.tf`: ECS cluster, services, and task definitions.
- `ecr/main.tf`: ECR repository configuration.
- `ec2/main.tf`: EC2 instances and Auto Scaling group.

**Variables:**

Ensure the following variables are set in `terraform.tfvars` or through environment variables:
- `key_name`
- `ecr_image_tag`
- `ecr_registry`
- `aws_account_id`
- `aws_region`
- `ecr_credentials_id`
- `ecs_cluster_name`
- `ecs_service_name`
- `image_tag`
- `ecr_repository_url`
- `instance_type`
- `iam_instance_profile`
- `key_name`

### Jenkins Pipeline

The Jenkins pipeline automates the build and deployment process. It consists of the following stages:

1. **Build Docker Image**: Builds the Docker image for the FastAPI application using the Dockerfile.
2. **Push Docker Image**: Pushes the Docker image to AWS ECR.
3. **Initialize and Apply Terraform**: Initializes Terraform, validates, and plans changes.
4. **Apply Terraform Changes**: Applies the Terraform configuration to provision or update infrastructure.
5. **Deploy to ECS**: Updates the ECS service to use the new Docker image.

**Jenkinsfile:**

```groovy
pipeline {
    agent any
    environment {
        TF_VAR_key_name            = credentials('key_name')
        TF_VAR_ecr_image_tag       = credentials('ecr_image_tag')
        TF_VAR_ecr_registry        = credentials('ecr_registry')
        TF_VAR_aws_account_id      = credentials('aws_account_id')
        TF_VAR_aws_region          = credentials('aws_region')
        TF_VAR_ecr_credentials_id  = credentials('ecr_credentials_id')
        TF_VAR_ecs_cluster_name    = credentials('ecs_cluster_name')
        TF_VAR_ecs_service_name    = credentials('ecs_service_name')
        TF_VAR_image_tag           = credentials('image_tag')
        TF_VAR_ecr_repository_url  = credentials('ecr_repository_url')

        AWS_CREDENTIALS_ID = "aws-credentials-id"
        ECR_URL = "${TF_VAR_aws_account_id}.dkr.ecr.${TF_VAR_aws_region}.amazonaws.com"
        IMAGE_NAME = "iera-repo"
        TERRAFORM_DIR = "terraform"
    }
    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    def imageName = "${env.IMAGE_NAME}:${env.TF_VAR_image_tag}"
                    docker.build(imageName, '-f Dockerfile .')
                }
            }
        }
        stage('Push Docker Image') {
            steps {
                script {
                    def imageName = "${env.IMAGE_NAME}:${env.TF_VAR_image_tag}"
                    def ecrImageUrl = "${env.ECR_URL}/${env.IMAGE_NAME}:${env.TF_VAR_image_tag}"

                    withCredentials([aws(credentialsId: 'aws-credentials-id', region: "${TF_VAR_aws_region}")]) {
                        sh "aws ecr get-login-password --region ${TF_VAR_aws_region} | docker login --username AWS --password-stdin ${env.ECR_URL}"
                        echo "Docker tag started"
                        sh "docker tag ${imageName} ${ecrImageUrl}"
                        echo "Image push started!"
                        sh "docker push ${ecrImageUrl}"
                    }
                }
            }
        }
        stage('Initialize and Apply Terraform') {
            steps {
                script {
                    withCredentials([aws(credentialsId: "${AWS_CREDENTIALS_ID}", region: "${TF_VAR_aws_region}")]) {
                        dir("${env.TERRAFORM_DIR}") {
                            sh "terraform init -no-color"
                            sh "terraform refresh -no-color"
                            sh "terraform validate -no-color"
                            sh "terraform plan -no-color"
                            echo "Terraform plan test successful."
                        }
                    }
                }
            }
        }
        stage('Apply Terraform Changes') {
            steps {
                script {
                    withCredentials([aws(credentialsId: "${AWS_CREDENTIALS_ID}", region: "${TF_VAR_aws_region}")]) {
                        dir("${env.TERRAFORM_DIR}") {
                            echo "Terraform apply started!"
                            sh "terraform apply -no-color -auto-approve -var 'image_tag=${TF_VAR_image_tag}'"
                            echo "Terraform apply successful!"
                        }
                    }
                }
            }
        }
        stage('Deploy to ECS') {
            steps {
                script {
                    echo "AWS Region: ${TF_VAR_aws_region}"
                    withCredentials([aws(credentialsId: "${AWS_CREDENTIALS_ID}", region: "${TF_VAR_aws_region}")]) {
                        sh "aws ecs update-service --cluster ${env.TF_VAR_ecs_cluster_name} --service ${env.TF_VAR_ecs_service_name} --force-new-deployment --region ${TF_VAR_aws_region}"
                    }
                }
            }
        }
    }
    post {
        always {
            echo "Pipeline completed."
        }
        failure {
            echo "Pipeline failed."

            script {
                def userInput = input(
                    id: 'userInput', message: 'Do you want to destroy the infrastructure?',
                    parameters: [
                        [$class: 'ChoiceParameterDefinition', choices: ['Yes', 'No'], description: 'Choose whether to destroy infrastructure on failure.', name: 'Destroy']
                    ]
                )

                if (userInput == 'Yes') {
                    withCredentials([aws(credentialsId: "${AWS_CREDENTIALS_ID}", region: "${TF_VAR_aws_region}")]) {
                        dir("${env.TERRAFORM_DIR}") {
                            sh 'terraform destroy -no-color -auto-approve'
                            echo "Infrastructure destroyed successfully!"
                        }
                    }
                } else {
                    echo "Infrastructure will not be destroyed."
                }
            }
        }
    }
}
```

### Setting Up Jenkins Environment Variables

1. **Navigate to Jenkins Credentials**: Go to **Jenkins Dashboard** > **Manage Jenkins** > **Manage Credentials**.
2. **Add AWS Credentials**:
   - Click on **(global)** under the domain.
   - Click **Add Credentials**.
   - Choose

 **AWS Credentials**.
   - Enter the AWS Access Key ID and Secret Access Key.
   - Provide a unique **ID** (e.g., `aws-credentials-id`).
3. **Add Other Variables**:
   - Click **Add Credentials**.
   - Choose **Secret text**.
   - Enter the secret value and provide a unique **ID** for each required variable (e.g., `key_name`, `ecr_image_tag`, etc.).

### GitHub Main Settings

1. **Create GitHub App**:
   - Go to **GitHub Settings** > **Developer settings** > **GitHub Apps**.
   - Click **New GitHub App**.
   - Fill in the necessary details (e.g., App name, homepage URL, etc.).
   - Set **Webhook URL** to the URL of your Jenkins instance (e.g., `http://your-jenkins-url/github-webhook/`).
   - Generate a **Private Key** and download it.

2. **Configure Webhooks**:
   - Go to **GitHub Repository Settings** > **Webhooks**.
   - Click **Add webhook**.
   - Set **Payload URL** to your Jenkins webhook URL (e.g., `http://your-jenkins-url/github-webhook/`).
   - Choose **Content type** as `application/json`.
   - Set **Which events would you like to trigger this webhook?** to **Just the push event**.
   - Click **Add webhook**.

---