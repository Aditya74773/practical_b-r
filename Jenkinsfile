pipeline {
    agent any

    stages {
        stage('Capture IP') {
            steps {
                script {
                    // This command looks for 'server_ip.txt' in the current workspace
                    def ip_address = readFile('server_ip.txt').trim()
                    
                    // Set environment variable
                    env.INSTANCE_IP = ip_address
                }
                
                // Verify
                echo "The captured IP is: ${env.INSTANCE_IP}"
            }
        }
    }
}