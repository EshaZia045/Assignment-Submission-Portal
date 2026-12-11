
pipeline {
    agent {
        label 'fa23-bse-045-linux'
    }

    options {
        timestamps()
    }

    environment {
        REPORT_FILE = 'test-report.json'
        RECEIVER_URL = 'http://host.docker.internal:5001/report'
        TEST_EXIT_CODE = '0'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                sh '''
                    echo "Job Name: ${JOB_NAME}"
                    echo "Build Number: ${BUILD_NUMBER}"
                    echo "Agent Name: ${NODE_NAME}"
                    python3 --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                    pip install pytest pytest-json-report
                '''
            }
        }

        stage('Test') {
            steps {
                script {
                    env.TEST_EXIT_CODE = sh(
                        script: '. venv/bin/activate && python -m pytest -v --junitxml=junit.xml',
                        returnStatus: true
                    ).toString()
                }
            }
        }

        stage('Generate Report') {
            steps {
                sh '''
                    . venv/bin/activate
                    python3 - <<'PY'
import json
import os
import datetime
import xml.etree.ElementTree as ET

report = {
    "student_reg": "FA23-BSE-045",
    "job_name": os.environ.get("JOB_NAME", ""),
    "build_number": os.environ.get("BUILD_NUMBER", ""),
    "agent_name": os.environ.get("NODE_NAME", ""),
    "timestamp": datetime.datetime.now(datetime.timezone.utc).isoformat(),
    "total_tests": 0,
    "passed": 0,
    "failed": 0,
    "status": "PASSED"
}

if os.path.exists("junit.xml"):
    root = ET.parse("junit.xml").getroot()
    suites = [root] if root.tag == "testsuite" else root.findall("testsuite")

    for suite in suites:
        tests = int(suite.attrib.get("tests", 0))
        failures = int(suite.attrib.get("failures", 0))
        errors = int(suite.attrib.get("errors", 0))
        skipped = int(suite.attrib.get("skipped", 0))

        report["total_tests"] += tests
        report["failed"] += failures + errors
        report["passed"] += tests - failures - errors - skipped

report["status"] = (
    "FAILED"
    if report["failed"] > 0 or os.environ.get("TEST_EXIT_CODE", "0") != "0"
    else "PASSED"
)

with open(os.environ["REPORT_FILE"], "w") as f:
    json.dump(report, f, indent=2)

print(json.dumps(report, indent=2))
PY
                '''
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'test-report.json,junit.xml',
                                 allowEmptyArchive: true
            }
        }

        stage('Send Report') {
            steps {
                sh '''
                    curl -sS -X POST "${RECEIVER_URL}" \
                    -H "Content-Type: application/json" \
                    --data-binary "@${REPORT_FILE}"
                '''
            }
        }
    }

    post {
        always {
            script {
                if (env.TEST_EXIT_CODE != '0') {
                    currentBuild.result = 'FAILURE'
                }
            }
        }
    }
}
