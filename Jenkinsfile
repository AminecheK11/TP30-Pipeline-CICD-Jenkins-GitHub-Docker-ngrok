pipeline {
    agent { label 'tp30-win' }
    tools { maven 'maven' }
    options { disableConcurrentBuilds(); skipDefaultCheckout() }
    triggers { githubPush() }
    stages {
        stage('Git Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/AminecheK11/TP30-Pipeline-CICD-Jenkins-GitHub-Docker-ngrok.git'
            }
        }
        stage('Build') {
            steps {
                dir('POV-JAVA') { bat 'mvn -B -ntp clean install' }
            }
            post { always { junit 'POV-JAVA/target/surefire-reports/*.xml' } }
        }
        stage('Create Docker Image') {
            steps {
                dir('POV-JAVA') { bat 'docker build -t tp30-amine/pos:%BUILD_NUMBER% .' }
            }
        }
        stage('Run') {
            steps {
                powershell '''
                    $name = "tp30-amine-pos-$env:BUILD_NUMBER"
                    $port = if ($env:BUILD_NUMBER -eq '1') {'8585'} else {'0'}
                    docker run -d --name $name -p "127.0.0.1:${port}:8282" "tp30-amine/pos:$env:BUILD_NUMBER"
                    if ($LASTEXITCODE) { throw 'Docker run failed' }
                    $address = docker port $name 8282/tcp
                    Write-Host "http://$address/"
                    foreach ($i in 1..60) {
                        try {
                            if ((Invoke-RestMethod "http://$address/user" -TimeoutSec 2) -eq 'Users') { exit 0 }
                        } catch {}
                        Start-Sleep 2
                    }
                    docker logs $name
                    throw 'HTTP check failed'
                '''
            }
        }
    }
}

