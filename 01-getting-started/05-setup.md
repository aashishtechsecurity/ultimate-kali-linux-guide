# Setup Kali Linux Environment on Windows and macOS

There are multiple ways to set up a Linux environment on Windows or macOS machines, such as `cloud VM`, `WSL2`, `VirtualBox`, `HyperKit`, etc. However, what I recommend is using a Docker container as a Linux environment.

Just install Docker Desktop, run the below command, and create a Kali Linux container without worrying about VM costs or maintaining a separate operating system.

### Docker Command to Run Kali Linux Container on Windows Host (Persistent & Long-Term)

- Create a folder named `kali-data` in your Downloads folder.
- Run the below command in PowerShell, updating your Windows username if required.

```powershell
docker run -dit `
  --name kali-container `
  --hostname kali-dev `
  --restart unless-stopped `
  --cpus="2" `
  --memory="4g" `
  --mount type=bind,source="$HOME/Downloads/kali-data",target=/data `
  -p 2222:22 `
  -p 8080:80 `
  --env TZ=Asia/Kolkata `
  --env LANG=C.UTF-8 `
  kalilinux/kali-rolling /bin/bash
```

### Docker Command to Run Kali Linux Container on macOS or Linux Host (Persistent & Long-Term)

- Create a folder named `kali-data` in your Downloads folder.

```bash
mkdir -p ~/Downloads/kali-data
```

- Run the following command:

```bash
docker run -dit \
  --name kali-container \
  --hostname kali-dev \
  --restart unless-stopped \
  --cpus="2" \
  --memory="4g" \
  --mount type=bind,source="$HOME/Downloads/kali-data",target=/data \
  -p 2222:22 \
  -p 8080:80 \
  --env TZ=Asia/Kolkata \
  --env LANG=C.UTF-8 \
  kalilinux/kali-rolling /bin/bash
```

### Explanation of Each Parameter

| Parameter | Description |
|---|---|
| `-dit` | Runs the container in detached (-d), interactive (-i), and terminal (-t) mode. |
| `--name kali-container` | Assigns a name to the container for easy management. |
| `--hostname kali-dev` | Sets the container's hostname. |
| `--restart unless-stopped` | Automatically restarts the container unless manually stopped. |
| `--cpus="2"` | Limits the container to 2 CPU cores. |
| `--memory="4g"` | Limits the container to 4GB RAM. |
| `--mount type=bind,source=...,target=/data` | Mounts a host folder inside the container to persist data. |
| `-p 2222:22` | Maps host port 2222 to container port 22 (SSH). |
| `-p 8080:80` | Maps host port 8080 to container port 80 (web services). |
| `--env TZ=Asia/Kolkata` | Sets the timezone. |
| `--env LANG=C.UTF-8` | Sets the language environment. |
| `kalilinux/kali-rolling /bin/bash` | Uses the official Kali Linux Rolling Docker image and runs Bash. |

### Access Kali Linux Container

```bash
docker exec -it kali-container /bin/bash
```

### Update Kali Linux

```bash
apt update && apt full-upgrade -y
```

**Note:** SSH and web services are not installed or started by default. Their ports are mapped for optional future configuration. Only files stored inside `/data` persist on the host.

## Access Kali Linux Shell from Windows CMD / PowerShell

After creating your Kali Linux Docker container, you can access its terminal directly from Windows Command Prompt or PowerShell.

### 1. Check Existing Containers

```bash
docker ps -a
```

This displays all running and stopped containers.

### 2. Start Kali Linux Container

If your container is stopped, start it using:

```bash
docker start kali-container
```

### 3. Access Kali Linux Shell

Execute the following command to enter the Kali Linux Bash terminal:

```bash
docker exec -it kali-container /bin/bash
```

You should now have interactive shell access to Kali Linux.

### 4. Verify Kali Linux Installation

```bash
cat /etc/os-release
```

Check the hostname:

```bash
hostname
```

### 5. Update Kali Linux

Inside the Kali Linux terminal, execute:

```bash
apt update && apt full-upgrade -y
```

---

## Troubleshooting

### Issue 1: Container Name Already in Use

**Error:**

```text
Conflict. The container name "/kali-container" is already in use.
```

**Reason:**

A container with the name `kali-container` already exists. Docker does not allow multiple containers with the same name.

**Solution:**

Instead of creating another container, start the existing container:

```bash
docker start kali-container
```

Then access its shell:

```bash
docker exec -it kali-container /bin/bash
```

### Issue 2: Container Is Already Running

If the container is already running, you don't need to start it again.

Simply execute:

```bash
docker exec -it kali-container /bin/bash
```

### Issue 3: Container Is Stopped

Check the container status:

```bash
docker ps -a
```

Start the container:

```bash
docker start kali-container
```

Access Kali Linux:

```bash
docker exec -it kali-container /bin/bash
```

---

## Quick Access Commands

You can use these two commands whenever you want to access Kali Linux.

```bash
docker start kali-container

docker exec -it kali-container /bin/bash
```

**That's it!** Your Kali Linux environment is ready to use directly from Windows CMD or PowerShell.

**Note:** If the container is already running, execute only the second command.

Happy Hacking! 🐉
