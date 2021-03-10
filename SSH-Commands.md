## Connect to was client

```bash
sudo ssh -v -I <DIR_TO_PEM_FILE> ubuntu@<PUBLIC_IP4_DNS>
```

## Copy move file via ssh


```bash
scp -i <DIR_TO_PEM_FILE> <PATH_TO_FILE> ubuntu@<PUBLIC_IP4_DNS>
```