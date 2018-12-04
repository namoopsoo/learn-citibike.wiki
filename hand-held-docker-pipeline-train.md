
### Build/train
```bash
# Build
cd sagemaker
docker build -f dockerfiles/Dockerfile -t citibike-learn-blah . 

# Train job
export image=citibike-learn-blah
docker run -v $(pwd)/local_test/test_dir:/opt/ml --rm ${image} train
```

### Run manually for troubleshooting
```bash
docker run -v $(pwd)/local_test/test_dir:/opt/ml -t -i citibike-learn-blah 
```

### Send to AWS ECR
```bash
$(aws --profile myblahprofile ecr get-login --no-include-email --region us-east-1)

docker tag citibike-learn-blah:latest citibike-learn-blah:0.1.0

docker tag citibike-learn-blah:latest xxxx.dkr.ecr.us-east-1.amazonaws.com/citibike-learn-blah:latest

docker push xxxx.dkr.ecr.us-east-1.amazonaws.com/citibike-learn-blah:latest
docker push xxxx.dkr.ecr.us-east-1.amazonaws.com/citibike-learn-blah:0.1.0
```