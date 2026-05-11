pipeline{
agent any
tools{
jdk 'JDK'
}
stages{
stage('Checkout'){
steps{
git branch:'master',url:'https://github.com/Samiksha201104/Gradle_test1.git'
}
}
stage('Build')
{
steps{
sh './gradlew build'
}
}
stage('Test')
{
steps{
sh './gradlew test'
}
}
stage('Run')
{
steps{
sh './gradlew hello'
}
}
}
post{
success{
echo 'Build Success'
}
failure{
echo 'Build fail'
}
}
}
