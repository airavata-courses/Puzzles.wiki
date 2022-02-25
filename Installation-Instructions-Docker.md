### Prerequisites for the application
- Docker
- Ports 27017(MongoDB) and 3306(MySQL) are open

### Steps
- Clone git repository
```
git clone https://github.com/airavata-courses/Puzzles.git
```

- Go to Puzzles directory 
```
cd Puzzles
```

- Checkout p1-developer branch
```
git checkout p1-developer
```

- Run application
```
docker-compose up -d
```

- Stop application
```
docker-compose down
```