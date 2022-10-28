Jenkinsfile
```
pipeline {
    agent any

    stages {
        stage('1. Detect Change') {
            steps {
                echo 'todo'
            }
        }
		stage('2. Complie and Build WAR file') {
            steps {
                echo 'todo'
            }
        }
		stage('3. Deploy to tomcat server') {
            steps {
                echo 'todo'
            }
        }
		stage('4. UI testing with Robot framework') {
            steps {
                echo 'todo'
            }
        }
    }
}

```