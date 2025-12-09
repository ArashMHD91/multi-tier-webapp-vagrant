# Multi-Tier Web Application Deployment with Vagrant

A complete guide to setting up a production-like multi-tier web application infrastructure using Vagrant and VirtualBox.

![Architecture Diagram](https://img.shields.io/badge/Architecture-Multi--Tier-blue) ![VMs](https://img.shields.io/badge/VMs-6-green) ![Status](https://img.shields.io/badge/Status-Production--Ready-success)

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Benefits of Multi-Tier Architecture](#benefits-of-multi-tier-architecture)
- [VM Components Explained](#vm-components-explained)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Installation Guide](#installation-guide)
- [Troubleshooting](#troubleshooting)
- [Accessing the Application](#accessing-the-application)
- [Useful Commands](#useful-commands)
- [Technologies Used](#technologies-used)

---

## 🎯 Overview

This project demonstrates a **real-world, production-like web application architecture** deployed across 6 virtual machines. Each VM has a specific role, mimicking how large-scale applications are deployed in enterprise environments.

**Application:** User Profile Management System (VProfile)
- User registration and authentication
- Profile management (view, edit, update)
- Search functionality
- Message queue for background tasks
- Database caching for performance optimization

---

## 🏗️ Architecture

```
                          Internet/Users
                                |
                                ↓
                    ┌───────────────────────┐
                    │   Nginx (web01)       │
                    │   192.168.56.11       │
                    │   Reverse Proxy/LB    │
                    └───────────┬───────────┘
                                |
                                ↓
                    ┌───────────────────────┐
                    │   Tomcat (app01)      │
                    │   192.168.56.12       │
                    │   Application Server  │
                    └─────┬─────┬─────┬─────┘
                          │     │     │
           ┌──────────────┘     │     └──────────────┐
           │                    │                    │
           ↓                    ↓                    ↓
    ┌─────────────┐    ┌──────────────┐    ┌──────────────┐
    │  RabbitMQ   │    │  Memcache    │    │ Elasticsearch│
    │  (rmq01)    │    │  (mc01)      │    │  (es01)      │
    │ 192.168.56.16│   │192.168.56.14 │    │192.168.56.17 │
    └─────────────┘    └──────┬───────┘    └──────────────┘
                              │
                              ↓
                       ┌─────────────┐
                       │   MySQL     │
                       │   (db01)    │
                       │192.168.56.15│
                       └─────────────┘
```

---

## 💡 Benefits of Multi-Tier Architecture

### 1. **Separation of Concerns**
Each tier handles a specific responsibility, making the system easier to understand, develop, and maintain.

### 2. **Scalability**
- Scale individual tiers independently based on demand
- Add more web servers during high traffic
- Scale database separately from application logic

### 3. **Security**
- Database is isolated and not directly accessible from the internet
- Multiple layers of defense
- Can implement security policies at each tier

### 4. **Maintainability**
- Update one tier without affecting others
- Debug issues more easily by isolating tiers
- Different teams can work on different tiers simultaneously

### 5. **Performance Optimization**
- Caching layer (Memcache) reduces database load
- Load balancing distributes traffic across multiple servers
- Asynchronous processing with message queues

### 6. **Reliability & Fault Tolerance**
- If one tier fails, others can continue functioning
- Easy to implement redundancy at each tier
- Graceful degradation of services

### 7. **Technology Flexibility**
- Use the best technology for each tier
- Easier to replace or upgrade components
- Not locked into a single technology stack

---

## 🖥️ VM Components Explained

### 1. **Nginx (web01) - Web Server / Reverse Proxy**
**IP:** 192.168.56.11  
**OS:** Ubuntu 22.04  
**Memory:** 800 MB

**Purpose:**
- Acts as the entry point for all user requests
- Reverse proxy that forwards requests to application servers
- Load balancing (can distribute traffic across multiple app servers)
- Serves static content (images, CSS, JavaScript)
- SSL/TLS termination (HTTPS handling)
- Security layer (protects backend servers)

**Why We Need It:**
- Users never directly access application servers
- Provides a single point of access
- Improves security and performance
- Can cache responses for faster delivery

---

### 2. **Tomcat (app01) - Application Server**
**IP:** 192.168.56.12  
**OS:** CentOS Stream 9  
**Memory:** 1024 MB

**Purpose:**
- Runs the Java web application (WAR file)
- Executes business logic
- Processes user requests (login, registration, profile updates)
- Communicates with database, cache, and message queue
- Generates dynamic HTML pages

**Why We Need It:**
- Separates application logic from web serving
- Provides Java Servlet/JSP container
- Handles session management
- Executes server-side code

---

### 3. **RabbitMQ (rmq01) - Message Broker**
**IP:** 192.168.56.16  
**OS:** CentOS Stream 9  
**Memory:** 600 MB

**Purpose:**
- Handles asynchronous task processing
- Message queue for background jobs
- Enables communication between different services
- Processes tasks like: email notifications, data processing, reports

**Why We Need It:**
- Prevents application from blocking on long-running tasks
- Improves user experience (faster response times)
- Decouples services (loosely coupled architecture)
- Ensures message delivery even if services are temporarily down
- Scales background processing independently

**Real-World Use Cases:**
- Sending welcome emails after registration
- Processing uploaded files
- Generating reports
- Sending notifications

---

### 4. **Memcache (mc01) - Caching Layer**
**IP:** 192.168.56.14  
**OS:** CentOS Stream 9  
**Memory:** 600 MB

**Purpose:**
- In-memory cache for frequently accessed data
- Stores database query results
- Caches user sessions
- Reduces database load

**Why We Need It:**
- **Performance:** Reduces response time from seconds to milliseconds
- **Scalability:** Database can handle more users
- **Cost:** Less database hardware needed
- **User Experience:** Pages load faster

**Example:**
Without cache: User profile query takes 100ms from database  
With cache: Same query takes 1ms from memory (100x faster!)

---

### 5. **MySQL (db01) - Database Server**
**IP:** 192.168.56.15  
**OS:** CentOS Stream 9  
**Memory:** 600 MB

**Purpose:**
- Persistent data storage
- Stores user accounts, profiles, posts, etc.
- ACID transactions (data integrity)
- Complex queries and reporting

**Why We Need It:**
- Permanent data storage (survives restarts)
- Data relationships (foreign keys, joins)
- Data integrity and consistency
- Backup and recovery capabilities

**Database Schema:**
- Users table (credentials, profile info)
- Roles table (permissions)
- User_role mapping

---

### 6. **Elasticsearch (es01) - Search Engine**
**IP:** 192.168.56.17  
**OS:** CentOS Stream 9  
**Memory:** 1024 MB

**Purpose:**
- Full-text search capabilities
- Indexes application data
- Fast search queries
- Analytics and logging

**Why We Need It:**
- Database searches are slow for text queries
- Provides fuzzy matching, relevance scoring
- Handles typos and partial matches
- Scales to billions of documents

**Example:**
Search "john smit" finds "John Smith" - database can't do this efficiently!

---

## 📦 Prerequisites

### Required Software

1. **VirtualBox** (6.1 or later)
   - Download: https://www.virtualbox.org/wiki/Downloads
   
2. **Vagrant** (2.2 or later)
   - Download: https://www.vagrantup.com/downloads
   
3. **Git Bash** (Windows) or Terminal (Mac/Linux)
   - Windows: https://git-scm.com/downloads

### System Requirements

- **RAM:** Minimum 8 GB (16 GB recommended)
- **CPU:** 4 cores recommended
- **Disk Space:** 30 GB free space
- **OS:** Windows 10/11, macOS, or Linux

---

## 📁 Project Structure

```
vprofile-project/
│
├── Vagrantfile                 # VM definitions
│
├── README.md                   # This file
│
└── (VMs will be created here)
    ├── .vagrant/               # Vagrant metadata
    ├── db01/                   # MySQL VM files
    ├── mc01/                   # Memcache VM files
    ├── rmq01/                  # RabbitMQ VM files
    ├── app01/                  # Tomcat VM files
    ├── web01/                  # Nginx VM files
    └── es01/                   # Elasticsearch VM files
```

---

## 🚀 Installation Guide

### Step 1: Install Prerequisites

#### Windows:
1. Install VirtualBox from the link above
2. Install Vagrant from the link above
3. Install Git Bash
4. Restart your computer

#### Mac:
```bash
brew install --cask virtualbox
brew install vagrant
```

#### Linux (Ubuntu/Debian):
```bash
# Install VirtualBox
sudo apt update
sudo apt install virtualbox -y

# Install Vagrant
wget https://releases.hashicorp.com/vagrant/2.3.7/vagrant_2.3.7-1_amd64.deb
sudo dpkg -i vagrant_2.3.7-1_amd64.deb
```

### Step 2: Install Vagrant Plugin

```bash
vagrant plugin install vagrant-hostmanager
```

### Step 3: Create Project Directory

```bash
mkdir ~/vprofile-project
cd ~/vprofile-project
```

### Step 4: Create Vagrantfile

Create a file named `Vagrantfile` (no extension) with the following content:

```ruby
Vagrant.configure("2") do |config|
  config.hostmanager.enabled = true 
  config.hostmanager.manage_host = true
  
### MySQL Database VM ####
  config.vm.define "db01" do |db01|
    db01.vm.box = "centos/stream9"
    db01.vm.hostname = "db01"
    db01.vm.network "private_network", ip: "192.168.56.15"
    db01.vm.provider "virtualbox" do |vb|
     vb.memory = "600"
   end
  end
  
### Memcache VM #### 
  config.vm.define "mc01" do |mc01|
    mc01.vm.box = "centos/stream9"
    mc01.vm.hostname = "mc01"
    mc01.vm.network "private_network", ip: "192.168.56.14"
    mc01.vm.provider "virtualbox" do |vb|
     vb.memory = "600"
   end
  end
  
### RabbitMQ VM ####
  config.vm.define "rmq01" do |rmq01|
    rmq01.vm.box = "centos/stream9"
    rmq01.vm.hostname = "rmq01"
    rmq01.vm.network "private_network", ip: "192.168.56.16"
    rmq01.vm.provider "virtualbox" do |vb|
     vb.memory = "600"
   end
  end
  
### Tomcat Application Server VM ###
   config.vm.define "app01" do |app01|
    app01.vm.box = "centos/stream9"
    app01.vm.hostname = "app01"
    app01.vm.network "private_network", ip: "192.168.56.12"
    app01.vm.provider "virtualbox" do |vb|
     vb.memory = "1024"
   end
   end
   
### Nginx Web Server VM ###
  config.vm.define "web01" do |web01|
    web01.vm.box = "ubuntu/jammy64"
    web01.vm.hostname = "web01"
    web01.vm.network "private_network", ip: "192.168.56.11"
    web01.vm.provider "virtualbox" do |vb|
     vb.memory = "800"
   end
  end

### Elasticsearch VM ###
  config.vm.define "es01" do |es01|
    es01.vm.box = "centos/stream9"
    es01.vm.hostname = "es01"
    es01.vm.network "private_network", ip: "192.168.56.17"
    es01.vm.provider "virtualbox" do |vb|
     vb.memory = "1024"
   end
  end
  
end
```

### Step 5: Start Virtual Machines

```bash
# Start all VMs (takes 15-30 minutes first time)
vagrant up

# Check status
vagrant status
```

Expected output:
```
db01                      running (virtualbox)
mc01                      running (virtualbox)
rmq01                     running (virtualbox)
app01                     running (virtualbox)
web01                     running (virtualbox)
es01                      running (virtualbox)
```

---

## ⚙️ Configuration Steps (In Order)

### 1. Setup MySQL Database (db01)

```bash
vagrant ssh db01
```

Inside the VM:

```bash
sudo -i

# Update system
dnf update -y

# Install MariaDB
dnf install epel-release -y
dnf install git mariadb-server -y

# Start MariaDB
systemctl start mariadb
systemctl enable mariadb

# Secure installation
mysql_secure_installation
# Enter new password: admin123
# Answer Y to all questions

# Create database and user
mysql -u root -padmin123 << EOF
CREATE DATABASE accounts;
GRANT ALL PRIVILEGES ON accounts.* TO 'admin'@'%' IDENTIFIED BY 'admin123';
FLUSH PRIVILEGES;
EXIT;
EOF

# Configure MySQL to accept remote connections
sed -i 's/^bind-address/#bind-address/' /etc/my.cnf.d/mariadb-server.cnf

# Clone project and import database
cd /tmp
git clone https://github.com/devopshydclub/vprofile-project.git
cd vprofile-project
mysql -u root -padmin123 accounts < src/main/resources/db_backup.sql

# Restart MariaDB
systemctl restart mariadb

# Allow MySQL through firewall
firewall-cmd --permanent --add-port=3306/tcp
firewall-cmd --reload

exit
exit
```

---

### 2. Setup Memcache (mc01)

```bash
vagrant ssh mc01
```

Inside the VM:

```bash
sudo -i

# Update and install
dnf update -y
dnf install epel-release -y
dnf install memcached -y

# Configure to listen on all interfaces
sed -i 's/127.0.0.1/0.0.0.0/g' /etc/sysconfig/memcached

# Start Memcached
systemctl start memcached
systemctl enable memcached

# Allow through firewall
firewall-cmd --permanent --add-port=11211/tcp
firewall-cmd --reload

exit
exit
```

---

### 3. Setup RabbitMQ (rmq01)

```bash
vagrant ssh rmq01
```

Inside the VM:

```bash
sudo -i

# Update system
dnf update -y
dnf install epel-release -y

# Install RabbitMQ
dnf install centos-release-rabbitmq-38 -y
dnf --enablerepo=centos-rabbitmq-38 -y install rabbitmq-server

# Start RabbitMQ
systemctl start rabbitmq-server
systemctl enable rabbitmq-server

# Create user and set permissions
rabbitmqctl add_user test test
rabbitmqctl set_user_tags test administrator
rabbitmqctl set_permissions -p / test ".*" ".*" ".*"

# Enable management plugin
rabbitmq-plugins enable rabbitmq_management

# Configure firewall
firewall-cmd --permanent --add-port=5672/tcp
firewall-cmd --permanent --add-port=15672/tcp
firewall-cmd --reload

# Restart
systemctl restart rabbitmq-server

exit
exit
```

---

### 4. Setup Elasticsearch (es01)

```bash
vagrant ssh es01
```

Inside the VM:

```bash
sudo -i

# Update system
dnf update -y

# Install Java 11
dnf install java-11-openjdk -y

# Download and install Elasticsearch
cd /tmp
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.17.9-x86_64.rpm
rpm -ivh elasticsearch-7.17.9-x86_64.rpm

# Configure Elasticsearch
cat >> /etc/elasticsearch/elasticsearch.yml << EOF
network.host: 0.0.0.0
discovery.type: single-node
EOF

# Start Elasticsearch
systemctl start elasticsearch
systemctl enable elasticsearch

# Configure firewall
firewall-cmd --permanent --add-port=9200/tcp
firewall-cmd --reload

# Wait for startup
sleep 30

exit
exit
```

---

### 5. Setup Tomcat Application Server (app01)

```bash
vagrant ssh app01
```

Inside the VM:

```bash
sudo -i

# Disable SELinux (required for Tomcat to start)
setenforce 0
sed -i 's/SELINUX=enforcing/SELINUX=permissive/g' /etc/selinux/config

# Update system
dnf update -y

# Install Java 8 (application requires Java 8)
dnf install epel-release -y
dnf install java-1.8.0-openjdk java-1.8.0-openjdk-devel git maven wget -y

# Set Java 8 as default
alternatives --set java /usr/lib/jvm/java-1.8.0-openjdk-*/jre/bin/java

# Download and install Tomcat
cd /tmp
wget https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.75/bin/apache-tomcat-9.0.75.tar.gz
tar xzvf apache-tomcat-9.0.75.tar.gz
mv apache-tomcat-9.0.75 /usr/local/tomcat9

# Create Tomcat user
useradd --home-dir /usr/local/tomcat9 --shell /sbin/nologin tomcat
chown -R tomcat:tomcat /usr/local/tomcat9

# Get correct Java 8 path
JAVA8_HOME=$(dirname $(dirname $(readlink -f /usr/bin/java)))

# Create systemd service
cat > /etc/systemd/system/tomcat.service << EOF
[Unit]
Description=Apache Tomcat Web Application Container
After=network.target

[Service]
Type=forking

Environment="JAVA_HOME=$JAVA8_HOME"
Environment="CATALINA_PID=/usr/local/tomcat9/temp/tomcat.pid"
Environment="CATALINA_HOME=/usr/local/tomcat9"
Environment="CATALINA_BASE=/usr/local/tomcat9"

ExecStart=/usr/local/tomcat9/bin/startup.sh
ExecStop=/usr/local/tomcat9/bin/shutdown.sh

SuccessExitStatus=143
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

# Reload systemd
systemctl daemon-reload

# Clone and build application
cd /tmp
git clone https://github.com/devopshydclub/vprofile-project.git
cd vprofile-project

# Configure application properties
cat > src/main/resources/application.properties << EOF
#JDBC Configuration for Database Connection
jdbc.driverClassName=com.mysql.jdbc.Driver
jdbc.url=jdbc:mysql://192.168.56.15:3306/accounts?useUnicode=true&characterEncoding=UTF-8&zeroDateTimeBehavior=convertToNull
jdbc.username=admin
jdbc.password=admin123

#Memcached Configuration
memcached.active.host=192.168.56.14
memcached.active.port=11211
memcached.standBy.host=192.168.56.14
memcached.standBy.port=11211

#RabbitMQ Configuration
rabbitmq.address=192.168.56.16
rabbitmq.port=5672
rabbitmq.username=test
rabbitmq.password=test

#Elasticsearch Configuration
elasticsearch.host=192.168.56.17
elasticsearch.port=9200
elasticsearch.cluster=vprofile
elasticsearch.node=vprofilenode
EOF

# Build application
mvn clean install

# Deploy WAR file
cp target/vprofile-v2.war /usr/local/tomcat9/webapps/ROOT.war
chown tomcat:tomcat /usr/local/tomcat9/webapps/ROOT.war

# Start Tomcat
systemctl start tomcat
systemctl enable tomcat

# Configure firewall
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --reload

# Wait for deployment
sleep 30

# Verify deployment
curl http://localhost:8080

exit
exit
```

---

### 6. Setup Nginx Web Server (web01)

```bash
vagrant ssh web01
```

Inside the VM:

```bash
sudo -i

# Update system
apt update && apt upgrade -y

# Install Nginx
apt install nginx -y

# Create Nginx configuration
cat > /etc/nginx/sites-available/vprofile << 'EOF'
upstream vproapp {
    server 192.168.56.12:8080;
}

server {
    listen 80;
    server_name web01;
    
    location / {
        proxy_pass http://vproapp;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF

# Enable site
rm -f /etc/nginx/sites-enabled/default
ln -s /etc/nginx/sites-available/vprofile /etc/nginx/sites-enabled/vprofile

# Test and restart Nginx
nginx -t
systemctl restart nginx
systemctl enable nginx

exit
exit
```

---

## 🌐 Accessing the Application

### Option 1: Direct IP Access

Open your web browser and go to:
```
http://192.168.56.11
```

### Option 2: Using Hostname (Optional)

**Windows:**
1. Open Notepad as Administrator
2. Open: `C:\Windows\System32\drivers\etc\hosts`
3. Add line: `192.168.56.11 web01`
4. Save and close
5. Access: `http://web01`

**Mac/Linux:**
```bash
sudo nano /etc/hosts
# Add line: 192.168.56.11 web01
```

### Login Credentials

```
Username: admin_vp
Password: admin_vp
```

---

## 🐛 Troubleshooting

### Issue: VMs won't start

```bash
# Check VirtualBox is running
VBoxManage --version

# Restart VirtualBox service (Windows)
# Services → VirtualBox → Restart

# Try starting VMs one by one
vagrant up db01
vagrant up mc01
# etc...
```

### Issue: Application shows 404 error

```bash
# Check Tomcat status
vagrant ssh app01
sudo systemctl status tomcat

# Check logs
sudo tail -100 /usr/local/tomcat9/logs/catalina.out

# Restart Tomcat
sudo systemctl restart tomcat
```

### Issue: Can't connect to database

```bash
# Check MySQL is running
vagrant ssh db01
sudo systemctl status mariadb

# Test connection from app01
vagrant ssh app01
mysql -h 192.168.56.15 -u admin -padmin123 -e "SHOW DATABASES;"
```

### Issue: SELinux blocking Tomcat

```bash
vagrant ssh app01
sudo setenforce 0
sudo systemctl restart tomcat
```

### Issue: Services not accessible

```bash
# Check firewall rules on each VM
sudo firewall-cmd --list-all

# Make sure ports are open
# MySQL: 3306
# Tomcat: 8080
# RabbitMQ: 5672, 15672
# Memcache: 11211
# Elasticsearch: 9200
```

---

## 🛠️ Useful Commands

### Vagrant Commands

```bash
# Start all VMs
vagrant up

# Start specific VM
vagrant up web01

# Stop all VMs
vagrant halt

# Stop specific VM
vagrant halt web01

# Restart VM
vagrant reload web01

# SSH into VM
vagrant ssh web01

# Check VM status
vagrant status

# Destroy all VMs
vagrant destroy -f

# Destroy specific VM
vagrant destroy web01 -f

# Suspend VMs (save state)
vagrant suspend

# Resume suspended VMs
vagrant resume
```

### Service Management Commands

```bash
# Check service status
sudo systemctl status <service>

# Start service
sudo systemctl start <service>

# Stop service
sudo systemctl stop <service>

# Restart service
sudo systemctl restart <service>

# Enable service on boot
sudo systemctl enable <service>

# View service logs
sudo journalctl -u <service> -n 50
```

### Network Testing

```bash
# Check if port is open
sudo ss -tulpn | grep <port>

# Test connection
curl http://<ip>:<port>

# Check firewall rules
sudo firewall-cmd --list-all
```

---

## 🔍 Testing Individual Components

### Test MySQL
```bash
vagrant ssh db01
mysql -u admin -padmin123 -e "SHOW DATABASES;"
```

### Test Memcache
```bash
vagrant ssh mc01
echo "stats" | nc localhost 11211
```

### Test RabbitMQ
```bash
vagrant ssh rmq01
sudo rabbitmqctl status
# Or visit: http://192.168.56.16:15672 (guest/guest)
```

### Test Elasticsearch
```bash
vagrant ssh es01
curl http://localhost:9200
```

### Test Tomcat
```bash
vagrant ssh app01
curl http://localhost:8080
```

### Test Nginx
```bash
vagrant ssh web01
curl http://localhost
```

---

## 📊 Technologies Used

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Web Server | Nginx | Latest | Reverse Proxy / Load Balancer |
| Application Server | Apache Tomcat | 9.0.75 | Java Web Application Container |
| Message Queue | RabbitMQ | 3.8.x | Asynchronous Task Processing |
| Cache | Memcached | Latest | In-Memory Data Cache |
| Database | MySQL (MariaDB) | Latest | Relational Database |
| Search Engine | Elasticsearch | 7.17.9 | Full-Text Search & Analytics |
| Framework | Spring MVC | 4.2.0 | Java Web Framework |
| Build Tool | Maven | Latest | Project Build & Dependency Management |
| Virtualization | VirtualBox | 6.1+ | Virtual Machine Platform |
| Provisioning | Vagrant | 2.2+ | VM Automation |

---

## 📈 Performance Benefits

### Without This Architecture:
- Single server handles everything
- Database queries are slow (no cache)
- Long-running tasks block user requests
- Can't scale individual components
- Single point of failure

### With This Architecture:
- **90%+ faster response times** (with caching)
- **Background tasks don't block users** (message queue)
- **Scale horizontally** (add more web/app servers)
- **High availability** (redundancy at each tier)
- **Better resource utilization**

---

## 🎓 Learning Outcomes

By completing this project, you will learn:

1. **Infrastructure as Code:** Automate infrastructure setup with Vagrant
2. **Multi-Tier Architecture:** Understand how enterprise applications are structured
3. **Linux System Administration:** Configure and manage Linux servers
4. **Service Integration:** Connect multiple services to work together
5. **Networking:** Configure private networks and service communication
6. **Database Management:** Setup and configure MySQL databases
7. **Web Server Configuration:** Configure Nginx as a reverse proxy
8. **Application Deployment:** Deploy Java web applications on Tomcat
9. **Caching Strategies:** Implement caching for better performance
10. **Message Queuing:** Use RabbitMQ for asynchronous processing
11. **Search Implementation:** Setup Elasticsearch for full-text search
12. **Troubleshooting:** Debug issues across multiple services

---

## 📝 Notes

- **Development Use Only:** This setup uses default passwords and is not secure for production
- **Resource Usage:** All 6 VMs running requires significant RAM (at least 8GB)
- **First Startup:** Initial `vagrant up` takes 15-30 minutes (downloading images)
- **SELinux:** Disabled on app01 for simplicity (should be configured properly in production)
- **Firewall:** Configured to allow necessary ports between VMs
- **Java Version:** Application requires Java 8 (not compatible with Java 11+)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

---

## 📄 License

This project is for educational purposes. The VProfile application is from the DevOpsHyd Club repository.

---

## 📧 Contact

For questions or issues, please open a GitHub issue.

---

## 🙏 Acknowledgments

- VProfile Application: [DevOpsHyd Club](https://github.com/devopshydclub/vprofile-project)
- Vagrant Documentation: [vagrantup.com](https://www.vagrantup.com/docs)
- VirtualBox: [virtualbox.org](https://www.virtualbox.org/)

---

**Happy Learning! 🎉**

If you found this guide helpful, please ⭐ star this repository!
