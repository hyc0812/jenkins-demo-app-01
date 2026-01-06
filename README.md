# jenkins-demo-app-01

## 3.1 Create a Sample Application in Cloud9 terminal:

```
mkdir ~/environment/demoapp && cd ~/environment/demoapp
cat > app.js << 'EOF'
const http = require('http');
const port = process.env.PORT || 3000;
http.createServer((req,res)=>{ res.end('Hello Jenkins on Cloud9!\n'); }).listen(port);
EOF

cat > package.json << 'EOF'
{ "name":"demoapp","version":"1.0.0","main":"app.js","scripts":{"start":"node app.js"} }
EOF

cat > Dockerfile << 'EOF'
FROM node:20-alpine
WORKDIR /app
COPY . .
EXPOSE 3000
CMD ["npm","start"]
EOF

```


## 4.2 Use the following Pipeline script:

```
pipeline {
  agent any
  options { skipDefaultCheckout(true) }
  environment {
    IMAGE_NAME = "demoapp"
    IMAGE_TAG  = "build-${env.BUILD_NUMBER}"
  }
  stages {
    stage('Checkout') {
      steps {
        sh '''
          rm -rf ./* ./.??* || true
          cp -r /workspace/demoapp/* .
          test -f Dockerfile || { echo "Dockerfile not found"; exit 1; }
        '''
      }
    }
    stage('Build image') {
      steps {
        sh '''
          docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
          docker images | head -n 5
        '''
      }
    }
    stage('Run for test') {
      steps {
        sh '''
          ID=$(docker run -d -p 3000:3000 ${IMAGE_NAME}:${IMAGE_TAG})
          sleep 2
          curl -s http://127.0.0.1:3000 | head -n 1
          docker rm -f "$ID"
        '''
      }
    }
  }
  post {
    success { echo "Image built: ${IMAGE_NAME}:${IMAGE_TAG}" }
  }
}

```
