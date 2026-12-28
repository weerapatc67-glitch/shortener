// ไปป์ไลน์ CI ของแอปลิงก์สั้น (declarative pipeline)
// ทุกครั้งที่มี commit ใหม่: ดึงโค้ด → ตรวจรูปแบบโค้ด (ruff) → รัน test (pytest) → build image
// ขั้นไหนล้ม ขั้นที่เหลือจะไม่ทำ และ build ทั้งหมดถือว่า FAILURE
pipeline {
    // ขั้นที่ไม่ได้ระบุ agent เอง รันบน executor ใดก็ได้ (ในห้องเรียนคือตัว controller)
    agent any

    options {
        timeout(time: 15, unit: 'MINUTES')             // ค้างเกิน 15 นาทีให้ยกเลิก
        buildDiscarder(logRotator(numToKeepStr: '20')) // เก็บประวัติแค่ 20 build ล่าสุด
        disableConcurrentBuilds()                     // ไม่ build job เดียวกันซ้อนกัน
        skipDefaultCheckout()                         // ดึงโค้ดเองใน stage Checkout
    }

    triggers {
        pollSCM('H/5 * * * *')  // ทุก 5 นาที ตรวจว่ามี commit ใหม่ไหม ถ้ามีให้ build
    }

    environment {
        IMAGE_NAME = 'shortener'
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    def scmVars = checkout scm
                    // รหัส commit แบบสั้น 7 ตัว ใช้ติด tag ของ image
                    env.GIT_SHORT = scmVars.GIT_COMMIT.substring(0, 7)
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_SHORT}"
                }
                echo "จะ build image ${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }

        stage('Lint') {
            // รันใน container python:3.12-slim (Python รุ่นเดียวกับ Dockerfile) แล้วใช้ workspace เดิม
            agent {
                docker {
                    image 'python:3.12-slim'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    python -m venv .venv
                    .venv/bin/pip install -q --no-cache-dir --disable-pip-version-check -r requirements-dev.txt
                    .venv/bin/ruff check .
                    .venv/bin/ruff format --check .
                '''
            }
        }

        stage('Test') {
            agent {
                docker {
                    image 'python:3.12-slim'
                    reuseNode true
                }
            }
            steps {
                // ลบ reports/ ของ build ก่อน กัน junit อ่านผลเก่าถ้า pytest ล้มก่อนเขียนไฟล์ใหม่
                // coverage ต่ำกว่า 80% ถือว่าล้ม (ตั้งไว้ใน pyproject.toml)
                sh 'rm -rf reports && .venv/bin/pytest --junitxml=reports/junit.xml --cov-report=xml:reports/coverage.xml'
            }
            post {
                always {
                    // แสดงผลทดสอบเป็นหน้า Test Result แม้ test บางข้อจะล้ม
                    junit 'reports/junit.xml'
                    archiveArtifacts artifacts: 'reports/coverage.xml', allowEmptyArchive: true
                }
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }
    }

    post {
        success {
            echo "สำเร็จ: ได้ image ${IMAGE_NAME}:${IMAGE_TAG}"
        }
        failure {
            echo "ล้มเหลว: build #${BUILD_NUMBER} ไม่ผ่าน ดูว่า stage ไหนเป็นสีแดงแล้วเปิด log ของ stage นั้น"
        }
        always {
            echo "จบ build #${BUILD_NUMBER} ใช้เวลา ${currentBuild.durationString}"
        }
    }
}
