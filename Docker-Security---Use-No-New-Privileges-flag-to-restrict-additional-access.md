# Introduction

In this scenario you will learn how to block containers gaining additional user privileges, even when running as a non-root user.

## Step 1 - Create Dockerfile

### **`echo 'FROM benhall/strace-ubuntu:latest' >> 1_Dockerfile`**

### **`echo 'ADD 1_testnnp /testnnp' >> 1_Dockerfile`**

### **`echo 'RUN chmod u+s /testnnp' >> 1_Dockerfile`**

### **`echo 'CMD ["/testnnp"]' >> 1_Dockerfile`**

## Download Command

### **`curl -LO https://github.com/katacoda/oscon2016-docker-perf-sec/raw/master/tutorial/2_Security/3_no-new-privileges/1_testnnp && chmod +x 1_testnnp`**

**Build **

### **`docker build -f 1_Dockerfile -t new-priv-1 .`**

**Run**

### **`docker run -u 1000 new-priv-1`**

Is that the output you expected?

## Step 2 - Create Dockerfile

### **`echo 'FROM benhall/strace-ubuntu:latest' >> 2_Dockerfile`**

### **`echo 'ADD 2_setuid /setuid' >> 2_Dockerfile`**

### **`echo 'ADD 2_suid.sh /tmp/suid.sh' >> 2_Dockerfile`**

### **`echo 'RUN chmod u+s /setuid /tmp/suid.sh' >> 2_Dockerfile`**

### **`echo 'CMD ["/setuid"]' >> 2_Dockerfile`**

## Download Command 

### **`curl -LO https://github.com/katacoda/oscon2016-docker-perf-sec/raw/master/tutorial/2_Security/3_no-new-privileges/2_setuid && chmod +x 2_setuid`**

### **`curl -LO https://github.com/katacoda/oscon2016-docker-perf-sec/raw/master/tutorial/2_Security/3_no-new-privileges/2_suid.sh && chmod +x 2_suid.sh`**

**Build**

### **`docker build -f 2_Dockerfile -t new-priv-2 .`**

**Run**

### **`docker run -u 1000 new-priv-2`**

Is that the output you expected? How could you secure the user gaining root access?

## Step 3

What happens when you add ### **`--security-opt=no-new-privileges`** ?

### **`docker run -u 1000 --security-opt=no-new-privileges new-priv-1`**

### **`docker run -u 1000 --security-opt=no-new-privileges new-priv-2`**

