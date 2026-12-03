@Library('Shared') _

pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    triggers {
        githubPush()
    }

    environment {
        SONAR_HOME = tool "Sonar"
    }

    parameters {
        string(name: 'FRONTEND_DOCKER_TAG', defaultValue: '', description: 'Leave empty for automatic tag (build-<number>)')
        string(name: 'BACKEND_DOCKER_TAG', defaultValue: '', description: 'Leave empty for automatic tag (build-<number>)')
    }

    stages {

        stage("Set image tags") {
            steps {
                script {
                    env.FRONTEND_TAG = params.FRONTEND_DOCKER_TAG?.trim() ? params.FRONTEND_DOCKER_TAG.trim() : "build-${env.BUILD_NUMBER}"
                    env.BACKEND_TAG = params.BACKEND_DOCKER_TAG?.trim() ? params.BACKEND_DOCKER_TAG.trim() : "build-${env.BUILD_NUMBER}"
                    echo "Frontend tag: ${env.FRONTEND_TAG} | Backend tag: ${env.BACKEND_TAG}"
                }
            }
        }

        stage("Workspace cleanup") {
            steps {
                script {
                    cleanWs()
                }
            }
        }

        stage('Git: Code Checkout') {
            steps {
                script {
                    code_checkout("https://github.com/muhammadtaha0022/Wanderlust-Mega-Project.git", "main")
                }
            }
        }

        stage("Trivy: Filesystem scan") {
            steps {
                script {
                    trivy_scan()
                }
            }
        }

        // OWASP abhi skip hai (NVD key baad mein)
        // stage("OWASP: Dependency check") {
        //     steps {
        //         script {
        //             owasp_dependency()
        //         }
        //     }
        // }

        stage("SonarQube: Code Analysis") {
            steps {
                script {
                    sonarqube_analysis("Sonar", "wanderlust", "wanderlust")
                }
            }
        }

        stage("SonarQube: Code Quality Gates") {
            steps {
                script {
                    sonarqube_code_quality()
                }
            }
        }

        stage('Exporting environment variables') {
            parallel {
                stage("Backend env setup") {
                    steps {
                        script {
                            dir("Automations") {
                                sh "bash updatebackendnew.sh"
                            }
                        }
                    }
                }

                stage("Frontend env setup") {
                    steps {
                        script {
                            dir("Automations") {
                                sh "bash updatefrontendnew.sh"
                            }
                        }
                    }
                }
            }
        }

        stage("Docker: Build Images") {
            steps {
                script {
                    dir('backend') {
                        docker_build("wanderlust-backend-beta", "${env.BACKEND_TAG}", "tahadevelopers")
                    }

                    dir('frontend') {
                        docker_build("wanderlust-frontend-beta", "${env.FRONTEND_TAG}", "tahadevelopers")
                    }
                }
            }
        }

        stage("Docker: Push to DockerHub") {
            steps {
                script {
                    docker_push("wanderlust-backend-beta", "${env.BACKEND_TAG}", "tahadevelopers")
                    docker_push("wanderlust-frontend-beta", "${env.FRONTEND_TAG}", "tahadevelopers")
                }
            }
        }

        stage("Deploy: Trigger CD") {
            steps {
                script {
                    echo "CI successful! Triggering CD pipeline..."
                    build job: 'Wanderlust-CD',
                        wait: true,
                        parameters: [
                            string(name: 'FRONTEND_DOCKER_TAG', value: "${env.FRONTEND_TAG}"),
                            string(name: 'BACKEND_DOCKER_TAG', value: "${env.BACKEND_TAG}")
                        ]
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: '*.xml',
                allowEmptyArchive: true,
                followSymlinks: false

            emailext(
                subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
Hello Taha,

Your Wanderlust CI/CD Pipeline completed successfully.

Job: ${env.JOB_NAME}
Build: ${env.BUILD_NUMBER}
Frontend Tag: ${env.FRONTEND_TAG}
Backend Tag: ${env.BACKEND_TAG}

CI and CD deployment completed successfully.

Build URL: ${env.BUILD_URL}

Regards,
Jenkins
                """,
                to: 'itfati07@gmail.com'
            )
        }

        failure {
            emailext(
                subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
Hello Taha,

Your Wanderlust CI/CD Pipeline has FAILED.

Job: ${env.JOB_NAME}
Build: ${env.BUILD_NUMBER}
Build URL: ${env.BUILD_URL}

Please check Jenkins Console Output.

Regards,
Jenkins
                """,
                to: 'itfati07@gmail.com'
            )
        }
    }
}
