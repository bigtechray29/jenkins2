pipeline {
    agent any

    parameters {
        string(name: 'S3_BUCKET', defaultValue: '', description: 'S3 bucket name only, e.g. my-app-prod (no s3:// prefix)')
        string(name: 'AWS_REGION', defaultValue: 'us-east-1', description: 'AWS region for the bucket')
        string(
            name: 'AWS_CREDENTIALS_ID',
            defaultValue: 'aws-deployment-creds',
            description: 'Jenkins credential ID: kind "Username with password" — username = Access Key ID, password = Secret Access Key'
        )
        string(name: 'SOURCE_DIR', defaultValue: 'deploy', description: 'Local folder synced to the bucket root')
    }

    triggers {
        GenericTrigger(
            causeString: 'Webhook $ref',
            genericVariables: [
                [key: 'ref', value: '$.ref', defaultValue: ''],
                [key: 'hook_after', value: '$.after', defaultValue: ''],
            ],
            printContributedVariables: true,
            printPostContent: false,
            silentResponse: false,
            token: 's3-deploy-webhook',
            regexpFilterText: '$ref',
            regexpFilterExpression: '^refs/heads/(main|master)$'
        )
    }

    environment {
        AWS_DEFAULT_REGION = "${params.AWS_REGION}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                script {
                    if (!params.S3_BUCKET?.trim()) {
                        error('Set parameter S3_BUCKET before building, or edit the Jenkinsfile defaultValue for S3_BUCKET.')
                    }
                }
            }
        }

        stage('Deploy to S3') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${params.AWS_CREDENTIALS_ID}",
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    sh """
                        set -e
                        if ! command -v aws >/dev/null 2>&1; then
                            echo 'ERROR: AWS CLI is not installed on this agent.'
                            exit 1
                        fi
                        aws sts get-caller-identity
                        aws s3 sync "${params.SOURCE_DIR}" "s3://${params.S3_BUCKET}/" \\
                            --delete \\
                            --region "${params.AWS_DEFAULT_REGION}" \\
                            --only-show-errors
                        echo 'Bucket listing after sync:'
                        aws s3 ls "s3://${params.S3_BUCKET}/"
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Deployed to s3://${params.S3_BUCKET}/ (region ${params.AWS_REGION})"
        }
        failure {
            echo 'Check: Jenkins credential ID, IAM policy (s3:PutObject, s3:DeleteObject, s3:ListBucket), bucket name, and AWS CLI on the agent.'
        }
    }
}
