pipeline {
    agent any
    options { skipDefaultCheckout(); disableConcurrentBuilds() }
    stages {
        stage('1. Checkout') { steps { checkout scm } }
        stage('2. Validation') { steps { sh '''
            test -f index.html
            grep -Fq 'Food Delivery Application' index.html
            grep -Fq 'Pizza' index.html
            grep -Fq 'Burger' index.html
            echo 'Application validation successful'
        ''' } }
        stage('3. Build and Package') { steps {
            sh '''
                rm -f food-delivery.zip
                zip food-delivery.zip index.html
                unzip -t food-delivery.zip
            '''
            archiveArtifacts artifacts: 'food-delivery.zip', fingerprint: true
        } }
        stage('4. Deploy to Staging') { steps { sh '''
            staging="$HOME/jenkins-staging/Food-Delivery-App"
            mkdir -p "$staging"
            unzip -o food-delivery.zip -d "$staging"
            echo "Deployment to staging successful: $staging"
        ''' } }
        stage('5. Smoke Testing') { steps { sh '''
            app="$HOME/jenkins-staging/Food-Delivery-App/index.html"
            test -f "$app"
            grep -Fq 'Food Delivery Application' "$app"
            grep -Fq 'Pizza' "$app"
            grep -Fq 'Burger' "$app"
            cmp index.html "$app"
            echo 'Staging smoke test passed'
        ''' } }
    }
    post {
        success { echo 'SUCCESS: Application deployed and verified in staging.' }
        failure { echo 'FAILURE: Check Console Output.' }
    }
}
