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
            sh'''
               python3 -m venv venv
               . venv/bin/activate
               pip install --upgrade pip 
               pip install pytest
              pytest test_calculator.py
            '''
         }
      }
      stage('Package'){
         steps{
            sh'''
              . venv/bin/activate
              pip install wheel
              python3 setup.py bdist_wheel
            '''
         }
      }
   }
}
