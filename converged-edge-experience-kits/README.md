###OpenNESS Installation and Onboarding MEC Application on OpenNESS###

---

<h2 id="toc">Table of Contents</h2>

- [OpenNESS Installation](#edge)

- [MEC App Docker Container](#mec)

- [Onboarding the MEC Application on OpenNESS](#onboard)

- [Running the MEC App](#run)

---

1. VM Requirements - Minimum 32GB RAM and 8vCPU.

```shell
[root@openness id]# cd
```


2. Configure local SSH access Ansible uses SSH to interact with the OpenNESS host (even if the same machine) while carrying out the installation procedure. We must therefore configure SSH access to the root user.

3. Generate a key pair using the defaults and do not provide a passphrase.
```shell
[root@openness ~]# ssh-keygen
```
4. Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa): Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /root/.ssh/id_rsa. Your public key has been saved in /root/.ssh/id_rsa.pub. ...
Set the appropriate permissions on the public key file and add it to the list of
authorized_keys.
```shell
[root@openness ~]# cd .ssh
```
```shell
[root@openness .ssh]# chmod 600 id_rsa.pub
```
```shell
[root@openness .ssh]# cp id_rsa.pub authorized_keys
```
5. Update the SSH config to enable the two options below for a password-less
login to the root user account.
```shell
[root@openness ~]# vi /etc/ssh/sshd_config 
```
6. PermitRootLogin yes PubkeyAuthentication yes Finally, restart the SSH daemon.

```shell
[root@openness ~]# systemctl restart sshd
```
```shell
[root@openness ~]# hostnamectl set-hostname openness
```
7. You may then verify SSH access (to self) as below.
```shell
[root@openness ~]# ssh root@openness 
```
Last login: Mon Dec 14 20:39:50 2020

8. Update /etc/hosts
The OpenNESS playbooks need to access the Control Plane and Edge nodes at their individual hostnames. As we have both functions running on the same physical host, we simply set a hostname (e.g. opennessedge) in addition to the current hostname (e.g. openness). Further, we must enable both hostnames to resolve to the localhost IPv4 and IPv6 addresses as shown below.
 ```
127.0.0.1 localhost localhost.localdomain localhost4 localhost4.localdomain4
openness opennessedge (“Add the controller and node hostname”)
::1 localhost localhost.localdomain localhost6 localhost6.localdomain6 openness opennessedge
10.128.0.25 openness.us-central1-a.c.invertible-vine-292718.internal openness opennessedge # Added by Google
169.254.169.254 metadata.google.internal # Added by Google
 ```
9. OpenNESS playbooks
Clone the OpenNESS Experience Kit Github repository to obtain the OpenNESS Ansible playbook. But first, install git.
```shell
[root@openness ~]# yum install git
```
10. ...
Complete!
```shell
[root@openness ~]# git clone https://github.com/open-ness/openness-experience-kits.git
```

> **NOTE**: You can clone this repositry to avoid the installtion errors

11. Cloning into 'openness-experience-kits'...
...
12. Resolving deltas: 100% (4123/4123), done.
```shell
[root@openness ~]# cd openness-experience-kits/
```
13. Checkout the 20.12.02 release tag.
```shell
[root@openness openness-experience-kits]# git checkout openness-20.12.02
```
14. ...
HEAD is now at 603268f... Merge pull request #69 from open-ness/openness- 20.12.02

```shell
[root@openness openness-experience-kits]# ls
```
 ```
action_plugins deploy_ne.sh inventory.ini network_edge.yml single_node_network_edge.yml
ansible.cfg flavors LICENSE README.md tasks cleanup_ne.sh group_vars logs roles cnab host_vars network_edge_cleanup.yml scripts
Configure OpenNESS inventory
The OpenNESS inventory file (inventory.ini) stores the hostname(s) and IP address(es) of the OpenNESS Control Plane and Edge node(s). Ansible uses these settings to kick off the installation. As we are deploying a single-node OpenNESS cluster, this file must point to the current VM instance under the "controller" and "edgenode" groups via their designated hostnames. The IP address of the VM is 10.10.1.178 (check using ifconfig). The resulting inventory.ini should look as below:
 ```
```shell
[root@openness openness-experience-kits]# vi inventory.ini 
```
 ```
[all]
openness ansible_ssh_user=root ansible_host=10.10.1.178 
opennessedge ansible_ssh_user=root ansible_host=10.10.1.178 
[controller_group]
openness 
[edgenode_group] 
opennessedge
[edgenode_vca_group]
 ```
15. Execute the playbook-
```shell
[root@openness openness-experience-kits]# ./deploy_ne.sh -f minimal single 
```
```shell
[root@openness openness-experience-kits]# pip install --ignore-installed requests==2.24.0
```
16. The requests version has to be updated frpm 2.6.0 to 2.24.0

17. For Edge Application VLC player is used in a docker container.
Running VLC in a docker container: galexrt docker VLC image
```shell
[root@openness openness-experience-kits]# docker pull ghcr.io/galexrt/vlc:main 
```

18. To run the docker container, download any sample video
```shell
[root@openness openness-experience-kits]# wget https://jsoncompare.org/LearningContainer/SampleFiles/Video/MP4/sample-mp4-file.mp4
```
```shell
[root@openness openness-experience-kits]# docker run -d -v "$(pwd)":/data -p 8080:8080 ghcr.io/galexrt/vlc:main file:///data/sample-mp4-file.mp4 --sout '#transcode{scodec=none}:http{mux=ffmpeg{mux=flv},dst=:8080/}'
```

19. To deploy the VLC docker container in the OpenNESS as Edge application, Onboarding the VLC Edge App on OpenNESS
In order to onboard the VLC Edge App on the OpenNESS Edge Node, the archive “vlc-edge-app.tar.gz” must be available on the OpenNESS Edge Node.
On the OpenNESS Edge Node, load the image to Docker registry by typing the command:
```shell
[root@openness openness-experience-kits]# docker load -i vlc-edge-app.tar.gz 
```
20. Check that the image was built successfully and is available in the local Docker image registry:
```shell
[root@openness openness-experience-kits]# docker images | grep vlc-server 
```
21. Since the VLC Edge App is a consumer app, assign it new name and tag to highlight that, by typing:
```shell
[root@openness openness-experience-kits]# docker tag vlc-server vlcserver-cons-app:1.0
```
22. where “vlcserver-cons-app" is the new image name and “1.0” is the assigned tag. Check that the name and tag have been changed by typing:
```shell
[root@openness openness-experience-kits]# docker images | grep vlcserver-cons-app
```
23. On the OpenNESS Edge Controller, edit the application deployment script:
```shell
[root@openness openness-experience-kits]# vi vlcserver-cons-app.yaml
```
24. Once the script has been saved, create the application pod:
```shell
[root@openness openness-experience-kits]# kubectl apply -f vlcserver-cons-app.yaml
```
25. Check that the pod is running (it might take some time to get it to the ‘Running’ state):
```shell
[root@openness openness-experience-kits]# kubectl get pods | grep vlcserver-cons-app
```
26. Create a network policy for the VLC Edge App:
```shell
[root@openness openness-experience-kits]# vi vlcserver_policy.yml
```
27. Once the script has been saved, apply network policy:
```shell
[root@openness openness-experience-kits]# kubectl apply -f vlcserver_policy.yml
```
28. The last step is to obtain the IP address of the pod running the VLC Edge App, by typing:
```shell
[root@openness openness-experience-kits]# kubectl exec -it vlcserver-cons-app ip a
```
29. In case the above command does not work,
```shell
[root@openness openness-experience-kits]# kubectl get pods -o wide
```
```shell
[root@openness openness-experience-kits]# vi vlcserver_service.yaml
```
```shell
[root@openness openness-experience-kits]# kubectl apply -f vlcserver_service.yaml 
```
```shell
[root@openness openness-experience-kits]# kubectl get svc
```
30. Enter the Kubernet pod :
```shell
[root@opennessopenness-experience-kits]#kubectl exec-it vlcserver-cons-app -- /bin/bash
```
31. Copy the video from the local system to kubernet pod:
```shell
[root@openness openness-experience-kits]# kubectl cp "/root/vlc/sample-mp4-file.mp4" vlcserver-cons-app:sample-mp4-file.mp4
```
```shell
[vlc@vlcserver-cons-app ~]$ls
```
32. Sample-mp4-file.mp4

Run the MEC Application to stream the video over port 8081
------
```shell
[vlc@vlcserver-cons-app ~]$vlc -vvv Sample-mp4-file.mp4 --loop --repeat --sout '#transcode{scodec=none}:http{mux=ffmpeg{mux=flv},dst=:8081/}'
```
