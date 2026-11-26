pipeline{
    angent any

    environment {
    FRONTEND_IMAGE = "mern-frontend:jenkins"
    BACKEND_IMAGE = "mern-backend:jenkins"
    PORT = "5000"
    MONGO_URI = "mongodb://mongo:27017/taskdb"
    }

    stages{

        stage('Checkout Code'){
            steps{
                git url: 'https://github.com/your-repo/mern-stack.git', 
                    branch: 'main'
            }
        }

        stage('Prepare .env File'){
            steps{
                script{
                    sh '''
                    mkdir -p server
                    cat > server/.env <<EOL
                    Port=$PORT
                    MONGO_URI=$MONGO_URI
                    EOL
                    '''
                }
            }            
        }

        stage('Build Backend Docker Image'){
            steps{
                script{
                    sh '''
                    echo "Building backend Docker image..."
                    
                    docker build -t $BACKEND_IMAGE ./server
                    '''
                }
            }
        }

        stage('Build Frontend Docker Image'){
            steps{
                script{
                    sh '''
                    echo "Building frontend Docker image..."
                    docker build -t $FRONTEND_IMAGE ./client --build-arg VITE_API_URL=http://localhost:$PORT/api
                    '''
                }
            }
        }
        

        stage('Run Docker Containers'){
            steps{
                script{
                    sh '''
                    echo "Stopping and removing existing containers if any..."
                    docker stop mongo backend frontend || true
                    docker rm mongo backend frontend || true
                    echo "Starting new containers..."

                    docker run -d --name mongo mongo:latest

                    docker run -d --name backend -p $PORT:5000 --link mongo:mongo -e MONGO_URI=$MONGO_URI $BACKEND_IMAGE

                    docker run -d --name frontend -p 3000:3000 --link backend:backend $FRONTEND_IMAGE
                    
                    '''
                }
            }
        }

        stage('Run with Docker Compose'){
            steps{
                script{
                    sh '''
                    echo "starting services with Docker Compose..."
                    docker-compose down || true
                    docker-compose up -d

                    echo "Services started successfully."
                    docker ps

                    echo "showing logs for backend..."
                    docker logs backend || true

                    echo "showing logs for frontend..."
                    docker logs frontend || true
                    '''
                }
            }
        }

        stage('Verify Deployment'){
            steps{
                script{
                    sh '''
                    echo "Verifying deployment..."
                    sleep 10
                    curl -f http://localhost:3000 || { echo "Frontend is not reachable"; exit 1; }
                    curl -f http://localhost:$PORT/api || { echo "Backend is not reachable"; exit 1; }
                    echo "Deployment verified successfully."
                    '''
                }
            }
        }
    }

}

