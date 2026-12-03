// Test branch for accuknox-aspm 3.1.1 (multibranch). Safe to delete.
pipeline {
  agent {
    kubernetes {
      cloud 'eks'
      yaml '''
apiVersion: v1
kind: Pod
spec:
  initContainers:
    - name: fix-perms
      image: busybox:1.36
      command: ["sh", "-c", "chown -R 1000:1000 /cache-cli /cache-tools"]
      volumeMounts:
        - {name: ak-cli,   mountPath: /cache-cli}
        - {name: ak-tools, mountPath: /cache-tools}
  containers:
    - name: jnlp
      image: jenkins/inbound-agent:latest-jdk21
      resources:
        requests: {memory: 2Gi}
        limits:   {memory: 4Gi}
      volumeMounts:
        - {name: ak-cli,   mountPath: /home/jenkins/.accuknox}
        - {name: ak-tools, mountPath: /home/jenkins/.local/bin/accuknox}
  volumes:
    - name: ak-cli
      hostPath: {path: /var/cache/accuknox/cli,   type: DirectoryOrCreate}
    - name: ak-tools
      hostPath: {path: /var/cache/accuknox/tools, type: DirectoryOrCreate}
'''
    }
  }
  options { timeout(time: 45, unit: 'MINUTES') }
  stages {
    stage('AccuKnox') {
      steps {
        accuknoxPipeline scans: 'sast,sca,secret,iac,sbom', label: 'CU', projectName: 'Testing-VD',
                         qualityGate: false, aiAnalysis: false, softFail: true, keepResults: true
      }
    }
  }
}
