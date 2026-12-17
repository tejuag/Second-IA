stage('Docker Build') {
    steps {
        bat 'docker build -t YOUR_DOCKERHUB_USERNAME/second-ia:latest .'
    }
}

stage('DockerHub Push') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-login-secondia',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
        )]) {
            bat 'docker login -u %DOCKER_USER% -p %DOCKER_PASS%'
            bat 'docker push YOUR_DOCKERHUB_USERNAME/second-ia:latest'
            bat 'docker logout'
        }
    }
}
