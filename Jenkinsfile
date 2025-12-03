pipeline {
    agent any
    stages {
        stage('Run Selenium Tests with pytest') {
            steps {
                    echo "Running Selenium Tests using pytest" 
                    bat 'python -m pip install -r requirements.txt' 
                    bat 'start /B python app.py' 
                    bat 'ping 127.0.0.1 -n 5 > nul' 
                    bat 'python -m pytest -v'
            }
        }
        stage('Build Docker Image') {
            steps {
                echo "Build Docker Image"
                bat "docker build -t seleniumdemoapp:v1 ."
            }
        }
        stage('Docker Login') {
            steps {
                 bat 'docker login -u shivani1128 -p srinija63'
                }
            }
        stage('push Docker Image to Docker Hub') {
            steps {
                echo "push Docker Image to Docker Hub"
                bat "docker tag seleniumdemoapp:v1 shivani1128/seleniumjavascript:seleniumtestimage"               
                    
                bat "docker push shivani1128/seleniumjavascript:seleniumtestimage"
                
            }
        }
        stage('Deploy to Kubernetes') { 
            steps { 
                    // apply deployment & service 
                    bat 'kubectl apply -f deployment.yaml --validate=false' 
                    bat 'kubectl apply -f service.yaml' 
            } 
        }
    }
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Please check the logs.'
        }
    }
}

