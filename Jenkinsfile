node{

	// /var/lib/jenkins/tools/hudson.tasks.Maven_MavenInstallation/maven-3.10.0/bin
	//maven path =/var/lib/jenkins/tools/hudson.tasks.Maven_MavenInstallation/maven-3.10.0
	def mavenPath = tool name: "maven-3.10.0"
stage('git checkout'){
	git branch: 'master', url: 'https://github.com/meghanaambala/maven-webapplication-project-kkfunda.git'

}
stage('mvn compile'){
	sh "${mavenPath}/bin/mvn compile"
}
stage('artifact build'){
	sh "${mavenPath}/bin/mvn clean package"
}
stage('sonar'){
	sh "${mavenPath}/bin/mvn sonar:sonar"
}
stage('upload nexus'){
	sh "${mavenPath}/bin/mvn deploy"
}
stage('deploy to tomcat'){
	sh """
	
	curl -u meghana:Megh@1387 \
	--upload-file /var/lib/jenkins/workspace/WebApplication-Scipted-PL/target/maven-web-application.war \
"http://52.62.156.0:8080/manager/text/deploy?path=/maven-web-application&update=true"
	"""

}


}
