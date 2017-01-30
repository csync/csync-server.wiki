
    cd csync-server/docker
    docker login --username=[username] --email=[email]
    docker build -t [repository]/csync-base:latest ./
    docker push [repository]/csync-base:latest