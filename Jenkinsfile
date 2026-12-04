pipeline {
    agent {
        docker {
            image "node:16"
            args "-u root -v /var/run/docker.sock:/var/run/docker.sock"
        }
    }

    stages {
        stage("Checkout") {
            steps {
                checkout scm
            }
        }
        stage("Install Docker") {
            steps {
                sh "apt-get update && apt-get install -y docker.io"
            }
        }
        stage ("Dockerfile hadolint") {
            steps {
                sh "docker run --rm -i hadolint/hadolint < Dockerfile"
            }
        }
        stage("build") {
            steps {
                sh "npm install"
            }
        }
        stage("Test") {
            steps {
                sh "npm test"
            }
        }
        stage("Build Docker Image") {
           steps {
                script {
                    if (env.BRANCH_NAME == "main") {
                        sh "docker build -t kvara007/nodemain:v1.0 ."
                    }
                    else {
                        sh "docker build -t kvara007/nodedev:v1.0 ."
                    }
                }
           }
        }
        stage("Scan docker image with trivy") {
            steps {
                script {
                def image = env.BRANCH_NAME == "main" ? "kvara007/nodemain:v1.0" : "kvara007/nodedev:v1.0"
                sh "docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:latest image \
                --severity HIGH,CRITICAL ${image}"
                }
            }
        }
        stage("Push images") {
            environment {
                DOCKER_HUB = credentials('a51e741e-c20a-44e5-a1b9-eb0a3415a059')
            }
            steps {
                sh 'echo ${DOCKER_HUB_PSW} | docker login -u ${DOCKER_HUB_USR} --password-stdin'
                script {
                    if(env.BRANCH_NAME == "main") {
                        sh "docker push kvara007/nodemain:v1.0"
                    } else {
                        sh "docker push kvara007/nodedev:v1.0"
                    }
                }
            }
        }
        stage("Trigger Deployment") {
            steps {
                script {
                    if (env.BRANCH_NAME == "main") {
                        build job: "Deploy to MAIN"
                    }
                    else {
                        build job: "Deploy to DEV"
                    }
                }  
            }
        }
    }
}






































//     pipeline {
//         agent {
//             docker {
//                 image 'node:18'
//                 args '-v /var/run/docker.sock:/var/run/docker.sock -u root'
//             }
//         }
//     stages {
//         stage('Checkout') {
//             steps {
//                 checkout scm
//             }
//         }
//         stage ('Install Docker') {
//             steps {
//                 sh 'apt-get update && apt-get install -y docker.io'
//                 sh 'apt-get install wget gnupg -y'
//                 sh 'wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor |  tee /usr/share/keyrings/trivy.gpg > /dev/null'
//                 sh 'echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | tee -a /etc/apt/sources.list.d/trivy.list'
//                 sh 'apt-get update'
//                 sh 'apt-get install trivy -y'
//             }
//         }
//         stage('Build') {
//             steps {
//                 sh 'npm install'
//             }
//         }
//         stage('Test') {
//             steps {
//                 sh "npm test"
//             }
//         }
//         stage('Lint docker file') {
//             steps {
//             sh "docker run --rm -i hadolint/hadolint < Dockerfile"
//             }
//         }
//         stage("Build Docker Image") {
//             steps {
//                 script {
//                 def imageName = BRANCH_NAME == "main" ? "d3f4ault/nodemain:v1.0" : "d3f4ault/nodedev:v1.0"
//                 sh "docker build -t ${imageName} ."
//             }
//         }
//     }
//         stage('Scan Docker Image for Vulnerabilities') {
//             steps {
//                 script {
//             def imageName = BRANCH_NAME == "main" ? "d3f4ault/nodemain:v1.0" : "d3f4ault/nodedev:v1.0"
//             def vulnerabilities = sh(script: "trivy image --exit-code 0 --severity HIGH,MEDIUM,LOW --no-progress ${imageName}", returnStdout: true).trim()
//             echo "Vulnerability Report:\n${vulnerabilities}"
//             }
//         }
//     }
//         stage("Push") {
//             steps {
//                 script {
//                 def imageName = BRANCH_NAME == "main" ? "d3f4ault/nodemain:v1.0" : "d3f4ault/nodedev:v1.0"
//                 docker.withRegistry("https://registry.hub.docker.com", "c56850e3-4517-420b-b6e1-1f7d78eee9ba") {
//                 withCredentials([usernamePassword(
//                     credentialsId: 'c56850e3-4517-420b-b6e1-1f7d78eee9ba',
//                     usernameVariable: 'USER',
//                     passwordVariable: 'PASS'
//                 )]) {
//                         sh "docker login -u $USER -p $PASS"
//                         sh "docker push ${imageName}"
// }
//                 sh "docker push ${imageName}"
//             }
//         }
//     }
// }
//         stage('Trigger Deploy') {
//             steps {
//                 script {
//                     if(BRANCH_NAME == "main") {
//                         build job: "Deploy_to_main", wait: false
//                     }
//                     else {
//                         build job: "Deploy_to_dev", wait: false
//                     }
//                 }
//             }
//         }
//     }
// }
