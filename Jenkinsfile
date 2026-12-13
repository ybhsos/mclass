pipeline {
    agent any // 어떤 서버에서든 실행 가능

    tools {
        maven 'maven 3.9.12' // Jenkins Tools에 등록한 이름
    }

    environment {
        DOCKER_IMAGE = "demo-app"
        CONTAINER_NAME = "springboot-container"
        JAR_FILE_NAME = "app.jar"
        PORT = "8081"
        
        REMOTE_USER = "ec2-user" // Spring 서버 사용자 이름
        REMOTE_HOST = "54.116.159.87" // Spring 서버 IP 주소

        REMOTE_DIR = "/home/ec2-user/deploy" // Spring 서버 배포 경로 
        SSH_CREDENTIALS_ID = "c7d319a1-b3ee-4495-b2f0-dcda89479948" // Jenkins에 등록
        SECRET_FILE_ID = "cfe490dd-c3a6-4141-96a3-c032b3963735" // Jenkins에 등록
        

    }

    stages {
        stage('Git Checkout') {
            steps {
                // Jenkins가 연결된 Git 저장소에서 최신 코드 체크아웃
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                // 테스트는 건너뛰고 Maven 빌드
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Prepare Jar') {
            steps {
                // 빌드 결과물을 app.jar라는 고정 이름으로 복사
                sh 'cp target/demo-0.0.1-SNAPSHOT.jar ${JAR_FILE_NAME}'
            }
        }

        stage('Inject Spring Config (Secret File)') {
            steps {
                withCredentials([
                    file(
                        credentialsId: env.SECRET_FILE_ID,
                        variable: 'SPRING_CONFIG_FILE'
                    )
                ]) {
                    sh """
                        echo "[INFO] Using secret file: \$SPRING_CONFIG_FILE"
                        install -m 600 \$SPRING_CONFIG_FILE ./application-prod.properties
                    """
                }
            }
        }

        stage('Copy to Remote Server') {
            steps {
                // SSH 키를 메모리에 올린 상태로 원격 명령 실행
                sshagent (credentials: [env.SSH_CREDENTIALS_ID]) {
                    // 배포 디렉토리 생성 (없으면)
                    sh "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null ${REMOTE_USER}@${REMOTE_HOST} \"mkdir -p ${REMOTE_DIR} && rm -f ${REMOTE_DIR}/application-prod.properties\""
                    // JAR, 설정 파일, Dockerfile을 원격 서버로 복사
                    sh "scp -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null ${JAR_FILE_NAME} application-prod.properties Dockerfile ${REMOTE_USER}@${REMOTE_HOST}:${REMOTE_DIR}/"
                }
            }
        }

        stage('Remote Docker Build & Deploy') {
            steps {
                sshagent (credentials: [env.SSH_CREDENTIALS_ID]) {
                    sh """
ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null ${REMOTE_USER}@${REMOTE_HOST} << ENDSSH
    cd ${REMOTE_DIR} || exit 1
    docker rm -f ${CONTAINER_NAME} || true
    docker build -t ${DOCKER_IMAGE} .
    docker run -d --name ${CONTAINER_NAME} -p ${PORT}:${PORT} ${DOCKER_IMAGE}
ENDSSH
"""
                }
            }
        }
    }
}