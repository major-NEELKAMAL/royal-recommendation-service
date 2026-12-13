pipeline {
  agent any

  triggers {
    githubPush()
  }

  environment {
    MAVEN_REPO = "/var/lib/jenkins/.m2/repository"
    DEPLOY_PATH = "/home/ubuntu/jar/jenkins/deploy"
    REMOTE_IP = credentials('test-server-ip')
    SSH_CRED_ID = "test-server-ssh-key"   
    SSH_USER = "ubuntu"
    APP_NAME = "royawl-recommendation-service"
    IMAGE_NAME = "royawl-recommendation-service:latest"
    IMAGE_TAR = "royawl-recommendation-service.tar"
    BACKUP_IMAGE = "royawl-recommendation-service:backup-stable"
  }

  stages {
    stage('Production Guard') {
      when {
        anyOf {
          branch 'master'
          expression { env.GIT_BRANCH == 'origin/master' }
          triggeredBy 'UserIdCause'
        }
      }
      stages {
        stage('Prepare') {
          steps {
            checkout scm
          }
        }

        stage('Build') {
          steps {
            dir('.') {
              sh 'mvn clean package -DskipTests -Dmaven.repo.local=$MAVEN_REPO'
            }
          }
        }

        stage('Docker Build (on server)') {
          // Jenkins (AWS) is arm64 and the server is x86_64; qemu emulation crashed before,
          // so ship the jar + Dockerfile and build the image natively on the server.
          steps {
            sh "tar -czf ${IMAGE_TAR}.gz Dockerfile target/*.jar"
            sshagent(credentials: ["${env.SSH_CRED_ID}"]) {
              sh "ssh -o StrictHostKeyChecking=no ${SSH_USER}@${REMOTE_IP} 'mkdir -p ${DEPLOY_PATH}'"
              sh "scp -o StrictHostKeyChecking=no ${IMAGE_TAR}.gz ${SSH_USER}@${REMOTE_IP}:${DEPLOY_PATH}/${IMAGE_TAR}.gz"
              sh """
              ssh -T -o StrictHostKeyChecking=no ${SSH_USER}@${REMOTE_IP} << EOF
                  set -e
                  rm -rf /home/ubuntu/build/${APP_NAME} && mkdir -p /home/ubuntu/build/${APP_NAME}
                  tar -xzf ${DEPLOY_PATH}/${IMAGE_TAR}.gz -C /home/ubuntu/build/${APP_NAME}
                  rm -f ${DEPLOY_PATH}/${IMAGE_TAR}.gz
                  # keep the running image as the rollback target before replacing :latest
                  docker tag ${IMAGE_NAME} ${BACKUP_IMAGE} 2>/dev/null || true
                  docker build -t ${IMAGE_NAME} /home/ubuntu/build/${APP_NAME}
                  docker image prune -f
EOF
              """
            }
            sh "rm -f ${IMAGE_TAR}.gz"
          }
        }

        stage('Execute Deployment') {
          steps {
            sshagent(credentials: ["${env.SSH_CRED_ID}"]) {
              sh """
              ssh -T -o StrictHostKeyChecking=no ${env.SSH_USER}@${REMOTE_IP} << 'EOF'

                  
                  # Eureka login: root-only files in /etc/royawl/eureka on the server, put there
                  # by hand once (never in Jenkins). Bind-mounted as files - if one is missing,
                  # docker would create a directory in its place, so stop here.
                  sudo test -s /etc/royawl/eureka/EUREKA_USERNAME && sudo test -s /etc/royawl/eureka/EUREKA_PASSWORD || { echo "Missing /etc/royawl/eureka/EUREKA_*"; exit 1; }

                  # 3. BRING DOWN BOTH CONTAINERS
                  echo "Stopping and removing existing instances..."
                  docker rm -f ${APP_NAME}-1 2>/dev/null || true
                  docker rm -f ${APP_NAME}-2 2>/dev/null || true
                  
                  # 4. START BOTH NEW CONTAINERS
                  echo "Starting Instance 1 on Port 9081..."
                  docker run -d \\
                      --name ${APP_NAME}-1 \\
                      --memory 2g --memory-swap 2g --restart unless-stopped \\
                      --network royawl-bridge \\
                      --add-host=host.docker.internal:host-gateway \\
                      -v /home/ubuntu/documents/royawl:/app/data/royawl \\
                      -v /home/ubuntu/config/royawl-recommendation-service-1/log4j2.xml:/config/log4j2.xml \\
                      -e LOG4J2_CONFIG=/config/log4j2.xml \\
                      -e SPRING_PROFILES_ACTIVE=prod \\
                      -e SPRING_OUTPUT_ANSI_ENABLED=NEVER \\
                      -e SERVER_PORT=9081 \\
                      -v /etc/royawl/eureka/EUREKA_USERNAME:/run/secrets/royawl/EUREKA_USERNAME:ro \\
                      -v /etc/royawl/eureka/EUREKA_PASSWORD:/run/secrets/royawl/EUREKA_PASSWORD:ro \\
                      ${IMAGE_NAME}

                  echo "Starting Instance 2 on Port 9082..."
                  docker run -d \\
                      --name ${APP_NAME}-2 \\
                      --memory 2g --memory-swap 2g --restart unless-stopped \\
                      --network royawl-bridge \\
                      --add-host=host.docker.internal:host-gateway \\
                      -v /home/ubuntu/documents/royawl:/app/data/royawl \\
                      -v /home/ubuntu/config/royawl-recommendation-service-2/log4j2.xml:/config/log4j2.xml \\
                      -e LOG4J2_CONFIG=/config/log4j2.xml \\
                      -e SPRING_PROFILES_ACTIVE=prod \\
                      -e SPRING_OUTPUT_ANSI_ENABLED=NEVER \\
                      -e SERVER_PORT=9082 \\
                      -v /etc/royawl/eureka/EUREKA_USERNAME:/run/secrets/royawl/EUREKA_USERNAME:ro \\
                      -v /etc/royawl/eureka/EUREKA_PASSWORD:/run/secrets/royawl/EUREKA_PASSWORD:ro \\
                      ${IMAGE_NAME}
                      
EOF
"""
            }
          }
        }

        stage('Health Check') {
          steps {
            script {
              // Health check goes through the public domain (Cloudflare), like real clients: no IP, --resolve or ssh.
              def HEALTH_URL = "https://api.royawl.com/api/system/healthcheck/recommendation"
              retry(20) {
                sleep 15
                def response = sh(script: "curl -s --max-time 10 ${HEALTH_URL} || echo 'failed'", returnStdout: true).trim()
                if (!response.contains('"success":true') && !response.contains('"success" : true')) {
                  error "App not healthy yet at ${HEALTH_URL}. Check logs on server."
                }
              }
            }
          }
        }
      }
    }
  }

  post {
    failure {
      script {
        echo "🚨 DEPLOYMENT FAILED! Initiating immediate production rollback via SSH Key..."
        sshagent(credentials: ["${env.SSH_CRED_ID}"]) {
          sh """
          ssh -T -o StrictHostKeyChecking=no ${env.SSH_USER}@${REMOTE_IP} << 'EOF'
              if docker images | grep -q "backup-stable"; then
                  echo "Reverting production instances to backup-stable image..."
                  # The Eureka login comes from the server's files through the
                  # SPRING_CONFIG_IMPORT env var, so an older image works too.
                  
                  docker rm -f ${APP_NAME}-1 2>/dev/null || true
                  docker rm -f ${APP_NAME}-2 2>/dev/null || true
                  
                  docker run -d --name ${APP_NAME}-1 --memory 2g --memory-swap 2g --restart unless-stopped --network royawl-bridge --add-host=host.docker.internal:host-gateway -v /home/ubuntu/documents/royawl:/app/data/royawl -v /home/ubuntu/config/royawl-recommendation-service/log4j2.xml:/config/log4j2.xml -e LOG4J2_CONFIG=/config/log4j2.xml -e SPRING_PROFILES_ACTIVE=prod -e SPRING_OUTPUT_ANSI_ENABLED=NEVER -e SERVER_PORT=9081 -v /etc/royawl/eureka/EUREKA_USERNAME:/run/secrets/royawl/EUREKA_USERNAME:ro -v /etc/royawl/eureka/EUREKA_PASSWORD:/run/secrets/royawl/EUREKA_PASSWORD:ro -e SPRING_CONFIG_IMPORT=configtree:/run/secrets/royawl/ ${BACKUP_IMAGE}
                  
                  docker run -d --name ${APP_NAME}-2 --memory 2g --memory-swap 2g --restart unless-stopped --network royawl-bridge --add-host=host.docker.internal:host-gateway -v /home/ubuntu/documents/royawl:/app/data/royawl -v /home/ubuntu/config/royawl-recommendation-service/log4j2.xml:/config/log4j2.xml -e LOG4J2_CONFIG=/config/log4j2.xml -e SPRING_PROFILES_ACTIVE=prod -e SPRING_OUTPUT_ANSI_ENABLED=NEVER -e SERVER_PORT=9082 -v /etc/royawl/eureka/EUREKA_USERNAME:/run/secrets/royawl/EUREKA_USERNAME:ro -v /etc/royawl/eureka/EUREKA_PASSWORD:/run/secrets/royawl/EUREKA_PASSWORD:ro -e SPRING_CONFIG_IMPORT=configtree:/run/secrets/royawl/ ${BACKUP_IMAGE}
                  
                  echo "Rollback complete. Production has recovered to previous stable state."
              else
                  echo "Critical Error: No backup image found on VPS to roll back to!"
              fi
EOF
"""
        }
      }
    }
    success {
      echo "Deployment to Production successful."
    }
  }
}