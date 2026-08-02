pipeline {
  agent any
  tools { 
        maven 'Maven_3_8_4'  
    }
   stages{
    stage('CompileandRunSonarAnalysis') {
            steps {	
		sh 'mvn clean verify sonar:sonar -Dsonar.projectKey=opsdeploy -Dsonar.organization=opsdeploy -Dsonar.host.url=https://sonarcloud.io -Dsonar.token=b1a95f62ebc9e69fe58c19471d060994b5768577'
			}
        } 
  }
}
