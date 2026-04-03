pipeline { 
    agent any 
     
    triggers { 
        // Since it's local, we poll GitHub every minute for changes 
        pollSCM('* * * * *')  
    } 
 
    environment { 
        // Use $WORKSPACE so it works on any branch 
        JMETER_BIN  = "${WORKSPACE}/jmeter/apache-jmeter-5.6.3/bin/jmeter" 
        TEST_PLAN   = "${WORKSPACE}/test-plan/jpetstorecomplete_script_v2.jmx" 
        RESULT_DIR  = "${WORKSPACE}/results" 
        REPORT_DIR  = "${RESULT_DIR}/report" 
        RESULT_FILE = "${RESULT_DIR}/results.jtl" 
    } 
 
    stages { 
        stage('Checkout') { 
            steps { 
                // 'scm' tells Jenkins to use the Git settings from the Job UI 
                checkout scm 
            } 
        } 
         
        stage('Prepare Environment') { 
            steps { 
                sh "chmod +x ${JMETER_BIN}" 
                sh "mkdir -p ${RESULT_DIR}" 
                sh "rm -f ${RESULT_FILE} || true" 
                sh "rm -rf ${REPORT_DIR} || true" 
            } 
        } 
 
        stage('Run JMeter Test') { 
            steps { 
                // Run JMeter and generate the dashboard 
                sh "${JMETER_BIN} -n -t ${TEST_PLAN} -l ${RESULT_FILE} -e -o ${REPORT_DIR}" 
            } 
        } 
    } 
 
    post { 
        always { 
            // Archive files so they appear in the Jenkins UI 
            archiveArtifacts artifacts: 'results/**', allowEmptyArchive: true 
             
            // Publish the HTML Dashboard (Requires HTML Publisher Plugin) 
            publishHTML([ 
                allowMissing: false, 
                alwaysLinkToLastBuild: true, 
                keepAll: true, 
                reportDir: 'results/report', 
                reportFiles: 'index.html', 
                reportName: 'JMeter Dashboard' 
            ]) 
             
            // Show performance trends (Requires Performance Plugin) 
            perfReport sourceDataFiles: 'results/results.jtl' 
        } 
    } 
} 
