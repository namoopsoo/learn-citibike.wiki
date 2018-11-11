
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

