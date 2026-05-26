## Step 1 — Start Floci

```yml
services:
  floci:
    image: floci/floci:latest
    ports:
      - "4566:4566"
    volumes:
      # Local directory bind mount (default)
      - ./data:/app/data

      # OR named volume (optional):
      # - floci-data:/app/data

# volumes:
#   floci-data:
```

## Step 2 — Configure AWS CLI

Add these to your shell profile (.bashrc / .zshrc) so they persist across sessions.


```sh
export AWS_ENDPOINT_URL=http://localhost:4566
export AWS_DEFAULT_REGION=us-east-1
export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
```

## Step 3 - Install AWS CLI

```bash
# Opción recomendada: usar el instalador oficial (versión 2)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# O con snap (más sencillo, versión 2)
sudo snap install aws-cli --classic

# Alternativa: con pip (versión 1)
# sudo apt update && sudo apt install python3-pip -y
# pip3 install awscli --break-system-packages

aws --version

```


## Step 3 — Verify the Setup

# Crear bucket
aws s3 mb s3://my-bucket --endpoint-url $AWS_ENDPOINT_URL

# Subir un archivo
echo "hello floci" | aws s3 cp - s3://my-bucket/hello.txt --endpoint-url $AWS_ENDPOINT_URL

# Listar contenido del bucket
aws s3 ls s3://my-bucket --endpoint-url $AWS_ENDPOINT_URL

# (Opcional) Descargar y verificar
aws s3 cp s3://my-bucket/hello.txt - --endpoint-url $AWS_ENDPOINT_URL

```py
import boto3
s3 = boto3.client('s3',
    endpoint_url='http://192.168.1.101:4566',
    region_name='us-east-1',
    aws_access_key_id='test',
    aws_secret_access_key='test'
)
print(s3.list_objects_v2(Bucket='my-bucket'))
```