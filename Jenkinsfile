@Library('Shared') _
pipeline {
 agent {
     label 'agent1'
 }
 stages {
    stage('Code')
    {
      steps{
       script{
       clone("https://github.com/siddharthghugarkar/django-notes-app.git","main")
       }
      }
    }
    stage('Buid')
    {
        steps {
         echo "Docker Image Building Started"
        sh "docker build -t notes-app:latest ."
         echo "Docker Image Build Successfully"
        }
    }
    stage("Push To DockerHub"){
        steps{
                withCredentials([usernamePassword(
                    credentialsId:"dockerHubCred",
                    usernameVariable:"dockerHubUser", 
                    passwordVariable:"dockerHubPass")]){
                sh 'echo $dockerHubPass | docker login -u $dockerHubUser --password-stdin'
                sh "docker image tag notes-app:latest ${env.dockerHubUser}/notes-app:latest"
                sh "docker push ${env.dockerHubUser}/notes-app:latest"
                }
            }
        }

    stage('Deploy')
    { 
        steps {
        sh "docker compose up -d"
        echo "Code Deploy Successfully"
        }
    }
 }
}
