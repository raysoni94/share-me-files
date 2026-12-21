# Share-me-files
Free file sharing application backed by AWS S3, static website, files &amp; friends who need to share videos.

## Serverless File Upload with S3 Presigned URLs

A small serverless project that lets anyone upload a file to Amazon S3 from a web page, **without needing an AWS account**. A static page calls a Lambda function, which returns a short-lived presigned URL. The browser then uploads the file directly to S3.

> All resource names, URLs and IDs in this repository are placeholders (`<LIKE_THIS>`). Replace them with your own values.

### Architecture

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant W as Static site (S3 website)
    participant L as Lambda (Function URL)
    participant S as S3 upload bucket

    U->>W: Open page
    U->>L: GET /?filename=photo.jpg
    L-->>U: { upload_url, key }
    U->>S: PUT file to upload_url
    S-->>U: 200 OK
```

| Component | Purpose |
|---|---|
| Static website bucket | Hosts `index.html` |
| Lambda + Function URL | Generates a presigned `PUT` URL on request |
| Upload bucket | Stores uploaded files (kept private) |
| IAM execution role | Lets the Lambda sign `s3:PutObject` URLs |

### Placeholders used

| Placeholder | Meaning |
|---|---|
| `<UPLOAD_BUCKET>` | Private bucket that receives uploads |
| `<SITE_BUCKET>` | Bucket that hosts the static page |
| `<AWS_REGION>` | Region of the upload bucket, e.g. `us-east-1` |
| `<FUNCTION_URL_ID>` | Unique ID in your Lambda Function URL |
| `<SITE_ENDPOINT>` | Your S3 static website endpoint |

### 1. Lambda function (Python 3.x)

Environment variables (all optional, defaults shown in code):
`BUCKET_NAME`, `BUCKET_REGION`, `EXPIRES_IN`, `UPLOAD_PREFIX`

```python
import json
import os
import re
import uuid

import boto3
from botocore.config import Config

BUCKET = os.environ.get("BUCKET_NAME", "<UPLOAD_BUCKET>")
BUCKET_REGION = os.environ.get("BUCKET_REGION", "<AWS_REGION>")  # the BUCKET's region, not the Lambda's
EXPIRES_IN = int(os.environ.get("EXPIRES_IN", "300"))            # seconds
PREFIX = os.environ.get("UPLOAD_PREFIX", "uploads")

s3 = boto3.client(
    "s3",
    region_name=BUCKET_REGION,
    endpoint_url=f"https://s3.{BUCKET_REGION}.amazonaws.com",
    config=Config(signature_version="s3v4"),
)


def safe_name(name):
    name = os.path.basename(name or "file")          # drop any path parts
    name = re.sub(r"[^A-Za-z0-9._-]", "_", name)     # keep only safe characters
    name = name.strip("._") or "file"
    return name[-100:]                               # cap length


def lambda_handler(event, context):
    params = event.get("queryStringParameters") or {}
    filename = safe_name(params.get("filename"))
    key = f"{PREFIX}/{uuid.uuid4()}-{filename}"

    url = s3.generate_presigned_url(
        "put_object",
        Params={"Bucket": BUCKET, "Key": key},
        ExpiresIn=EXPIRES_IN,
    )

    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"upload_url": url, "key": key}),
    }
```

CORS headers are **not** set in the code. They are configured on the Function URL (see below), because setting them in both places causes duplicate headers and browser errors.

#### Lambda execution role

Attach this inline policy (plus the standard basic execution role for logs):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<UPLOAD_BUCKET>/uploads/*"
    }
  ]
}
```

#### Function URL

- **Auth type:** `NONE` (public)
- **CORS:** enabled
  - Allow origin: `<SITE_ENDPOINT>` (use `*` only while testing)
  - Allow methods: `GET`
  - Allow headers: `content-type`

Your URL will look like:
`https://<FUNCTION_URL_ID>.lambda-url.<AWS_REGION>.on.aws/`

### 2. Upload bucket CORS

Permissions → Cross-origin resource sharing (CORS) on `<UPLOAD_BUCKET>`:

```json
[
  {
    "AllowedOrigins": ["<SITE_ENDPOINT>"],
    "AllowedMethods": ["PUT"],
    "AllowedHeaders": ["*"],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3000
  }
]
```

Keep **Block Public Access** turned on for this bucket. Presigned URLs work with it enabled.

### 3. Static website (`index.html`)

Host this in `<SITE_BUCKET>` with static website hosting enabled. That bucket needs a public-read policy for its objects:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<SITE_BUCKET>/*"
    }
  ]
}
```

Minimal page:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Upload a File</title>
</head>
<body>
  <h1>Upload a file</h1>
  <input type="file" id="file">
  <button id="btn">Upload</button>
  <progress id="bar" value="0" max="100" hidden></progress>
  <p id="status"></p>

<script>
  const LAMBDA_URL = "https://<FUNCTION_URL_ID>.lambda-url.<AWS_REGION>.on.aws";
  const MAX_BYTES = 5 * 1024 * 1024 * 1024; // single PUT limit is 5 GB

  const $ = id => document.getElementById(id);

  $("btn").addEventListener("click", async () => {
    const file = $("file").files[0];
    if (!file) return ($("status").textContent = "Choose a file first.");
    if (file.size > MAX_BYTES) return ($("status").textContent = "File is larger than 5 GB.");

    try {
      // 1. Ask the Lambda for a presigned URL
      const base = LAMBDA_URL.replace(/\/+$/, "");
      const res = await fetch(base + "/?filename=" + encodeURIComponent(file.name));
      if (!res.ok) throw new Error("Could not get upload link (HTTP " + res.status + ")");
      const { upload_url } = await res.json();

      // 2. PUT the file straight to S3 (XHR gives upload progress)
      await new Promise((resolve, reject) => {
        const xhr = new XMLHttpRequest();
        xhr.open("PUT", upload_url);
        xhr.upload.onprogress = e => {
          if (e.lengthComputable) {
            $("bar").hidden = false;
            $("bar").value = Math.round((e.loaded / e.total) * 100);
          }
        };
        xhr.onload = () => (xhr.status < 300 ? resolve() : reject(new Error("Upload failed (" + xhr.status + ")")));
        xhr.onerror = () => reject(new Error("Network or CORS error during upload"));
        xhr.send(file);
      });

      $("status").textContent = "Upload complete.";
    } catch (err) {
      $("status").textContent = err.message;
    }
  });
</script>
</body>
</html>
```

### Testing

1. Open `https://<FUNCTION_URL_ID>.lambda-url.<AWS_REGION>.on.aws/?filename=test.txt` in a browser. You should get JSON containing `upload_url`.
2. Open the static site, choose a file and press Upload.
3. Check `s3://<UPLOAD_BUCKET>/uploads/` for the object.

Command-line check of a presigned URL (must be a `PUT`, never opened in a browser address bar):

```bash
curl -X PUT -T "test.txt" "<UPLOAD_URL>"
```

### Troubleshooting

| Symptom | Likely cause |
|---|---|
| `SignatureDoesNotMatch` | Request sent as `GET`, URL altered or truncated, or the URL was signed for a different region than the bucket |
| `AccessDenied` (403) on upload | Lambda role lacks `s3:PutObject` on the prefix, an explicit bucket-policy deny, or a KMS key without permission |
| `Request has expired` | Link older than `EXPIRES_IN` seconds, or the Lambda's temporary credentials expired first |
| "NetworkError when attempting to fetch" | Function URL missing, not public, or CORS misconfigured; placeholder URL left in the page |
| CORS error on the `PUT` | Upload bucket CORS missing or origin does not match the site |
| `{"Message":"Forbidden"}` from the Function URL | Auth type not `NONE`, or the resource-based policy statements are missing |

### Security notes

- **Anyone with the page can request upload links.** Add rate limiting, a shared secret header checked in the Lambda, or Cognito/IAM auth if the page is not just a short-lived demo.
- Keep expiry short (`EXPIRES_IN`) and restrict the role to a single prefix.
- Consider lifecycle rules on the upload bucket to delete old objects, and a size or content-type allowlist if you only expect certain files.
- Never commit access keys, session tokens or real bucket names. Remove them from pasted error messages before sharing.
- Presigned URLs carry the permissions of whichever identity signed them, so avoid over-broad roles.

### Limitations

- Single `PUT` upload, maximum **5 GB**. Larger files need presigned multipart uploads.
- The static website endpoint is HTTP only. Put CloudFront in front for HTTPS.

### Possible improvements

- Multipart upload for very large files
- CloudFront + custom domain for the page
- API Gateway with an authorizer in place of a public Function URL
- Virus scanning or S3 event notifications after upload
