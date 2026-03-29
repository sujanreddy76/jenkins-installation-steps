Here’s your updated **Markdown (.md) file** with the new step added:

````markdown id="8a91f4"
# Jenkins Installation on Linux

## Prerequisite: Install Java

Java is required for Jenkins installation.

Refer to the official Jenkins documentation:  
https://www.jenkins.io/doc/book/installing/linux/

Run the following commands:

```bash
sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version
````

---

## Install Jenkins (LTS Version Recommended)

Always choose the **Long Term Support (LTS)** release:
[https://www.jenkins.io/doc/book/installing/linux/#debian-stable](https://www.jenkins.io/doc/book/installing/linux/#debian-stable)

### Add Jenkins Repository Key

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

### Add Jenkins Repository

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```

### Install Jenkins

```bash
sudo apt update
sudo apt install jenkins
```

---

## Enable Jenkins at Boot

You can enable the Jenkins service to start automatically at system boot:

```bash
sudo systemctl enable jenkins
```

---

## Verify Jenkins Service Status

You can check the status of the Jenkins service using:

```bash
sudo systemctl status jenkins
```

```

---

If you want, I can also add **steps to access Jenkins in browser (port 8080 + initial admin password)** to complete your notes.
```
