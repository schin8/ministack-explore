# Session 1

## Prerequisites

## Starting ministack



```
docker run \
  -e S3_PERSIST=1 \
  -p 4566:4566 \
  -v ministack-data:/var/lib/ministack \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ministackorg/ministack

```

### Configuration

#### .aws/config

```
[profile default]
region=us-east-1
output=json
endpoint_url = http://localhost:4566
```

#### .aws/credentials

```
[default]
aws_access_key_id = test
aws_secret_access_key = test
```

or if you have a minstack profile

```
aws --profile ministack s3 ls
```

## Working with S3



```
aws s3 ls

aws s3 mb s3://mybucket
aws s3 cp README.md s3://mybucket/

aws s3 ls
aws s3 ls mybucket
```

## Starting and stopping

```
docker ps
# extract the container id
docker stop <id>
# restart, if you forgot the id do `docker ps -a`
docker start <id>

```

