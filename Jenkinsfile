@Library("Shared") _
pipeline{
    
    agent{
        label "windows-agent"
    }
    stages{
        stage("Hello"){
            steps{
                script{
                    hello()
                }
            }
        }
        stage("Code"){
            steps{
                echo "This is cloning"
                git url: "https://github.com/Shagunteotia/django-notes-app.git", branch :"main"
                echo "code cloned successfully"
                echo "hhhhhhhhhhhhhhhhhh"
            }
        }
        stage("Build"){
            steps{
                echo "This building code"
                bat "docker build -t djangonotesapp:latest ."
            }
        }
        stage("Push"){
            steps{
                echo "Pushing to docker hub code"
                withCredentials([usernamePassword(credentialsId:"dockerhubcred",passwordVariable:"dockerhubPass",usernameVariable:"dockerhubUser")]){
                bat "docker login -u ${env.dockerhubUser} -p ${env.dockerhubPass}"
                bat "docker image tag djangonotesapp:latest ${env.dockerhubUser}/djangonotesapp:latest"
                bat "docker push ${env.dockerhubUser}/djangonotesapp:latest"
            }
        }}
        stage("Deploy"){
            steps{
                echo "This is deploying code"
                bat "docker compose up -d"
            }
        }
    }
}
