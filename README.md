# Deploy a Compute Instance with a Remote Startup Script

Hands-on project completed through the **Google Skills Challenge Lab** on Google Cloud.

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?logo=googlecloud&logoColor=white)
![Compute Engine](https://img.shields.io/badge/Compute_Engine-VM-blue)
![Cloud Storage](https://img.shields.io/badge/Cloud_Storage-Bucket-green)
![Bash](https://img.shields.io/badge/Bash-Scripting-lightgrey?logo=gnubash&logoColor=white)

## Overview

Rather than embedding startup scripts directly in VM metadata, this project stores the script in a **Cloud Storage bucket** and configures a Compute Engine instance to fetch and run it at boot. Keeping the script in one central location makes it easier to update and reuse across multiple instances.

**Goal:** Deploy a Linux VM in `us-east1-c` that installs Apache automatically using a remote startup script, and make it reachable over HTTP from the internet.

## Architecture

```
Cloud Storage bucket            Compute Engine VM               Internet
(install-web.sh)  ──fetch──▶  (startup-script-url metadata)  ◀──HTTP :80──  User
                               installs & starts Apache
```

## Skills Demonstrated

- Creating and managing Cloud Storage buckets with `gsutil`
- Using the `startup-script-url` metadata key to run remote startup scripts
- Provisioning Compute Engine instances with `gcloud`
- Configuring VPC firewall rules and network tags for HTTP access
- Verifying deployments and troubleshooting with serial port logs

## Steps

### 1. Create a bucket and upload the startup script

```bash
export PROJECT_ID=$(gcloud config get-value project)
export BUCKET_NAME=$PROJECT_ID-bucket

gsutil cp gs://spls/gsp301/install-web.sh .
gsutil mb gs://$BUCKET_NAME
gsutil cp install-web.sh gs://$BUCKET_NAME/
```

### 2. Create the VM with a remote startup script

```bash
gcloud compute instances create web-server \
  --zone=us-east1-c \
  --machine-type=e2-medium \
  --tags=http-server \
  --metadata=startup-script-url=gs://$BUCKET_NAME/install-web.sh
```


### 3. Allow HTTP traffic

```bash
gcloud compute firewall-rules create allow-http \
  --allow=tcp:80 \
  --target-tags=http-server \
  --source-ranges=0.0.0.0/0
```

### 4. Verify Apache is running

```bash
EXTERNAL_IP=$(gcloud compute instances describe web-server \
  --zone=us-east1-c \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)')

curl http://$EXTERNAL_IP
```

Expected result: the Apache default page is returned.

## Screenshots

[Screenshot 1](https://github.com/user-attachments/assets/a56d1de1-d492-410d-900e-99cb8071f18e)

[Screenshot 2](https://github.com/user-attachments/assets/d675d6fa-68fa-480c-b689-d2a435a85070)

[Screenshot 3](https://github.com/user-attachments/assets/591a4e76-3ce3-4a1f-9efa-edd7a803f031)

[Screenshot 4](https://github.com/user-attachments/assets/fc44bcc3-51d9-4ac3-b38c-5503f55dad75)



## Key Takeaways

- Centralizing startup scripts in Cloud Storage simplifies configuration management across many instances.
- Network tags paired with firewall rules give precise control over which VMs are exposed.
- Serial port output is a quick way to debug startup script failures.


---

*Lab: Deploy a Compute Instance with a Remote Startup Script: Challenge Lab*


```
Welcome to Cloud Shell! Type "help" to get started.
Your Cloud Platform project in this session is set to qwiklabs-gcp-03-1721b4d1958c.
Use `gcloud config set project [PROJECT_ID]` to change to a different project.
student_04_e5f19c9b3aa0@cloudshell:~ (qwiklabs-gcp-03-1721b4d1958c)$ export PROJECT_ID=$(gcloud config get-value project)
Your active configuration is: [cloudshell-20918]
student_04_e5f19c9b3aa0@cloudshell:~ (qwiklabs-gcp-03-1721b4d1958c)$ export BUCKET_NAME=$PROJECT_ID-bucket
student_04_e5f19c9b3aa0@cloudshell:~ (qwiklabs-gcp-03-1721b4d1958c)$ gsutil cp gs://spls/gsp301/install-web.sh .
Google recommends using Gcloud storage CLI (https://docs.cloud.google.com/storage/docs/discover-object-storage-gcloud) instead of gsutil. Please refer to migration guide (https://docs.cloud.google.com/storage/docs/gsutil-transition-to-gcloud) for assistance.
Copying gs://spls/gsp301/install-web.sh...
/ [1 files][   56.0 B/   56.0 B]                                                
Operation completed over 1 objects/56.0 B.                                       
student_04_e5f19c9b3aa0@cloudshell:~ (qwiklabs-gcp-03-1721b4d1958c)$ gsutil mb gs://$BUCKET_NAME
Google recommends using Gcloud storage CLI (https://docs.cloud.google.com/storage/docs/discover-object-storage-gcloud) instead of gsutil. Please refer to migration guide (https://docs.cloud.google.com/storage/docs/gsutil-transition-to-gcloud) for assistance.
Creating gs://qwiklabs-gcp-03-1721b4d1958c-bucket/...
student_04_e5f19c9b3aa0@cloudshell:~ (qwiklabs-gcp-03-1721b4d1958c)$ gsutil cp install-web.sh gs://$BUCKET_NAME/
Google recommends using Gcloud storage CLI (https://docs.cloud.google.com/storage/docs/discover-object-storage-gcloud) instead of gsutil. Please refer to migration guide (https://docs.cloud.google.com/storage/docs/gsutil-transition-to-gcloud) for assistance.
Copying file://install-web.sh [Content-Type=text/x-sh]...
/ [1 files][   56.0 B/   56.0 B]                                                
Operation completed over 1 objects/56.0 B.                                       
student_04_e5f19c9b3aa0@cloudshell:~ (qwiklabs-gcp-03-1721b4d1958c)$ gcloud compute instances create web-server \
  --zone=us-east1-c \
  --machine-type=e2-medium \
  --tags=http-server \
  --metadata=startup-script-url=gs://$BUCKET_NAME/install-web.sh
Created [https://www.googleapis.com/compute/v1/projects/qwiklabs-gcp-03-1721b4d1958c/zones/us-east1-c/instances/web-server].
NAME: web-server
ZONE: us-east1-c
MACHINE_TYPE: e2-medium
PREEMPTIBLE: 
INTERNAL_IP: 10.142.0.2
EXTERNAL_IP: 34.23.161.87
STATUS: RUNNING
```
