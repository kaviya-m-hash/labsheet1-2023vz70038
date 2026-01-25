pipeline{
   agent any
   stages{
      stage('Checkout'){
         steps{
            checkout scm
            }
         }
      stage('Test'){
         steps{
            sh 'pip3 install pytest'
            sh 'pytest test_calculator.py'
         }
      }
      stage('Package'){
         steps{
            sh 'python3 -m pip333 install --upgrade build'
            sh 'python3 -m build'
         }
      }
   }
}
