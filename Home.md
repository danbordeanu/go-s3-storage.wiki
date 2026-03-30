# S3-Storage Technical Documentation

## AWS S3-Compatible Object Storage Server with Web UI

### About S3-Storage
A Go application providing an S3-compatible object storage server with AWS SigV4 authentication, per-user credentials, access control, and a modern web interface for managing buckets, objects, users, and permissions.

---

## Server Information

### Server Identity

| Property | Value |
|----------|------|
| Service Name | s3-storage |
| Version | 1.0 |
| API Compatibility | AWS S3 API |
| Default Port | 8080 |
| Protocol | HTTP/HTTPS |
| Default Region | us-east-1 |

### Deployment Endpoints

| Environment | Endpoint | Web UI |
|------------|----------|--------|
| Local Development | http://localhost:8080 | http://localhost:8080/ui |

---

## S3 API Compatibility

### Supported S3 Operations

| Operation | Method | Path | Status |
|----------|--------|------|--------|
| ListBuckets | GET | / | ✓ Supported |
| CreateBucket | PUT | /{bucket} | ✓ Supported |
| DeleteBucket | DELETE | /{bucket} | ✓ Supported |
| HeadBucket | HEAD | /{bucket} | ✓ Supported |
| ListObjectsV2 | GET | /{bucket}?list-type=2 | ✓ Supported |
| PutObject | PUT | /{bucket}/{key} | ✓ Supported |
| GetObject | GET | /{bucket}/{key} | ✓ Supported |
| DeleteObject | DELETE | /{bucket}/{key} | ✓ Supported |
| HeadObject | HEAD | /{bucket}/{key} | ✓ Supported |
| Multipart Upload | Various | /{bucket}/{key}?uploadId=... | ✗ Not Supported |
| Object Versioning | Various | /{bucket}/{key}?versionId=... | ✗ Not Supported |

**AWS SDK Compatibility:** Compatible with boto3, aws-sdk-go, aws-sdk-js, AWS CLI, and S3-compatible tools.

---

## Query Parameters (ListObjectsV2)

- prefix  
- delimiter  
- max-keys (default 1000)  
- continuation-token  
- start-after  

---

## Authentication Methods

### AWS Signature Version 4 (SigV4)

| Component | Details |
|----------|--------|
| Algorithm | AWS4-HMAC-SHA256 |
| Header Format | Authorization header |
| Timestamp Header | X-Amz-Date |
| Content Hash | X-Amz-Content-SHA256 |
| Max Request Age | 15 minutes |
| Credential Scope | YYYYMMDD/region/s3/aws4_request |

### Web UI Session Authentication

| Property | Value |
|----------|------|
| Method | Cookie-based |
| Login Path | /ui/login |
| Session TTL | 24 hours |
| CSRF Protection | Enabled |

---

## Per-User Credentials

- Access Key ID  
- Secret Access Key  
- Bootstrap Admin via environment variables  
- Regular Users via Web UI  

---

## Access Control

### User Roles

**admin**
- Full access to all buckets and objects  
- Manage users and credentials  
- Configure ACLs  
- View system statistics  

**user**
- Access owned buckets  
- Upload/download/delete objects  
- Generate share links  

### Bucket ACLs

- Read Permission  
- Write Permission  
- Owner (full access)  

---

## Storage Features

### Content-Type Detection

| Feature | Details |
|--------|--------|
| Engine | Magika |
| Model Version | standard_v3_3 |
| Supported Types | 100+ |
| Fallback | application/octet-stream |

### Object Metadata

- Size  
- ETag (SHA256)  
- LastModified  
- ContentType  
- DiskUUID  
- Parts  

---

## Storage Limits

| Limit | Value | Notes |
|------|------|------|
| Max Object Size | 100 MB | Cloudflare limit |
| Storage Quota | Configurable | 0 = unlimited |
| Max Keys per List | 1000 | adjustable |
| Bucket Name Length | 3–63 chars | lowercase |

---

## Storage Layout

```bash
/data/
├── .users
├── .sharelinks
├── bucket-name/
│   ├── .bucket.meta
│   └── object-key/
│       ├── xl.meta
│       └── part.1
```

---

## Web UI Features

### Dashboard
- Storage statistics  
- Quota visualization  
- Recent activity  

### Bucket Management
- Create/delete buckets  
- Configure ACLs  
- Search/filter  

### Object Management
- Upload / download  
- Delete / bulk delete  
- Browse  
- Search / sort / pagination  

### Share Links
- Temporary URLs  
- Expiration options  
- Anonymous access  
- Token-based security  

### User Management
- Create/delete users  
- Assign roles  
- Set credentials  
- Password reset  

---

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|--------|------------|
| STORAGE_DIRECTORY | /data | Storage path |
| S3_AUTH_ENABLED | false | Enable auth |
| S3_AUTH_REGION | us-east-1 | Region |
| S3_ACCESS_KEY_ID | | Admin key |
| S3_SECRET_ACCESS_KEY | | Admin secret |
| WEB_UI_ENABLED | false | Enable UI |
| WEB_UI_PREFIX | /ui | UI prefix |
| LOCAL_AUTH_ENABLED | true | Local auth |
| LOCAL_AUTH_USERNAME | admin | Username |
| LOCAL_AUTH_PASSWORD | changeme | Password |
| SESSION_SECRET | random | Session key |
| SESSION_TTL | 86400 | TTL |
| STORAGE_QUOTA_BYTES | 0 | Quota |
| MAGIKA_ASSETS_DIR | /opt/magika/assets | Model path |
| REQUEST_BASE_URL | http://localhost:8080 | Base URL |
| JAEGER_ENDPOINT | | Telemetry |

---

## Command-Line Flags

| Flag | Short | Default | Description |
|------|------|--------|------------|
| --port | -p | 8080 | Server port |
| --timeout | -t | 60 | Shutdown timeout |
| --swagger | -s | disabled | Swagger UI |
| --devel | -d | disabled | Dev mode |
| --telemetry | -r | | Telemetry |
| --pprof | -o | disabled | Profiling |

---

## Client Examples

### AWS CLI

```bash
aws configure set aws_access_key_id AKIAIOSFODNN7EXAMPLE
aws configure set aws_secret_access_key SECRET
aws configure set default.region us-east-1
```

### Python

```python
import boto3
```

### cURL

```bash
curl -X PUT https://s3-storage.almeriaindustries.com/my-bucket
```

---

## Monitoring & Observability

- OpenTelemetry  
- Jaeger  
- Metrics dashboard  
- JSON logging  

---

## Security

- HMAC-SHA256 signatures  
- CSRF protection  
- Secure cookies  
- Rate limiting  

---

## Troubleshooting

| Issue | Cause | Solution |
|------|------|---------|
| SignatureDoesNotMatch | Credentials | Check keys |
| Upload fails | >100MB | Use direct |
| Login fails | Wrong creds | Check env |
| Missing Magika | Path wrong | Fix path |
| Time skew | Clock drift | Sync |

---

## Debug Mode

```bash
./s3-storage -d -s -r local -p 8080
```

---

## API Documentation

- Swagger: http://localhost:8080/swagger/index.html  

---

## Tools

### meta-decoder

```bash
meta-decoder -meta /data/.meta
meta-decoder -xl /data/bucket/object/xl.meta
meta-decoder -share /data/.sharelinks
```

---

## System Requirements

### Dependencies

| Dependency | Version | Purpose |
|-----------|--------|--------|
| ONNXRUNTIME | 1.23.2 | ML engine |
| Magika Assets | standard_v3_3 | Detection |

### Platforms
- macOS  
- Linux  

### Resources

| Resource | Minimum | Recommended |
|----------|--------|------------|
| CPU | 1 core | 2+ |
| RAM | 512 MB | 2 GB+ |
| Disk | 100 MB | depends |

---

## GitHub

### Repository
https://github.com/danbordeanu/go-s3-storage

```bash
git clone https://github.com/danbordeanu/go-s3-storage.git
```

# Docker Image

Official Docker image is published to a container registry.

### Pull the image
__!!!TBD!!!__ docker pull ghcr.io/almeriaindustries/s3-storage:latest

### Run a container (example)

```bash
docker run --rm -it \
  -p 8080:8080 \
  -v /path/to/data:/data \
  -e S3_AUTH_ENABLED=true \
  -e S3_ACCESS_KEY_ID=your-access-key \
  -e S3_SECRET_ACCESS_KEY=your-secret-key \
  -e WEB_UI_ENABLED=true \
  -e LOCAL_AUTH_USERNAME=admin \
  -e LOCAL_AUTH_PASSWORD=changeme123 \
  ghcr.io/almeriaindustries/s3-storage:latest
```



