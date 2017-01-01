#Intro
This note is focusing on how to automatically attach the disk when you back to your private network.
这个笔记侧重于如何自动重新连接远程硬盘。

#Requirements
###A remote network storage: Ubuntu server, NAS, or Windows shared folder. 

**1. If you want to use Ubuntu as the Time Capsule, go to the following link (Making Ubuntu Server A Mac Time Capsule)** 

   如果使用Ubuntu备份Mac, 参考以下链接.
         [https://fzhu.work/blog/mac/making-ubuntu-server-a-mac-time-capsule.html]

**2. NAS**

    You need to buy.

**3. Windows Shared Folder**

    I think everybody knows this.

#Connect to Remote Storage
   This step is quite easy. If you don't know, Google it or checkout the following page.
   [http://www.gallaudet.edu/gallaudet-technology-services/knowledge-basefaqs/accesspassword/nas---apple-mac-os-x-tiger.html]

### NOTE:  If you use the link in requirements to config your Ubuntu server, the prefix will be "afp:" instead of "smb:"

# Setup Time Machine
  Please see the following link to create a Sparse_image. This is required by Time Machine.
  http://www.makeuseof.com/tag/turn-nas-windows-share-time-machine-backup/
