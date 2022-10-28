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

Parallel stages
```
pipeline {
    agent any

    stages {
        stage('1. Detect Change') {
            steps {
                git 'https://github.com/up1/workshop-java-web-tdd.git'
            }
        }
		stage('2. Complie and Build WAR file') {
            steps {
                sh './mvnw clean package'
            }
        }
		stage('Step 3') {
			parallel {
				stage('3.1 Static code analysis with SonarQube') {
					steps {
						build wait: false, job: 'second'
					}
				}
				stage('3.2 Deploy to tomcat server') {
					steps {
						deploy adapters: [tomcat9(credentialsId: 'somkiat-tomcat', path: '', url: 'http://143.198.221.38:8080')], contextPath: 'somkiat2', war: 'target/demo.war'
					}
				}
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