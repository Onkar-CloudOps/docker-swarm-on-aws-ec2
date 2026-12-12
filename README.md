# 🐳 Docker Swarm in Action on AWS EC2
### How one small grocery website learned to run on three servers

![Docker](https://img.shields.io/badge/Docker-Swarm-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge)
![Apache](https://img.shields.io/badge/Apache-Web_Server-D22128?style=for-the-badge&logo=apache&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Linux-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Nodes](https://img.shields.io/badge/Nodes-1_Manager_+_2_Workers-2EA44F?style=for-the-badge)

</div>

---

## 📖 Prologue: the problem

**DailyNeeds** is a neighbourhood grocery store website. 🥛🥚🍅🍌

On a single server, if that server stops, the shop's website closes. The answer is a **team of servers** that share the work. That team is a **Docker Swarm**.

## 🎭 Meet the characters

| Character | Real name | Job in the story |
|:---:|---|---|
| 👑 **The Manager** | `ManagerWebServer` | Gives orders and also serves the website |
| 👷 **Helper One** | `WorkerNodeWebServer1` | Runs the containers it is given |
| 👷 **Helper Two** | `WorkerNodeWebServer2` | Runs the containers it is given |
| 📦 **The Containers** | `myapp.1`, `myapp.2`, `myapp.3` | Identical copies of the shop |

## 🗺️ The big picture

<img width="760" height="420" alt="architecture" src="https://github.com/user-attachments/assets/d6579913-9c2d-4db9-aebe-69023e3ab0b9" /><div align="center">

## 🧭 The journey

🔐 Gates → 🛠️ Tools → 🤝 Team → 🚀 Launch → 📈 Growth → 🩹 Healing → 🔄 Makeover → 🌐 Grand opening → 💾 Save → ⏪ Undo

---

## 🔐 Chapter 1: Opening the right gates

Each server has a guard called a **security group**. It only lets in the traffic you allow.

| Port | Protocol | Who may enter | Why | 👑 | 👷 |
|:---:|:---:|---|---|:---:|:---:|
| 🔑 22 | TCP | Your IP | Log in with SSH | ✅ | ✅ |
| 🌐 80 | TCP | Everyone | Visit the website | ✅ | ✅ |
| 🧠 2377 | TCP | Swarm only | Cluster management | ✅ | ❌ |
| 💬 7946 | TCP + UDP | Swarm only | Nodes talk to each other | ✅ | ✅ |
| 🕸️ 4789 | UDP | Swarm only | Overlay network | ✅ | ✅ |

> [!WARNING]
> Never open ports 2377, 7946 or 4789 to the whole internet.

## 🛠️ Chapter 2: Giving everyone the tools

Install Docker on **all three** servers.

```bash
# Ubuntu (used in this lab)
apt update -y
apt install -y docker.io
systemctl enable --now docker
```

<details>
<summary>🟠 Using Amazon Linux 2023?</summary>

```bash
yum install -y docker
systemctl enable --now docker
```

</details>

## 🤝 Chapter 3: Building the team

👑 The Manager raises the flag:

```bash
docker swarm init --advertise-addr <manager-private-ip>
docker swarm join-token worker
```

👷 Each helper answers the call:

```bash
docker swarm join --token <worker-token> <manager-private-ip>:2377
```

📋 The Manager takes attendance:

```bash
docker node ls
```

> [!TIP]
> Need a second manager? Run `docker swarm join-token manager`.

![Worker 2 joins](https://github.com/user-attachments/assets/48c91526-a098-4519-9667-70b091f72ac4)
![Worker 1 joins](https://github.com/user-attachments/assets/66c3a7d1-d23d-4b01-92a9-dc31045522f0)

## 🚀 Chapter 4: The first launch

The team starts with **two empty rooms**: plain Ubuntu containers that only wait.

```bash
docker service create --name myapp --replicas 2 \
  --restart-condition any --restart-delay 5s --restart-max-attempts 3 \
  -p 80:80 ubuntu:20.04 sleep infinity

docker service ls
docker service ps myapp
```

## 📈 Chapter 5: The shop gets busy

More customers? Add more copies with one line.

```bash
docker service scale myapp=3   # 🙂 busy
docker service scale myapp=5   # 🔥 rush hour
docker service scale myapp=3   # 😌 calm again
```

![Scaling to 3 replicas](https://github.com/user-attachments/assets/db7d2f6a-4aac-4f66-bace-8c67e1c689d8)
![Manager container](https://github.com/user-attachments/assets/66787b08-92d5-4e00-8c48-e79ff926f3bc)

## 🩹 Chapter 6: The self-healing power

What if a container disappears? Try it on any node:

```bash
docker rm -f <container-id>
```

Then ask the Manager what happened:

```bash
docker service ps myapp
```

✨ Swarm notices a copy is missing and creates a new one.

## 🔄 Chapter 7: The makeover

Time to fill the empty rooms with a real shop. A **rolling update** changes one container at a time.

```bash
docker service update --image onkarborse11/image11 \
  --update-parallelism 1 --update-delay 10s myapp
```

### 😮 Plot twist!

The new containers still run `sleep infinity`, so Apache is not started. Wake it up inside each one:

```bash
docker exec -it <container-id> bash
systemctl start apache2
```

A `SyntaxWarning` may appear. It comes from the systemctl script inside the image.

![Apache on the manager](https://github.com/user-attachments/assets/4387538c-6181-4a7f-9c97-f06408798664)
![Apache on worker 2](https://github.com/user-attachments/assets/3d5c4b51-583b-4129-a3c2-3c3dae08ae79)
![Apache on worker 1](https://github.com/user-attachments/assets/568f3ceb-282a-487d-8660-10b73379ad9e)

### 🦸 The permanent fix

A replaced container would forget that manual start. Save an image that starts Apache by itself:

```bash
docker commit --change='CMD ["apache2ctl","-D","FOREGROUND"]' <container-name> <dockerhub-user>/<image>:v2
docker login
docker push <dockerhub-user>/<image>:v2

docker service update --image <dockerhub-user>/<image>:v2 \
  --args "apache2ctl -D FOREGROUND" myapp
```

> [!IMPORTANT]
> `--args` replaces `sleep infinity`. Without it, the old command stays.

## 🌐 Chapter 8: Grand opening! 🎉

Open any server's public IP in your browser:

```text
http://<node-public-ip>
```

| Door | Address used in this lab |
|:---:|---|
| 🚪 1 | http://18.216.240.115 |
| 🚪 2 | http://3.148.105.96 |
| 🚪 3 | http://3.149.235.219 |

💡 Swarm's **routing mesh** lets every node accept visitors and forward them to any replica. These lab IPs are temporary and may no longer work.

![Website, first IP](https://github.com/user-attachments/assets/03d314f5-c9cc-4913-98fb-56d54e4812a6)
![Website, second IP](https://github.com/user-attachments/assets/c1ee3116-d0c1-49a0-9535-9f492116e780)
![Website, third IP](https://github.com/user-attachments/assets/bd530520-d894-464e-b7ef-1f858e24c008)

<details>
<summary>🔍 Page not loading?</summary>

- Is port 80 open on every server?
- Does `docker service ps myapp` show the replicas running?
- Is Apache running inside the containers?
- Are ports 7946 (TCP and UDP) and 4789 (UDP) open between nodes?

</details>

## 💾 Chapter 9: Saving the shop on GitHub

Keep a copy of each web server's `index.html` in this repository. Run these commands on the **Linux host**, not inside the container.

**1. Install Git and clone the repo** (all three servers)

```bash
apt install -y git
git clone https://github.com/Onkar-CloudOps/docker-swarm-on-aws-ec2.git
cd docker-swarm-on-aws-ec2
git config user.name "OnkarCloudOps"
git config user.email "<your-github-email>"
```

**2. Copy the page out of the container**

```bash
NODE=manager    # use worker1 or worker2 on the other servers
CID=$(docker ps -q --filter name=myapp | head -n 1)
mkdir -p website/$NODE
docker cp "$CID":/var/www/html/index.html website/$NODE/
```

**3. Commit and push**

```bash
git add website/$NODE/index.html
git commit -m "Add index.html from $NODE"
git pull --rebase origin main
git push origin main
```

> [!NOTE]
> When Git asks for a password, paste a GitHub **personal access token** that can write to this repo. Your account password will not work.

The result in the repo:

```text
website/
├── manager/index.html
├── worker1/index.html
└── worker2/index.html
```

## ⏪ Chapter 10: The undo button

Something broke after an update? Go back to the previous configuration:

```bash
docker service rollback myapp
```

---

## 🎓 Moral of the story

| Superpower | What it means |
|---|---|
| 📈 Scaling | Add or remove copies in seconds |
| 🩹 Auto-healing | Lost containers get replaced |
| 🔄 Rolling update | Upgrade one container at a time |
| 🌐 Routing mesh | Enter through any node |
| ⏪ Rollback | Return to the previous version |

> One manager and two workers can do more than one lonely server. With a single manager, though, keep it healthy: it is the only one that can give orders. 👑

## 🗂️ Behind the scenes

<details>
<summary>📸 Security group and command history</summary>

The security group screenshot shows the original lab rules. Use the table in Chapter 1 instead.

![Security group](https://github.com/user-attachments/assets/0f2941ca-ed4c-46af-a1d5-d97e6ee321bd)
![Manager history](https://github.com/user-attachments/assets/0580688a-61bc-48b5-959b-e1b1bb056c4d)
![Worker 1 history](https://github.com/user-attachments/assets/d8d75e52-c81c-4b72-8ed5-927c082aff21)
![Worker 2 history](https://github.com/user-attachments/assets/39c0fa50-1779-4b44-b1b0-fa15b6ea4f71)

</details>

<div align="center">

### ⭐ If this story helped you, give the repo a star! ⭐

</div>
