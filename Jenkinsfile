pipeline
{
agent any
    stages
    {
    stage('continuous download')
{
steps
{
// Git source code address
git branch: 'main', url: 'https://github.com/ShireeshReddy/Maven-Tomcat.git'
}
}
stage('Continuous Build')
{
steps
{
// Building excutable application
sh 'mvn package'
}}

stage('Continuous Delivery')
{
steps
{
// Delivery on QA Server
deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'testserver', path: '', url: 'http://172.31.18.230:8080/')], contextPath: 'test', war: '**/*.war'  

}}
stage('Continuous Testing')
{
steps
{
//Download and excuting testing.jar Application Testing
git branch: 'main', url: 'https://github.com/ShireeshReddy/Functional-Testing.git'

//excuting java -jar command
sh 'java -jar /var/lib/jenkins/workspace/Dec-Pipeline/testing.jar'
}}

stage('Continuous Deployment')
{
steps
{
// Delivery on Prod Server
deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'prodserver', path: '', url: 'http://172.31.26.191:8080/')], contextPath: 'test', war: '**/*.war'

}}
}
}
